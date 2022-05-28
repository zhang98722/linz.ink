---
layout: post
title:  从PowerMock到classloader
date:   2022-05-26
categories:
  - test
  - classloader
comments: false
---

> 最近的工作重心在为项目补齐单元测试，因此需要使用例如mockito/PowerMock/easymock等工具进行mock来构造测试场景，在使用PowerMock的过程就遇到了神奇的问题

## PowerMock

在mock static/final方法时，PowerMock是上古的强力工具（相对于更加简单强大的mockito），所以在进行技术选型时，第一时间就对PowerMock进行了测试，mock操作简单效果符合预期：

```
@RunWith(PowerMockRunner.class)
@PrepareForTest(StaticTestClass.class)
public class PowerMockTest {

    @Test
    public void staticMethodMockTest() throws IOException {
        String expectedData = "Good Night";
        PowerMock.mockStatic(StaticTestClass.class);
        EasyMock.expect(StaticTestClass.say()).andReturn(expectedData).anyTimes();
        PowerMock.replayAll();
        Assert.assertEquals(expectedData, StaticTestClass.say());
    }

    public static class StaticTestClass{
        public static String say(){
            return "Hello World";
        }
    }

}
```
但是在测试HDFS时，却遇到了意外：HDFS默认会使用启动用户的principal作为当前的fileSystemOwner，但是在PowerMock的场景中，却无法成功获取启动用户的principal，导致HDFS启动失败。

经过debug跟踪，发现最终的原因是UserGroupInformation尝试通过principal的class类型来过滤jvm已经持有的principal来获取操作系统的用户principal：

```
   // use the OS user
      if (user == null) {
        user = getCanonicalUser(OS_PRINCIPAL_CLASS);
        if (LOG.isDebugEnabled()) {
          LOG.debug("using local user:"+user);
        }
      }
```

其中这个OS_PRINCIPAL_CLASS会根据操作系统进行适配，例如在使用Oracle JDK时如果Windows为com.sun.security.auth.NTUserPrincipal而在Linux下为com.sun.security.auth.NTUserPrincipal，然而在过滤过程中，操作系统持有的principal和当前运行时的principal的class却是由于不同的classloader创建，虽然他们的包名类名都完全一样，却无法正常适配。

## ClassLoader

为什么同样的包名和类名，却由不同的ClassLoader来加载呢？

#### PowerMockRunner

带着疑问我们找来PowerMock的文档和源码，既然是因为引入PowerMock才出现问题，肯定是PowerMock做了什么特别的事情，在一番探索之下，果然找到了罪魁祸首：PowerMock对于静态方法的mock是通过自定义的ClassLoader来实现的,当特定的需要mock的类加载时，对类的字节码进行改造以提供能够动态修改的插槽，后续再通过api在运行时将需要mock的内容填入插槽以达到特定的mock效果

其中涉及到几个核心的对象：

 - PowerMockRunner：依托于Junit的Runner机制，在进行测试用例的发现、组装的过程中识别是否需要通过自己的ClassLoader进行对类的改造
 - MockClassLoader：PowerMock自定的ClassLoader，通过注解或者其他机制来标记哪些类会通过这个ClassLoader进行改造，其核心功能主要有三部分构成
   - 判断是否需要进行mock改造
   - 中断正常的双亲委派，方便后续由自己进行class的mock和加载
   - 如果需要自己进行mock和加载，通过字节码增强来改造class，最后通过native的defineClass方法将改造后的字节码加载为class
 - MockTransformer：具体的改造方式，例如移除类的final标记、提供静态方法的修改插槽、将所有的构造方法都标记为public等

而我们出现问题的点就是这里被PowerMock中断的ClassLoader双亲委派机制，导致mock后的类在加载其他类时只能从MockClassLoader加载，导致特定的类被MockClassLoader和JVM默认的ClassLoader分别加载和实例化，最终无法进行正确适配

#### 双亲委派机制

上面说到中断双亲委派，那为什么中断双亲委派会有如此大的影响呢？这就要从ClassLoader的类型以及类是具体如何从ClassLoader加载说起了，首先JVM的ClassLoader的分类如图：

