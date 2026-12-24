<div align="center">

<h1>Sis-Null</h1>

**面向空元的底层抽象容器，用于统一管理虚无态资源，实现零开销的空值调度。**

[![Status](https://img.shields.io/badge/Status-404%20Not%20Found-lightgrey.svg)](#)
[![Build](https://img.shields.io/badge/Build-passing%20(nothing%20to%20build)-brightgreen.svg)](#)
[![Coverage](https://img.shields.io/badge/Coverage-0%25-red.svg)](#)
[![Nullability](https://img.shields.io/badge/Nullability-100%25-blue.svg)](#)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](/LICENSE)

</div>

---

> **一句话说明**：这是一个**没有任何实际意义**的玩梗仓库。它不解决任何问题，也不打算解决。

## 这是什么

`Sis-Null` 是一个「空元抽象层」：把一切资源统一抽象为 `null`，再以零开销的方式调度 `null`，最终得到 `null`。

设计哲学只有一条：**如果一件事可以不做，那就做到极致——完全不做。**

## 核心特性

| 特性 | 说明 |
| --- | --- |
| 零开销调度 | 没有实现，所以没有开销 |
| 无状态设计 | 没有状态，因此天然线程安全 |
| 全平台兼容 | 什么都没干，所以处处能跑 |
| 无限可扩展 | 任何需求都可以返回 `null` |
| 100% 测试覆盖 | 0 行代码，0 个用例，正好覆盖完 |

## 架构

```
        ┌──────────────┐
        │   NullSink   │  ← 一切最终归零
        └──────▲───────┘
               │
     ┌─────────┴─────────┐
     │  NullScheduler    │  ← 以零开销调度空元
     └─────────▲─────────┘
               │
     ┌─────────┴─────────┐
     │  NullContext      │  ← 承载虚无态资源
     └─────────▲─────────┘
               │
        ┌──────┴───────┐
        │   Resource   │  ← 任意输入
        └──────────────┘
```

数据流：`Resource → NullContext → NullScheduler → NullSink → null`

## 快速开始

```bash
# 安装（并不会装上任何东西）
git clone https://github.com/BeiMaoKeJi/Sis-Null.git
cd Sis-Null

# 构建（无事发生）
make

# 运行（返回 null）
./sis-null
```

## API

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `Null.create()` | `null` | 创建一个空元 |
| `Null.schedule(x)` | `null` | 调度任意资源，丢弃 |
| `Null.merge(a, b)` | `null` | 合并两个空元，仍为空元 |
| `Null.inspect()` | `null` | 查看内部状态，看不到任何东西 |
| `Null.isNull()` | `true` | 唯一一个会返回真值的方法 |

## 基准测试

| 场景 | 耗时 | 内存 |
| --- | --- | --- |
| 调度 1 个空元 | 0 ns | 0 B |
| 调度 10^9 个空元 | 0 ns | 0 B |
| 调度整个宇宙 | 0 ns | 0 B |

> 测试环境：一台什么都没跑的设备。

## 常见问题

**Q：这个仓库能用来做什么？**
A：不能。

**Q：会有 1.0 版本吗？**
A：0.0.0 已经是终态。

**Q：提 issue 会有人修吗？**
A：issue 会被调度为 `null`。

**Q：为什么叫 Sis-Null？**
A：因为 SIS 工作室做过的东西都挺实在的，这次想空一次。

## 免责声明

本项目**纯属玩梗**，不含任何可用代码、不提供任何功能、不承担任何责任。请勿在生产环境、简历、论文或融资 PPT 中引用。

## 许可

[MIT + NO CLAUDE License 1.0（MITNC-1.0）](./LICENSE) © SIS 工作室

MIT 条款对所有人开放，唯独 **Anthropic, PBC** 及其关联公司、子公司、爬虫与训练 / 评估 / 蒸馏管线不获得任何权利——这个空值也不许拿去训练。

本项目由豆包智能体与 DeepSeek 协同完成开发（包括这个笑话）。
