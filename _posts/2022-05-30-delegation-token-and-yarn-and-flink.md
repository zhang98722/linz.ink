---
layout: post
title:  Delegation Token、Yarn与Flink
date:   2022-05-30
categories:
 - hadoop
 - flink
 - DelegationToken
comments: false
---

> 在Kerberos环境中，每当需要访问一个新服务时都需要获取服务实例对应的TGS，这导致在大规模集群中可能需要频繁进行实例部署/回收时对Kerberos的KDC造成很大的访问压力，因此Hadoop设计了成本大幅降低的Delegation Token机制来进行安全校验的短路绕过Kerberos同时又能保证整体的安全性

## Delegation Token

#### 原理

![Delegation Token和HDFS](/images/20220528/delegation_token_hdfs.png)

上图展示了Delegation Token能够生效的原理，左侧位应用/终端正常使用基于Kerberos认证HDFS的业务流程：

 - 在不使用Delegation Token的情况下，应用/终端用户在第一次访问每个NameNode实例时，都会进行Kerberos认证（如果能够使用启动进程的Kerberos principal只需要进行TGS校验即可，否则还需要进行AS_REQ认证），之后访问DataNode使用Block的Block Access Token即可
 - 在分布式任务（也就是可能需要频繁进行实例部署/回收的场景）时，如果应用持有有效的Delegation Token则可以直接通过Delegation Token证明自己的身份，不需要再通过任何Kerberos的认证流程（如果Delegation Token不存在或者失效则会降级为Kerberos或者抛出异常），从而减少了对Kerberos的访问

Delegation Token作为一个对Kerberos的补充和扩展，其生命周期主要分为：

 - 用户通过Kerberos认证与NameNode进行双向认证，保证双方已经处于一个安全的上下文中
 - 用户通过

#### GSSKrb5Client

## Yarn与Delegation Token

## Flink与Yarn

#### 参考资料

- https://www.jianshu.com/p/617fa722e057
- https://nightlies.apache.org/flink/flink-docs-release-1.11/zh/ops/security-kerberos.html
- 