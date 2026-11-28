---
title: "Delegation Token、YARN 与 Flink 安全认证解析"
description: "剖析 Hadoop Delegation Token 如何降低 Kerberos KDC 压力、SASL 三阶段握手协议，以及 YARN ContainerLocalizer 与 Flink 的 Token 分发机制。"
slug: "delegation-token-yarn-flink"
date: 2022-05-30T00:00:00+08:00
categories:
    - 分布式系统
    - 中间件与存储
tags:
    - Hadoop
    - HDFS
    - YARN
    - Flink
    - Kerberos
toc: true
---

> 在启用 Kerberos 的大规模集群中，如果成百上千个分布式作业容器每次启动或重建都直接向 KDC 申请 TGS 票据，KDC 极易成为性能瓶颈。Hadoop 为此设计了 **Delegation Token** 机制：在首次安全上下文认证后签发轻量级令牌，在后续容器调度中短路绕过 Kerberos，同时维持同等安全边界。

---

## Delegation Token 工作原理

![Delegation Token 与 HDFS 认证对比](delegation_token_hdfs.png)

### 为什么需要 Delegation Token

- **无 Delegation Token**：应用每次访问 NameNode 都必须完成 Kerberos 认证（持有进程 Principal 时走 TGS 校验，否则需完整 AS_REQ），访问 DataNode 则使用 Block Access Token。
- **启用 Delegation Token**：在分布式任务（容器频繁启停）场景下，客户端只需携带有效的 Delegation Token 即可向 NameNode 证明身份，不再频繁请求 KDC（Token 缺失或过期时再按策略降级或报错）。

完整生命周期如下：

1. 客户端先通过 Kerberos 与 NameNode 完成双向安全认证；
2. 通过 `ClientProtocol` 向 NameNode 申请 Delegation Token；
3. 客户端将 Token 一并提交给 YARN ResourceManager（RM）；
4. RM 调度容器时将 Token 分发到各工作节点；
5. 容器内 HDFS 客户端优先使用 Delegation Token 完成 SASL 认证；
6. Token 临近过期时由 RM 统一向 NameNode 续期并重新下发。

### 颁发、续期与持久化

NameNode 通过 `ClientProtocol` 暴露 `getDelegationToken`、`renewDelegationToken` 与 `cancelDelegationToken` 三个核心接口；内部由 `DelegationTokenSecretManager` 维护，并通过 NameNode 的 EditLog / FsImage 持久化以保障 HA 切换不丢失。

### SASL 握手过程

HDFS 客户端与服务端之间的认证依托 SASL 协议完成（参考 `org.apache.hadoop.security.SaslRpcClient#saslConnect`），握手分为 `NEGOTIATE`、`CHALLENGE`、`SUCCESS` 三个阶段：

1. 客户端连接服务端并发送初始协商请求；若为 Simple 模式服务端直接返回 `SUCCESS`，否则返回 `NEGOTIATE` 与支持的认证方式清单：

```yaml
state: NEGOTIATE
auths:
  - method: "TOKEN"
    mechanism: "DIGEST-MD5"
    protocol: ""
    serverId: "default"
    challenge: 'realm="default", nonce="RSRMhaQdSoMpYJWFTexUObsZ8QMvEUqoAbpFh+ys", qop="auth", charset=utf-8, algorithm=md5-sess'
  - method: "KERBEROS"
    mechanism: "GSSAPI"
    protocol: "nn"
    serverId: "mynamenode.example.com"
```

2. 客户端按优先级轮询认证协议（`selectSaslClient`）：`TOKEN`（Delegation Token）优先级高于 `KERBEROS`，只要本地存在有效 Token，就会基于 `DIGEST-MD5` 计算 `evaluateChallenge` 并回传服务端，从而短路跳过 Kerberos。
3. 服务端校验通过后返回第二次 `CHALLENGE` 报文：

```text
state: CHALLENGE
token: 0x050401ff000c000000000000575e85d601010000853b728d5268525a1386c19f
```

4. 客户端完成二次挑战响应后，服务端返回 `SUCCESS`，加密/认证的 Socket 会话正式建立。

> 注意：对于低于 1023 的特权端口，即使启用 Kerberos 仍可能涉及特殊兼容策略，具体受 `dfs.data.transfer.protection` 与 `nfs.allow.insecure.ports` 控制（详见 [hdfs-default.xml](https://hadoop.apache.org/docs/r3.3.3/hadoop-project-dist/hadoop-hdfs/hdfs-default.xml)）。

---

## YARN 如何管理与分发 Token

![YARN 中的 Delegation Token 流转](delegation_yarn.png)

在 YARN 调度链路中，Token 流转遵循四步：

1. 客户端向 NameNode 申请 Delegation Token；
2. 提交作业给 YARN RM 时附带该 Token；
3. RM 收到后立即执行一次 `renew` 校验有效性，并将作业与 Token 下发到对应节点；
4. 当 Token 达到生命周期的 90% 时由 RM 统一续期刷新，作业结束后统一向 NameNode 申请撤销。

至于 Token 如何注入到各个 Worker 容器中，关键在于 NodeManager 的 **Localizer** 机制（参考 `ContainerLocalizer#runLocalization`）：YARN 会为每个容器准备本地 Token 文件，容器进程启动时从该路径读取 Token 并注入当前 `UserGroupInformation`（UGI）。

---

## Flink on YARN 的认证模式

Flink 与 HDFS 交互时的 Kerberos 配置主要围绕三个核心参数：

- `security.kerberos.login.use-ticket-cache`：是否复用操作系统本地票据缓存
- `security.kerberos.login.keytab`：Kerberos Keytab 文件路径
- `security.kerberos.login.principal`：Kerberos Principal

部署到 YARN 时，Flink 根据是否配置 Keytab 自动采取两种策略：

- **配置了 Keytab**：通过 `YarnApplicationFileUploader#registerSingleLocalResource` 将 Keytab 上传至 HDFS 随作业分发，各容器运行时独立使用 Keytab 完成 Kerberos 登录（受 `yarn.security.kerberos.ship-local-keytab` 控制）。
- **未配置 Keytab**：通过 `org.apache.flink.yarn.Utils#setTokensFor` 在作业提交前获取 HDFS / HBase 等组件的 Delegation Token，写入 `ByteBuffer` 并注入 `ContainerLaunchContext`，交由 YARN RM 统一托管分发与续期。
