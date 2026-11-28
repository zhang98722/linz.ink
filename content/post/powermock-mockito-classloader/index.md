---
title: "从 PowerMock 和 Mockito 看 Java 字节码增强"
description: "从一次 PowerMock 单测引发 HDFS Principal 失效的踩坑出发，剖析双亲委派破坏、Mockito JVMTI Instrumentation 与 ByteBuddy 运行时增强机制。"
slug: "powermock-mockito-classloader"
date: 2022-05-26T00:00:00+08:00
categories:
    - 工程实践
tags:
    - Java
    - 单元测试
    - ClassLoader
    - 字节码增强
    - Mockito
toc: true
---

> 在为项目补齐单元测试的过程中，面对静态方法（`static`）与 `final` 方法的 Mock 需求，先尝试了老牌工具 PowerMock，却在测试 HDFS 相关模块时遇到一个意料之外的类加载冲突。由此顺藤摸瓜对比了 PowerMock 与 Mockito 截然不同的底层字节码增强机制。

---

## PowerMock 踩坑现象

使用 PowerMock Mock 静态方法在简单场景下非常顺手：

```java
@RunWith(PowerMockRunner.class)
@PrepareForTest(StaticTestClass.class)
public class PowerMockTest {

    @Test
    public void staticMethodMockTest() {
        String expectedData = "Good Night";
        PowerMock.mockStatic(StaticTestClass.class);
        EasyMock.expect(StaticTestClass.say()).andReturn(expectedData).anyTimes();
        PowerMock.replayAll();
        Assert.assertEquals(expectedData, StaticTestClass.say());
    }

    public static class StaticTestClass {
        public static String say() {
            return "Hello World";
        }
    }
}
```

但在测试 HDFS 时却意外失败：HDFS 的 `UserGroupInformation` 会根据操作系统 Principal 的 `Class` 类型从当前 Subject 中过滤获取启动用户：

```java
// org.apache.hadoop.security.UserGroupInformation
if (user == null) {
    user = getCanonicalUser(OS_PRINCIPAL_CLASS);
    if (LOG.isDebugEnabled()) {
        LOG.debug("using local user:" + user);
    }
}
```

调试发现：JVM 持有的 Principal 实例与当前代码引用的 `OS_PRINCIPAL_CLASS`，虽然包名与类名完全相同，却分别由**不同的 ClassLoader** 加载，导致类型匹配失败。

---

## 根因：ClassLoader 与双亲委派破坏

### PowerMockRunner 的实现方式

PowerMock 对静态方法的 Mock，依赖自定义类加载器在类加载期改写字节码：

- **`PowerMockRunner`**：借助 JUnit Runner 机制接管测试类的发现与执行；
- **`MockClassLoader`**：对 `@PrepareForTest` 标记的类**刻意中断双亲委派**，绕过父加载器自行加载，并通过 `defineClass` 生成新的 `Class` 对象；
- **`MockTransformer`**：在字节码层面移除 `final` 修饰符、注入静态方法拦截插槽、放开构造方法可见性。

正是因为中断了双亲委派，被 `MockClassLoader` 加载的业务类在引用关联类型时也会继续委托给 `MockClassLoader`，从而与默认 `AppClassLoader` / `BootstrapClassLoader` 加载出的同名类出现“同名不同 Class”的隔离冲突。

### 双亲委派模型回顾

![JVM ClassLoader 层级结构](classloader.png)

标准双亲委派（Parents Delegation Model）保证：加载类时先自底向上委托父加载器查找，找不到才由当前加载器加载。它既保证了全局核心类的唯一性（如 `java.lang.*` 与上下文工厂类），也避免核心类被篡改。

当然，某些架构场景也需要主动打破双亲委派来实现多应用或模块隔离——最典型的就是 Tomcat 的 `WebappClassLoader` 以及阿里开源的 [SOFAArk](https://www.sofastack.tech/projects/sofa-boot/sofa-ark-readme/)：

![Tomcat ClassLoader 隔离结构](tomcat_classloader.png)

打破双亲委派也伴随着代价：顶层加载器无法直接访问底层加载器加载的应用类（容易引发 `ClassNotFoundException`），工具链和诊断复杂度随之升高。

---

## Mockito 的实现思路

切换到新版 Mockito 后，静态方法 Mock 同样可以简洁完成，且完全不需要定制 JUnit Runner，也没有出现上述 ClassLoader 冲突：

```java
@Test
public void staticMockTest() {
    try (MockedStatic<DelegateObject> mockedStatic = Mockito.mockStatic(DelegateObject.class)) {
        mockedStatic.when(DelegateObject::staticTest).thenReturn("test");
        Assert.assertEquals("test", DelegateObject.staticTest());
    }
    Assert.assertNotEquals("test", DelegateObject.staticTest());
}
```

跟踪源码可知，Mockito 并没有靠自定义 ClassLoader 重写加载链，而是通过 `org.mockito.plugins.MockMaker` SPI 调用 **ByteBuddy** 修改字节码，再借助 **JVMTI `Instrumentation`** 机制对已加载进 JVM 的目标类进行**运行时动态重定义（Retransform）**。

---

## 基于 JVMTI 的运行时代码增强

[JVMTI（JVM Tool Interface）](https://docs.oracle.com/javase/8/docs/platform/jvmti/jvmti.html) 是 JVM 提供的原生底层管理接口，具备监控与控制内存、线程、堆栈、断点以及类字节码的能力。Java 层对其代码增强能力进行了封装，即 `java.lang.instrument.Instrumentation`。

ByteBuddy 提供的 `ByteBuddyAgent#install` 会在运行时生成临时 Agent Jar，并通过 `VirtualMachine.attach` 动态挂载到当前 JVM 进程获取 `Instrumentation` 实例，进而在不破坏原有 ClassLoader 体系的前提下直接改写目标类字节码。

阿里开源的线上诊断神器 [Arthas](https://arthas.aliyun.com/doc/) 同样基于 `Instrumentation` 机制实现（如 `jad` 反编译、`watch` 观测入参返回值、`trace` 耗时追踪、`redefine` 热替换等）。需注意线上使用 `redefine` 修改字节码后效果会跟随进程生命周期，操作务必谨慎。

---

## 小结

两种测试增强方案代表了截然不同的字节码修改路径：

- **PowerMock**：通过自定义 ClassLoader 切断双亲委派并在加载前改写字节码，一旦遇到对核心类或强类型隔离敏感的框架（如 Hadoop/HDFS）容易触发类加载冲突；
- **Mockito + ByteBuddy**：依托 JVMTI `Instrumentation` 在运行时原地重转换已加载类，保持原有 ClassLoader 体系不变，侵入性更低、兼容性更好。
