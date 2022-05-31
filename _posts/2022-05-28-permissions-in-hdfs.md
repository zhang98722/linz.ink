---
layout: post
title:  HDFS中的权限控制
date:   2022-05-26
categories:
- hdfs
- permission
  comments: false
---

> 最近一直在测试HDFS的权限相关的内容，基本上把常用的权限控制方式和流程都过了一遍，所以通过写一篇文档总体梳理归纳一下

HDFS对于文件和目录的权限模型基本是基于POSIX模型，其核心模型主要包括：

- 文件/目录：在POSIX/Linux文件系统中，文件或者目录都是Inode
- 角色：角色（principal）是维护和操作系统的用户所持有的权限的集合，主要有Inode的持有者（user，u）、持有者所在的用户组（group，g)以及其他角色（other,o)
- 权限掩码：为了简单准确的分辨权限，POSIX一共有3种权限，分别是读（read/r）、写（write/w）和执行（execute/e），这些权限通过一个8进制的数字作为掩码对不同的角色进行区分，并有一个特别的粘滞位标记（StickBit）用来避免误删，给与不同的角色不同的权限掩码，即POSIX/Linux中的基础权限控制机制
- ACL：权限掩码只能解决单个单个用户/用户组的权限隔离，在多用户/用户组系统种，需要通过ACL来进行扩展支持不同的用户和用户组，其工作模式和权限掩码类似

上述这些核心模型的的有机组装编排，就是整个HDFS的权限的基石

## 角色管理

Hadoop主要通过UserGroupInformation对角色进行维护，其中最主要的包括：

- 超级用户/用户组：超级用户（super-user)是HDFS整个系统中的最高权限，可以通过任何权限检测，默认情况下一般是启动NameNode的系统用户，当然可以通过其他配置（例如Kerberos）指定超级用户，超级用户不一定是HDFS运行的服务器上的系统用户，甚至不同的节点都可以允许不同的超级用户。同时HDFS还可以配置一个超级用户组（super-user group，默认名位supergroup)，隶属于这个组的所有成员也都会被判定为超级用户
- 用户/用户组映射：不论是普通亦或是超级用户或者用户组，都是HDFS内部的控制概念，HDFS本身并不具体维护任何用户/用户组的具体信息，所有的用户或者用户组均来自外部的映射
  - 用户映射：HDFS的用户来源于JVM通过认证的用户的principal，主要有两个：本地用户和Kerberos认证，在运行时中JVM本身持有启动进程用户的principal，如果不做额外配置就会默认使用UserGroupInformation中的LoginModule（LoginModule是Java Authentication Authorization Service，JAAS的用户认证规范的核心接口）实现获取这个principal。如果用户配置了Kerberos则HDFS会使用Krb5LoginModule进行Kerberos的认证并获取Kerberos的principal作为用户
  - 用户组映射：基于超级用户组的设定，HDFS还需要判定用户是否隶属于超级用户组，所以需要通过一个机制来获取用户隶属的用户组。HDFS默认提供基于操作系统的用户组（默认实现，JniBasedUnixGroupsMappingWithFallback，调用jni获取操作系统的用户组信息，如果失败则使用shell）、LDAP（LdapGroupsMapping，通过LDAP协议远程获取用户组信息）、shell（ShellBasedUnixGroupsMapping，通过执行脚本获取用户组信息）等集中实现，用户也可以自己实现自己的用户组映射方式

## 权限掩码



## ACL的扩展

## 权限校验

- Owner/Group/Other角色：每个Inode都有一个Owner表示文件的归属，拥有文件的最高权限，同时也有一个group，可以单独指派全选，除了Owner和Group的均为Other
