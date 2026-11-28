---
title: "HDFS 自定义文件系统（HCFS）与 Scheme 扩展实践"
description: "解析 HDFS FileSystem / ViewFS / FileContext 核心机制，梳理自定义本地 Scheme 扩展架构与 DFSAdmin、多命名空间等局限。"
slug: "hdfs-custom-filesystem-schema"
date: 2022-06-21T00:00:00+08:00
categories:
    - 分布式系统
    - 中间件与存储
tags:
    - HDFS
    - Hadoop
    - 文件系统
toc: true
---

> Hadoop 通过 HCFS（Hadoop Compatible File Systems）机制实现了客户端协议层的抽象兼容，使得 Amazon S3 等非 HDFS 存储也能无缝接入 Hadoop 生态。本文梳理其核心抽象及自定义 Scheme 的实现思路与局限。

---

## FileSystem 与 VFS 抽象体系

### FileSystem 核心加载机制

在 HDFS 客户端中，`org.apache.hadoop.fs.FileSystem` 封装了绝大多数面向用户的文件操作接口：

- 根据 URI 中的 `scheme`（如 `core-site.xml` 中 `fs.defaultFS=hdfs://...` 的 `hdfs`），优先读取 `fs.${scheme}.impl` 配置或通过 SPI/ClassLoader 匹配具体实现类（如 `DistributedFileSystem`）；
- 通过反射实例化后调用 `initialize(URI, Configuration)` 完成初始化；
- 默认维护全局缓存池，确保同一 URI 对应单例 `FileSystem`，避免重复创建浪费连接与内存。

### ViewFS（虚拟挂载视图）

`org.apache.hadoop.fs.viewfs.ViewFileSystem`（详见 [ViewFs Guide](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/ViewFs.html)）会在内存中依据 `mountTable` 构建一棵虚拟 `InodeTree`，通过 `INodeLink` 将不同虚拟目录挂载到不同 `scheme` 的底层 `FileSystem`（`InodeTree#createLink`），从而在逻辑上把多套存储整合为一棵统一目录树。需注意跨底层 `FileSystem` 的操作（如跨挂载点 `rename`）会被直接拒绝。

### FileContext 与其他内置实现

除了面向用户侧的 `FileSystem`，Hadoop 还提供了更贴近 POSIX/VFS 语义的 `FileContext`（底层基类为 `AbstractFileSystem`）。如果希望自定义 `scheme` 同时兼容两条路线，需同时提供 `FileSystem` 与 `AbstractFileSystem` 实现。

常见内置基类可大幅减少重复开发：

- **`RawLocalFileSystem`**：`file://` 默认实现，封装了本地磁盘文件操作；
- **`FilterFileSystem` / `FilterFs`**：装饰器委托基类，便于在原有文件系统之上做拦截增强；
- **`DelegateToFileSystem`**：将 `AbstractFileSystem` 委托给已有 `FileSystem`，快速打通 `FileContext` 支持。

---

## 自定义 Scheme 的实现方案

若要基于本地存储构建一个自定义 `scheme`（例如兼容 `FileSystem` 与 `FileContext` 的代理挂载），可采用如下委托架构（类似 [glusterfs-hadoop](https://github.com/gluster/glusterfs-hadoop) 的思路）：

![自定义 Scheme 架构实现](plugin-impl.png)

- **`SchemeFileSystem`**（继承 `FileSystem`）与 **`SchemeFs`**（继承 `AbstractFileSystem`）作为双入口适配层；
- **`SchemeVolume`**（继承 `RawLocalFileSystem`）承载核心本地文件映射与定制逻辑；
- 两个入口层统一将请求委托给 `SchemeVolume` 执行，复用现成本地 I/O 能力。

---

## 实践中的核心局限

在自定义 `scheme` 落地过程中，有两个很容易踩到的边界限制：

### 1. DFSAdmin 工具强依赖类型校验

执行管理命令（如 `hdfs dfsadmin`）时，底层对实例类型有硬校验：

```java
// org.apache.hadoop.hdfs.tools.DFSAdmin#getDFS
protected DistributedFileSystem getDFS() throws IOException {
    FileSystem fs = this.getFS();
    if (!(fs instanceof DistributedFileSystem)) {
        throw new IllegalArgumentException("FileSystem " + fs.getUri() + " is not an HDFS file system");
    }
    return (DistributedFileSystem) fs;
}
```

只有 `DistributedFileSystem` 或其子类才能正常调用 `DFSAdmin` 管理命令，纯 `FileSystem` 扩展实现会直接抛出 `IllegalArgumentException`。

### 2. 多命名空间区分与构造规范

若需要同一套 `scheme` 挂载多个独立目录或实例，可利用 URI 中的 `host` / `port`（与 HDFS HA 通过 `host` 区分 Nameservice 同理）在 `initialize(uri, conf)` 中路由。同时注意，`AbstractFileSystem` 会强制反射调用带 `(URI, Configuration)` 参数的构造方法：

```java
// org.apache.hadoop.fs.AbstractFileSystem#newInstance
Constructor<T> meth = (Constructor<T>) CONSTRUCTOR_CACHE.get(theClass);
if (meth == null) {
    meth = theClass.getDeclaredConstructor(URI_CONFIG_ARGS);
    meth.setAccessible(true);
    CONSTRUCTOR_CACHE.put(theClass, meth);
}
result = meth.newInstance(uri, conf);
```

因此自定义 `AbstractFileSystem` 子类**必须显式提供 `(URI, Configuration)` 构造方法**，否则运行时实例化会直接失败。
