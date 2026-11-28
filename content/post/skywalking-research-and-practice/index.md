---
title: "SkyWalking 调研与生产实践"
description: "横向对比 Pinpoint、SkyWalking 与 CAT，深入拆解 SkyWalking 模块架构、OpenTracing 数据模型与生产两轮压测调优过程。"
slug: "skywalking-research-and-practice"
date: 2019-03-23T00:00:00+08:00
categories:
    - 分布式系统
    - 架构设计
tags:
    - SkyWalking
    - APM
    - 链路追踪
    - ElasticSearch
toc: true
---

## APM 与调用链跟踪

随着业务规模扩大以及对内排障效率、对外 SLA 的要求提升，系统可观测性主要聚焦四个维度：

- **第三方依赖健康度**：及时识别外部波动并触发降级或故障转移；
- **容器与基础设施资源**：实时掌握 CPU、内存、线程、网络带宽，支撑扩缩容与流量调度；
- **调用量统计与容量规划**：识别突发流量并提前做好应急准备；
- **自身业务瓶颈与异常诊断**：跨服务/跨中间件串联完整请求路径。

传统单点监控在微服务化后很难串联跨节点上下文，于是引入了基于统一 `traceId` 的**分布式调用链跟踪**与 **APM** 体系。

### 开源产品对比：Pinpoint / SkyWalking / CAT

调研阶段主要选取了开源完成度较高的 Pinpoint、SkyWalking 与 CAT 进行横向对比：