![ClassLoader](/images/20220527/classloader.png)

BootstrapClassLoader和ExtClassLoader都是JVM本身的核心ClassLoader并且优先级极高，主要是加载JVM维持自己运行时的class，而我们业务开发的类实际都是AppClassLoader进行加载，当然我们也可以继承AppClassLoader定制我们自己的ClassLoader。

当底层的ClassLoader需要加载一个class时，ClassLoader首先会查询自己是否加载过这个class，如果有就直接返回，如果没有则会向自己的上层ClassLoader进行查询，如果上层ClassLoader有加载记录则返回class否则返回null，而上层的ClassPath也会做同样的操作一直到顶层ClassLoader，最终如果所有ClassLoader都没有加载过这个class，则底层会收到其上层返回的null查询结果，于是底层ClassLoader就自己加载这个class并返回。这种父级优先的类加载模式就叫做Parents Delegation Model，可能是翻译的问题，在中文就变成了大家所熟知的**双亲委派**

双亲委派很好的解决了类的重复加载问题（如果类可以重复加载，则会出现两个对象进行比较时明明是同样的包名和类名但是他们却不是同样的class无法进行比较的情况，参考上文所描述的PowerMock中发生的问题），保证了class的全局唯一同时也就保证了应用上下文的统一（应用的上下文往往是通过基于对象或者全局静态类的工厂来维护，例如经典的Spring的BeanFactory/ApplicationContext），同时系统核心类也只能通过Bootstrap/Ext ClassLoader进行加载，避免JVM的核心类被轻易篡改；但是有时候我们也需要故意的中断双亲委派去适配一些特定的场景，最经典的就是tomcat的多应用部署：

![Tomcat_ClassLoader](/images/20220527/tomcat_classloader.png)

Tomcat通过使用不同的ClassLoader并且打破双亲委派最终实现了多个应用的隔离部署，基本能够获得和C#的AppDomain类似的特性，类似的还有阿里开源的 [SOFAArk](https://www.sofastack.tech/projects/sofa-boot/sofa-ark-readme/)，也是通过类似的机制实现了类隔离和应用/模块的隔离部署

双亲委派机制在保护Java核心API的同时，也不并不是没有付出成本的，其中最核心的就是顶层ClassLoader由于受到自身约束（例如ExtClassLoader只会加载rt.jar中的内容）无法加载底层ClassLoader加载的类（当一个对象需要获取某些类依赖时，会使用当前对象的ClassLoader，例如ExtClassLoader加载的类在需要其他类依赖时，也会使用ExtClassLoader进行加载，如果自身没有加载也只会向上询问BootstrapClassLoader，无法加载到应用级别的类）最终抛出ClassNotFound的异常，这个在做一些底层优化的时候就只能使用JVM本身的机制（例如根据包名、类名等进行过滤）来进行增强，能够使用的工具链也都会受到限制（因为他们没有被ClassLoader被加载）

## Mockito

既然PowerMock在进行静态方法Mock的时候出现了问题，那新生代的工具例如Mockito是否也有类似的问题呢？带着这个疑问，我们对Mockito也进行了测试，Mockito的用法和PowerMock/EasyMock类似，以下为对一个静态方法进行mock：

```
  @Test
    public void staticMockTest() throws IOException {
        //build mock
        MockedStatic mockedStatic = Mockito.mockStatic(DelegateObject.class);
        //build action
        Mockito.when(DelegateObject.staticTest()).thenReturn("test");
        //assert
        Assert.assertEquals("mocked started", "test", DelegateObject.staticTest());
        //stop mock
        mockedStatic.close();
        //assert
        Assert.assertNotEquals("mocked stopped", "test", DelegateObject.staticTest());
    }
```
值得关注的是Mockito并不需要依赖于特定的Junit Runner，而且提供了可以自主进行mock中断的特性让mock变得更加灵活，并且在测试中也没有出现类似在使用PowerMock中出现的类的问题，不仅让人好奇Mockito是依托于什么机制实现的针对静态方法的mock的呢？

#### ByteBuddy & Instrument

虽然官方文档没有详细描述但是通过代码跟踪很快就能定位到Mockito是



