# Nick 的个人知识库

> 基于 Karpathy LLM Wiki 方法论构建
> 位置：`~/hermes/projects/knowledge-base/`

---

## 📁 目录结构

```
knowledge-base/
├── raw/          ← 原始资料（你收集的，不可变）
├── wiki/         ← LLM 编译后的结构化知识
├── concepts/     ← 核心概念词条
├── images/       ← 本地图片
├── templates/    ← Prompt 模板
└── index.md      ← 本文件（总索引）
```

---

## 🔗 快速导航

### 核心领域

| 领域 | 路径 | 状态 |
|------|------|------|
| 无线通信 | `concepts/wireless-communication.md` | 🚧 待创建 |
| AI/机器学习 | `concepts/ai-ml.md` | 🚧 待创建 |
| 投资研究 | `concepts/investment.md` | 🚧 待创建 |
| 香港生活 | `concepts/hong-kong.md` | 🚧 待创建 |
| 职业发展 | `concepts/career.md` | 🚧 待创建 |

### 最近更新

- *暂无* — 等待第一次编译

---

## 🚀 使用流程

### 1. 收集素材
- 用 Obsidian Web Clipper 剪藏网页到 `raw/`
- 复制粘贴聊天记录、PDF、论文到 `raw/`
- 拍照/截图存到 `images/`

### 2. LLM 编译
```
"请编译 raw/xxx.md：
1. 总结关键内容
2. 提取核心概念到 concepts/
3. 更新本索引
4. 建立双向链接"
```

### 3. 查询与沉淀
- 向 LLM 提出深度问题
- 回答自动存回 wiki/
- 知识库随提问自动生长

---

## 📊 统计

| 指标 | 数值 |
|------|------|
| 原始资料 | 0 篇 |
| 概念词条 | 0 个 |
| wiki 页面 | 0 页 |
| 总字数 | 0 字 |

---

*最后更新：2026-06-01*