- **Pinpoint**：老牌成熟 APM（[naver/pinpoint](https://github.com/naver/pinpoint)），支持 Java/PHP 探针，基于 HBase 存储，探针采集粒度很细（性能开销约 10%~20%），适合 PB 级时序存储但多维检索与二次开发扩展偏弱。

![Pinpoint 拓扑界面](pinpoint_server-map.png)

- **SkyWalking**：基于 OpenTracing 理念与「微核 + 插件」架构（[apache/skywalking](https://github.com/apache/skywalking)），默认以 ElasticSearch 作为数据容器，检索维度丰富且扩展性强，中文社区沟通高效。

![SkyWalking 监控面板](skywalking-dashboard.png)

- **CAT**：美团开源（[dianping/cat](https://github.com/dianping/cat)），监控告警与自定义业务指标非常成熟，但采用代码侵入式手动埋点，侧重指标监控而非全链路 Trace 串联。

![CAT 监控界面](CAT.png)

### 整体模块抽象对比

三者虽然存储与接入方式不同，但核心架构模块高度相似（Agent 采集 → Collector 接收 → Aggregator 聚合告警 → Web 查询展示）：

![APM 核心模块用例图](模块用例图.png)

---

## SkyWalking 架构与核心设计

### 1. 模块构成

![SkyWalking 模块集成架构](integration.jpg)

SkyWalking 拆分为三大模块：

- **Agent**：无侵入采集 Tracing 与 Metric 并通过 gRPC 上报；
- **OAP（Observability Analysis Platform）**：集成了 Collector、Aggregator 与 Alarm，支持集群部署并将分析结果持久化到 ElasticSearch / H2 / MySQL 等存储；
- **Webapp**：前后端分离，通过 GraphQL 向 OAP 集群查询并渲染展示。

Agent 与 OAP 均遵循「微核 + 插件」架构设计，详细剖析见：[从 SkyWalking 看如何设计「微核 + 插件式」高扩展框架](/p/skywalking-micro-core-architecture/)。

此外，SkyWalking 在特性上还支持：JVM 参数配置覆写、OAP Collector/Aggregator 角色分离、Kubernetes/Service Mesh 适配、OAL（Observability Analysis Language）指标分析脚本以及 Webhook 告警静默机制。

### 2. 数据容器与存储权衡

以默认存储 ElasticSearch 为例：ES 的优势在于强大的多维条件过滤、分片高可用与批量写入吞吐，劣势在于大量预建索引导致数据密度偏低。SkyWalking 对此做了巧妙折衷——将最占空间的调用链详情序列化并 Base64 编码存入 `data_binary`（标记为 `not_analyzed` 不建索引），仅对服务、接口、耗时、状态等高频检索维度建立索引。

### 3. 数据结构与 OpenTracing 模型

SkyWalking 的 ES 索引分为四类：

- **维度元数据（`skywalking_*_inventory`）**：service、instance、endpoint、network_address；
- **原始数据**：调用链分段（`skywalking_segment`）与 JVM/Envoy 指标；
- **二次统计指标与慢 SQL**：如 `skywalking_endpoint_cpm_hour`、`skywalking_top_n_database_statement`；
- **关联与控制**：服务拓扑关系及告警记录。

调用链数据遵循 [OpenTracing](https://opentracing.io/) 标准模型：

![OpenTracing 基本结构](openTracing基本结构.png)

- **SpanContext / Baggage**：负责进程内（ThreadLocal）与跨进程上下文传递；
- **Trace & Span**：一次完整请求由多个具有父子或并列关系的 Span 组成，每个 Span 携带 Tag 与异常 Log。

![Span 间的调用关系](span间的关系.png)

![Span 时间线调用顺序](span的调用顺序.png)

一条典型的 `skywalking_segment` 记录如下：

```json
{
  "trace_id": "52.70.15530767312125341",
  "endpoint_name": "Mysql/JDBI/Connection/commit",
  "latency": 0,
  "start_time": 1553076731212,
  "end_time": 1553076731212,
  "endpoint_id": 96142,
  "service_instance_id": 52,
  "service_id": 2,
  "time_bucket": 20190320181211,
  "is_error": 0,
  "segment_id": "52.70.15530767312125340",
  "data_binary": "CgwKCjRGnPvp5eikyxs..."
}
```

可以看到原生检索字段集中在时间、服务、实例、接口与耗时状态，尚不包含 `orderId`、`messageId` 等业务关键字字段，若有按业务单号精确定位的需求，需在探针与存储层做针对性扩展。

而指标类索引（如 `skywalking_endpoint_cpm_hour`）则简洁得多：

```json
{
  "total": 8900,
  "service_id": 5,
  "time_bucket": 2019031816,
  "service_instance_id": 5,
  "entity_id": "7",
  "value": 148
}
```

---

## 工程实现要点

SkyWalking 的工程质量非常高，结构简洁清晰、二次开发成本低，既覆盖核心需求又避免了过度封装。

### Agent 端

Agent（`apm-sniffer`）一方面通过 `BootService` + `ServiceManager` 管理 JVM 采集、gRPC 连接、数据上报等本地组件生命周期；另一方面借助 ByteBuddy 构造 Java Agent，依据 `PluginDefine` 无侵入织入字节码：

```java
new AgentBuilder.Default(byteBuddy)
    .ignore(
        nameStartsWith("net.bytebuddy.")
        .or(nameStartsWith("org.slf4j."))
        .or(nameStartsWith("org.apache.logging."))
        .or(nameStartsWith("org.groovy."))
        .or(nameContains("javassist"))
        .or(nameContains(".asm."))
        .or(nameStartsWith("sun.reflect"))
        .or(allSkyWalkingAgentExcludeToolkit())
        .or(ElementMatchers.<TypeDescription>isSynthetic()))
    .type(pluginFinder.buildMatch())
    .transform(new Transformer(pluginFinder))
    .with(new Listener())
    .installOn(instrumentation);

ServiceManager.INSTANCE.boot();
```

扩展探针只需定义切点 `InstanceMethodsInterceptPoint` 与拦截实现 `InstanceMethodsAroundInterceptor`（提供 `beforeMethod`、`afterMethod`、`handleMethodException` 三个回调），并可配合 `witnessClasses` 适配不同中间件版本。

### OAP 服务端

OAP 通过 `library-module` 实现模块化：`core` 约定 `cluster`、`storage`、`query`、`receiver`、`alarm` 等核心接口，各 Module 独立实现互不侵入，存储层可从 H2 内存库平滑切换为 ES 甚至 TiDB。

---

## 初步实践与两轮生产测试

整个验证过程分为线下测试与两轮生产测试：

### 1. 线下测试

测试环境：物理机虚拟单机 ES 6.5（4C8G）、单机 OAP v6.1.0-SNAPSHOT（4C8G）以及 `A -> B -> C -> D` 4 个 Spring Cloud 应用（200 QPS）。

![线下测试拓扑图](测试拓扑图.png)

![OAP 机器监控](OAP监控.png)

![ES 机器监控](es机器监控.png)

![服务监控面板](服务面板.png)

![测试调用链详情](测试调用链.png)

线下结果符合预期，同时确认了 OAP 与 ES 对 CPU 与网络 I/O 较为敏感。

### 2. 第一次生产小规模测试（暴露瓶颈）

环境：复用现有 ES 6.0 集群（3 节点）+ OAP 2C4G × 2 + 2 个业务实例。

![业务机器 CPU 负载](dp1-cpu.png)

业务应用接入 Agent 后 CPU 增幅不明显，但 OAP 所在机器频繁触发缓冲丢弃日志：

> `One trace segment has been abandoned, cause by buffer is full.`  
> `Collector traceSegment service doesn't response in xxx seconds.`

![第一次测试 OAP CPU](第一次测试CPU.png)

![第一次测试网络负载](第一次测试网络.png)

排查源码发现：Agent 与 OAP 间采用单条阻塞式长连接上报；当 OAP 写入 ES 阻塞或自身 CPU（2C）打满时，Agent 本地环形缓冲很快写满只能丢弃数据。此外还暴露出两个版本兼容性问题：
- ES 6.0 缺少 6.3+ 的部分查询特性，导致部分面板检索报错；
- 老版本 Kafka 不支持 Header，启用 Kafka 探针会直接影响业务，当即移除该探针。

### 3. 第二次生产测试（独立集群与探针扩展）

更换为独立资源：腾讯云托管 ES 6.4（4C16G SSD × 3）、OAP（16C32G standalone，JVM 24G），逐步接入 8 个生产实例（日均约 5000 万条 Segment，7 天滚动保存约 3.15 亿条 / 158GB）。

![第二次测试 OAP 负载](二次测试.png)

![第二次测试 ES 监控](二测es监控.png)

结果非常稳定：无延迟与丢包现象，3 节点 SSD ES 写入轻松承载，OAP 内存占用约 10GB+（预计 8C16G 即可支撑十万 CPM 级别）。

为了弥补原生探针缺少请求体导致排障上下文不足的问题，我们还二次扩展了 **OkHttp** 与 **SpringMVC** 探针，补充采集 `requestBody` / `responseBody`，大幅减少了对 ELK 日志检索的依赖。

---

## SkyWalking 展望与扩展方向

SkyWalking 作为 APM 与调用链平台已经非常优秀，但在偏重业务排障的场景下仍有几点待补齐：

1. **高可靠上报**：探针本地队列长度权衡与优雅停机时缓冲落盘；
2. **输入输出与业务字段检索**：原生 `data_binary` 不可检索，无法直接按 `orderId`、`requestId` 精确定位单次调用；
3. **三方依赖稳定性指标**：强化对外部三方接口的健康度与查得率度量。

后续团队可优先在以下方向做轻量扩展：增加日志/异构 Receiver 整合 ELK、扩展核心业务字段索引、完善关键组件探针采集，以及结合 [Metric Exporter](https://github.com/apache/skywalking) 补齐自定义业务指标监控。
