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



#### 字节码增强

#### Policy和ProtectionDomain



## mockito

mockito目前已经完全可以替代easymock/PowerMock两大上古神器了，不仅能够覆盖他们的功能，在易用性和新特性上甚至更强，例如在mockito要做对静态方法进行mock：

```
 @Test
    public void staticMockTest() throws IOException {
        UserGroupInformation ugi = UserGroupInformation.getCurrentUser();
        System.out.println(ugi.getUserName());
        //build mock
        MockedStatic mockedStatic = Mockito.mockStatic(DelegateObject.class);
        //build action
        Mockito.when(DelegateObject.staticTest()).thenReturn("test");
        //assert
        Assert.assertTrue("unexpected value:" + DelegateObject.staticTest(),
                "test".equals(DelegateObject.staticTest()));
        //stop mock
        mockedStatic.close();
        //assert
        Assert.assertTrue("unexpected value:" + DelegateObject.staticTest(),
                DelegateObject.staticTest()==null);
    }
```
不仅不需要像PowerMock那样需要特别junit runner以及特别的classloader，而且在运行时还可以随时中断mock