---
title: "从 SkyWalking 看如何设计「微核 + 插件式」高扩展框架"
description: "结合 Eclipse 与 Apache SkyWalking 的 Agent/OAP 架构，拆解微内核与插件化扩展设计模式及其与 Dubbo SPI 模式的取舍。"
slug: "skywalking-micro-core-architecture"
date: 2018-11-26T00:00:00+08:00
categories:
    - 架构设计
tags:
    - SkyWalking
    - 微内核
    - 插件化
    - SPI
toc: true
---

在设计需要长期演进的中间件或基础框架时，高可用、高性能之外，**可扩展性**往往决定了系统生命周期的长度。在单体或框架内部架构上，分层设计、模块化与「微核 + 插件」是常见的演进路径。Apache SkyWalking 的 Agent 与服务端 Collector（OAP）正是微核 + 插件模式的典型代表。

---

## 经典的微核模型：以 Eclipse 为例

Java 生态中最早将微核 + 插件体系发挥到极致的案例是 Eclipse：

- **微核（Core / Runtime）**：提供底层资源虚拟化与标准化生命周期规范，暴露统一接口；
- **插件（Plugin）**：作为独立业务单元按需加载、激活与停用，甚至支持热插拔与依赖扩展（`require` / `extension`）。

总结下来，微核架构的核心职责只有两点：
1. 定义清晰的资源抽象与插件接口规范；
2. 管理插件完整生命周期（加载、初始化、启动、停止）。

---

## SkyWalking 的微核 + 插件实现

作为全链路 APM 系统，SkyWalking 主要由 **Agent**（字节码采集 Tracing 与 Metric）和 **OAP Collector**（接收、分析、聚合与存储）两部分组成：

![SkyWalking 总体架构](架构图.png)

### 1. SkyWalking Agent 端

Agent 核心代码非常精简，主要聚焦三件事：

1. 定义基于字节码增强的**增强器规范**（`AbstractClassEnhancePluginDefine`）；
2. 定义不依赖字节码增强的**本地基础服务规范**（`BootService`，如心跳、数据上报）；
3. 通过 Java Agent 启动器加载插件，并借助 ByteBuddy 完成无侵入增强与生命周期管理。

其插件与增强器抽象层次如下：

![插件规范](插件规范.png)

![增强器规范](增强器规范.png)

具体拦截逻辑通过三类 SPI 切面接口落地：

- `InstanceConstructorInterceptor`：构造方法拦截
- `InstanceMethodsAroundInterceptor`：实例方法拦截
- `StaticMethodsAroundInterceptor`：静态方法拦截

![切面拦截规范](切面.png)

值得一提的是，增强器中还引入了 `witnessClasses` 机制（参考 `AbstractClassEnhancePluginDefine#witnessClasses`），通过检测目标类是否存在来自动适配不同版本的第三方组件。

### 2. SkyWalking OAP 服务端

OAP 同样采用了微核 + 插件思路，不过在服务端插件被称为 **Module**，由 `ModuleManager` 加载、`ModuleProvider` 管理具体实现与生命周期，最终通过 `BootstrapFlow` 串起启动流程。

与 Agent 不同的是，OAP 额外引入了 `ModuleConfig` 以适配不同部署环境，并在 `Core` 层为每个 Module 约定了标准服务接口。这样存储层既能支持用于单机演示的 H2 内存库，也能无缝切换为 ElasticSearch 等生产存储实现。

---

## 微核模式的边界与 SPI 替代方案

「微核 + 插件」虽具备极强的扩展能力，但并非银弹。过度插件化也会带来明显代价：

- 模块间依赖关系复杂化
- 跨插件逻辑可能产生重叠与冗余
- 缺少显式主干流程，新同学梳理核心链路成本高

如果核心业务流程相对固定、只需要在特定扩展点替换实现，采用 **主流程 + SPI**（类似 Dubbo 的设计）往往更加清晰可控：

![Dubbo SPI 扩展模型](dubbo.png)
