---
title: "终于从某厂离职，聊聊 JDK 判断文件存在的一个坑"
description: "NFS 上明明存在的文件，为什么会在网络不稳定时偶发地被判断为不存在，而且没有异常？从 File.exists() 的底层实现聊起。"
slug: "java-file-exists-nfs"
date: 2025-04-01T00:00:00+08:00
categories:
    - 工程实践
tags:
    - Java
    - JDK
    - NFS
    - 文件系统
toc: true
draft: false
---

终于从某厂离职了。

有不少东西想写，但很多内容涉及公司的具体业务，需要保密，没办法拿出来分享。先挑一个可以脱离业务背景讲清楚的技术问题：JDK 判断文件是否存在时，一个很容易被忽略的坑。

## 明明存在的文件，偶尔却查不到

这个问题在 NFS 上的表现很奇怪：**一个明明存在的文件，在网络不稳定时，会偶发地被程序判断为不存在，而且没有任何异常抛出。** 等到回头检查，文件又能正常访问。

代码可能简单到只有这几行：

```java
File file = new File("/mnt/shared/example.dat");
if (!file.exists()) {
    // 按“文件不存在”处理
}
```

调用没有抛异常，程序正常走进了“文件不存在”的分支。单看这段逻辑，很容易把排查方向放到文件生成时机、路径拼接，或者文件是不是被其他进程删掉了。

**最麻烦的是，故障发生时缺少线索，回头检查时又很难复现。** `exists()` 没有把底层错误带上来；如果应用也没有额外记录，事后能看到的往往只有后续业务行为。即便系统日志里留下了 NFS 异常，也还需要把它和当时那次文件判断对应起来，排查和回溯的成本都很高。

问题就在这个看似明确的 `false` 上：它可能表示文件不存在，也可能只是这一次没能查到文件状态。

## File.exists() 到底检查了什么

以 **OpenJDK 8 的 Unix 实现**为例，`File.exists()` 在完成安全检查和路径有效性判断后，会读取文件属性，检查其中有没有 `BA_EXISTS` 标记。核心代码是：

```java
return ((fs.getBooleanAttributes(this) & FileSystem.BA_EXISTS) != 0);
```

沿着 [File.java](https://github.com/openjdk/jdk8u/blob/master/jdk/src/share/classes/java/io/File.java) 和 [UnixFileSystem.java](https://github.com/openjdk/jdk8u/blob/master/jdk/src/solaris/classes/java/io/UnixFileSystem.java) 继续往下看，会经过 native 方法 `getBooleanAttributes0()`，最后调用 C 库的 `stat64()` 获取文件状态。与“是否存在”有关的逻辑，可以简化成：

```text
属性标记 = 0
如果 stat64 成功：
    设置 BA_EXISTS
    根据文件类型，补充普通文件、目录等标记
返回属性标记
```

`stat` 这一族接口成功时返回 `0`，失败时返回 `-1`，并通过 `errno` 给出失败原因。例如，路径不存在和路径中的目录不允许访问，就是两种不同的错误。参见 [stat(2) 手册](https://man7.org/linux/man-pages/man2/stat.2.html#ERRORS)。

但在这条 JDK 实现路径中，**只要 `stat64()` 失败，就不会设置 `BA_EXISTS`，最终 `exists()` 都会返回 `false`。** 具体失败原因没有继续传给 Java 调用方。成功后的文件类型判断，只负责补充普通文件、目录等标记。相关实现见 [UnixFileSystem_md.c](https://github.com/openjdk/jdk8u/blob/master/jdk/src/solaris/native/java/io/UnixFileSystem_md.c)。

也就是说，底层原本有更具体的错误信息，到了这个布尔接口，只剩下了一个“否”。

## 为什么 NFS 会让这个问题更明显

在日常使用本地文件系统时，这个区别可能不太显眼，尽管权限等问题同样能让查询失败。

到了 NFS，路径看起来还是普通路径，获取文件状态却可能需要访问远端服务器。一旦网络不稳定，查询就多了一种失败的可能。结合前面的实现，便能理解这种现象为什么会发生：

```text
远端文件仍然存在
    → 查询需要访问 NFS 服务端
    → 网络故障导致查询最终返回错误
    → stat64 失败
    → File.exists() 返回 false
    → 上层代码按“文件不存在”处理
```

文件并没有消失，但在程序眼里，它已经“不存在”了。如果后续逻辑会重新生成文件、重建任务，或者清理关联记录，一次短暂的网络问题就可能进一步影响业务。

这里需要补充一个条件：**网络故障不一定让调用返回 `false`，也可能让它一直等。** Linux NFS 默认的 `hard` 挂载会持续重试，表现为调用长时间阻塞；`soft` 或 `softerr` 挂载在达到重试阈值后，才会分别返回 `EIO` 或 `ETIMEDOUT`。只有错误返回到上述 JDK 路径，才会被表现成 `false`。

另外，NFS 有属性缓存，有些查询能直接使用缓存，有些需要访问服务端。这也解释了为什么不能只靠“断网后调用一次”就稳定复现。挂载与缓存行为可以参考 [nfs(5) 手册](https://man7.org/linux/man-pages/man5/nfs.5.html#MOUNT_OPTIONS)；其中也提醒，`soft` 超时在某些情况下有数据损坏风险，不适合作为解决这个问题的简单开关。

## 怎样保留真正的失败原因

很自然会想到，把旧的 `File` API 换成 NIO：

```java
boolean exists = Files.exists(path);
```

但 **`Files.exists()` 同样会把“不存在”和“无法确定”都返回为 `false`**，这一点在[官方文档](https://docs.oracle.com/javase/8/docs/api/java/nio/file/Files.html#exists-java.nio.file.Path-java.nio.file.LinkOption...-)中有明确说明。`Files.notExists()` 也不是它的简单取反：无法判断时，两个方法都可以返回 `false`。

如果确实需要先探测文件状态，可以使用会抛出 `IOException` 的 `Files.readAttributes()`，把路径缺失和其他查询错误分开处理：

```java
static boolean existsOrThrow(Path path) throws IOException {
    try {
        Files.readAttributes(path, BasicFileAttributes.class);
        return true;
    } catch (NoSuchFileException e) {
        return false;
    }
}
```

在 OpenJDK 8 的 Unix 实现中，路径缺失对应的 `ENOENT` 会映射为 `NoSuchFileException`；权限拒绝等错误则会以其他异常继续抛出，具体映射见 [UnixException.java](https://github.com/openjdk/jdk8u/blob/master/jdk/src/solaris/classes/sun/nio/fs/UnixException.java)。这样，上层至少有机会记录失败原因，再决定是否重试，而不会直接进入“文件不存在”的分支。

这个例子默认跟随符号链接，“路径缺失”也可能是父目录或链接目标不存在。它依然受 NFS 缓存和重试机制影响；改善的是错误处理方式，不会让网络查询变得可靠。

如果下一步本来就是读取文件，我更倾向于直接打开、读取，再处理操作本身的异常。毕竟先检查再读取，中间文件状态仍然可能变化，一次 `exists()` 成功也保证不了后续访问成功。

这类问题给我的提醒是：**文件存在、文件不存在、暂时无法确定，是三种不同的状态。** 一个布尔值把后两种情况合在了一起，看起来简洁，却把最需要保留的故障信息丢掉了。尤其在 NFS 上，当“偶发文件不存在”又找不到报错时，值得沿着这条调用链再往下看一层。
