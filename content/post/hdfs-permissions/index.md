---
title: "HDFS 权限控制模型详解"
description: "梳理 HDFS 基于 POSIX 的用户/组映射、rwx 权限掩码、Sticky Bit 防误删与 ACL 扩展校验机制。"
slug: "hdfs-permissions"
date: 2022-05-28T00:00:00+08:00
categories:
    - 分布式系统
    - 中间件与存储
tags:
    - HDFS
    - Hadoop
    - 权限控制
toc: true
---

> 最近梳理和测试了 HDFS 的权限控制体系，本文从 POSIX 抽象、角色映射、权限掩码与 ACL 扩展四个层面归纳其完整流程。

HDFS 的文件与目录权限体系沿用了类 POSIX 模型，由四部分核心概念组成：

- **文件 / 目录（Inode）**：与 Linux 文件系统一致，权限元数据挂载在 Inode 上。
- **角色（Principal）**：包括 Inode 所属者（User，`u`）、所属用户组（Group，`g`）以及其他角色（Other，`o`）。
- **权限掩码（Mode）**：通过读（`r`）、写（`w`）、执行（`x`）及目录粘滞位（Sticky Bit）控制基础访问权限。
- **ACL（Access Control List）**：在基础 `u/g/o` 之外，支持针对任意多组特定用户/用户组配置细粒度权限规则。

---

## 角色与身份映射

Hadoop 通过 `UserGroupInformation`（UGI）维护运行时身份，关键机制如下：

### 超级用户与超级用户组

- **超级用户（Super-user）**：拥有 HDFS 最高权限，绕过所有权限校验。默认是启动 NameNode 的系统用户，也可通过配置（如 Kerberos）指定，且不要求在所有节点存在同名 OS 账号。
- **超级用户组（Super-user group）**：默认名为 `supergroup`，隶属该组的成员同样具备超级用户权限。

### 用户与用户组映射

HDFS 本身不存储账号体系，所有用户与用户组信息均来自外部映射：

- **用户映射**：取自 JVM 认证后的 `Principal`。本地未启用安全模式时，由默认 `LoginModule` 获取进程启动用户；启用 Kerberos 后，则通过 `Krb5LoginModule` 完成认证并获取 Kerberos Principal。
- **用户组映射**：支持多种 `GroupsMapping` 实现以判定用户所属组：
  - `JniBasedUnixGroupsMappingWithFallback`（默认）：优先通过 JNI 查询 OS 用户组，失败则降级 Shell；
  - `LdapGroupsMapping`：通过 LDAP 协议远程拉取；
  - `ShellBasedUnixGroupsMapping`：通过执行系统命令获取，亦支持自定义扩展。

---

## POSIX 权限掩码

权限掩码决定了基础的读/写/执行校验逻辑：

![HDFS 权限掩码结构](permission_mode.png)

- **三位基础权限**：`r`（读）、`w`（写）、`x`（执行，对目录代表可进入/检索），无权限以 `-` 表示，例如完整权限为 `rwx`，无权限为 `---`。
- **三组角色位**：每个 Inode 分别针对持有者（`u`）、所属组（`g`）及其他角色（`o`）维护三组独立权限位，例如 `rwxr-xr-x`。
- **Sticky Bit（粘滞位）**：仅对目录生效，用于防止共享目录下的文件被非属主误删——开启 Sticky Bit 后，目录下的文件仅允许文件 Owner、目录 Owner 或 Super-user 删除。加上粘滞位，Inode 权限可看作 10 位编码（1 位 Sticky Bit + 9 位 `u/g/o` 权限位）。

---

## ACL 权限扩展

当基础的 `u/g/o` 三元模型无法满足多团队精细化授权时，可开启 HDFS ACL 为单个 Inode 附加多条独立规则（ACL Entry）。每条规则包含四项要素：

- **type**：目标类型（`user` / `group`）
- **name**：具体用户名或用户组名
- **permission**：对应 `rwx` 权限掩码
- **scope**：是否为默认 ACL 规则（仅当目录/文件显式配置过扩展 ACL 时，校验流程才会进入 ACL 分支）

---

## 权限校验优先级

一次访问请求触发校验时，整体按以下顺序逐级判定：

1. 若当前访问者属于 **Super-user** 或 **supergroup**，直接放行；
2. 否则依次比对 **Owner（`u`）→ 扩展 ACL（若存在）→ Group（`g`）→ Other（`o`）**，命中对应角色掩码即决定允许或拒绝。
