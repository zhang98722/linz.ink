---
title: "JNI/JNA 对接中 Linux 信号量引发的 JVM 异常退出"
description: "记录 Java 通过 JNI/JNA 对接 C/C++ 量化动态库时，因第三方订阅 SIGSEGV 信号与 JVM 内部空指针检测冲突导致的随机崩溃排查。"
slug: "jni-linux-signal-handling"
date: 2019-06-15T00:00:00+08:00
categories:
    - 工程实践
tags:
    - JNI
    - JVM
    - Linux
    - 信号处理
toc: true
---

> 在量化项目对接各家券商接口时，底层 SDK 往往是 C/C++ 动态库，Java 端需要通过 JNI/JNA 桥接。对接过程中踩过不少坑，其中最隐蔽也最致命的，就是 Linux 下 `SIGSEGV` 信号处理与 JVM 冲突导致的随机崩溃。

---

## JNI 回调机制简述

在网络与行情推送场景中，通过回调（Callback）可以大幅降低轮询开销。JNI 本身提供了类似反射的能力来回调 Java 方法，标准步骤如下：

1. 定义回调接口规范，并将 Java 回调对象传入 Native 层；
2. Native 层通过 `NewGlobalRef` 持有回调对象全局引用；
3. 通过 `GetObjectClass` 与 `GetMethodID` 获取方法签名；
4. 在异步事件触发时调用 `CallVoidMethod` 等方法回传数据。

```cpp
// 注册回调
JNIEXPORT jint JNICALL Java_com_cli_api_setCallback
  (JNIEnv *env, jobject obj, jlong handle, jobject callback)
{
    int iRetCode = 1;
    callbackHolder->env = env;
    callbackHolder->obj = env->NewGlobalRef(callback);
    callbackHolder->cls = env->GetObjectClass(callbackHolder->obj);
    callbackHolder->mid = env->GetMethodID(callbackHolder->cls, "CallBack", "([B[BI)V");
    return iRetCode;
}

// 执行回调
callbackHolder->env->CallVoidMethod(callbackHolder->obj, callbackHolder->mid, argus);
```

使用时需特别注意两件事：及时释放局部/全局引用避免内存泄漏，以及不要在回调中阻塞 Native 线程。

---

## Linux Signal 冲突踩坑

在纯 C/C++ 程序中，开发规范常常会主动捕获 `SIGINT`、`SIGSEGV` 等信号用于优雅退出或打印崩溃堆栈：

```cpp
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>
#include <signal.h>

void signal_callback_handler(int signum) {
    printf("Caught signal %d\n", signum);
}

int main() {
    signal(SIGINT, signal_callback_handler);
    while (true) {
        printf("Program processing stuff here.\n");
        sleep(1);
    }
    return EXIT_SUCCESS;
}
```

这套做法在 Windows 或纯 C/C++ 进程中一切正常，但放到 **Linux + JVM** 下却成了灾难：服务启动后总会在随机时间莫名退出，留下的崩溃栈如下：

```text
##### begin >>> dump signal [11] backtrace <<< begin #####
  [14] frames as follows:
  [00] /***.so(_Z14dump_backtraceP8_IO_FILE+0x1f) [0x7f87937c25af]
  [01] /***.so(_Z19dump_signal_handleri+0xee) [0x7f87937c272e]
  [02] /lib64/libc.so.6(+0x36280) [0x7f87f90b1280]
  [03] /export/service/jdk/jdk1.8.0_211/jre/lib/amd64/server/libjvm.so(+0x3eca75) [0x7f87f847ea75]
  [04] /export/service/jdk/jdk1.8.0_211/jre/lib/amd64/server/libjvm.so(+0x32f82a) [0x7f87f83c182a]
  ...
  [11] /export/service/jdk/jdk1.8.0_211/jre/lib/amd64/server/libjvm.so(+0x90d952) [0x7f87f899f952]
  [12] /lib64/libpthread.so.0(+0x7dd5) [0x7f87f986bdd5]
  [13] /lib64/libc.so.6(clone+0x6d) [0x7f87f9178ead]
#####   end >>> dump signal [11] backtrace <<< end   #####
```

### 根因分析

查阅 Oracle 官方文档 [Integrating Signal and Exception Handling](https://docs.oracle.com/javase/7/docs/webnotes/tsg/TSG-VM/html/signals.html) 可以发现：**在 Linux 平台，HotSpot JVM 内部会主动利用 `SIGSEGV`（信号 11）来优化空指针检查与安全点（Safepoint）机制**——即便 Java 代码层通过 `try-catch` 捕获了 `NullPointerException`，底层依然会先触发并由 JVM 自己接管该信号。

当第三方 `.so` 动态库在加载后覆盖注册了进程的 `SIGSEGV` Handler，就会把本应由 JVM 消化的内部信号拦截下来并直接打印堆栈退出，从而造成整个 Java 进程“无故崩溃”。

### 解决思路

遇到此类问题时，通常有三种处理手段：

1. 协调 Native 库移除对 `SIGSEGV` 的接管；
2. 若必须保留 Native 信号处理，需通过 `sigaction` 实现**信号链（Signal Chaining）**，或使用 JVM 提供的 `libjsig.so`（`LD_PRELOAD`）将非 Native 帧产生的 `SIGSEGV` 转回给 JVM 原有 Handler；
3. 排查在堆栈中过滤来自 `libjvm.so` 的信号回调（注意仅在无法修改链接方式时作为兜底）。
