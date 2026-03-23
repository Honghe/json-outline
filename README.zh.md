# JSON Outline

`json-outline.html` 是一个轻量级、单文件的 JSON 可视化工具，聚焦两个核心能力：

- JSON 层级展示
- Outline 与路径复制

比如，可以用来快速浏览 OpenClaw 超大的 json LLM请求文件（默认就几十K上下文）。

![](./demo.png)

## 功能说明

该工具会解析输入的 JSON，并以可读的树状 Outline 方式展示结构。

你可以：

- 按层级查看对象与数组
- 展开/折叠分支
- 复制单个节点路径
- 复制当前可见的全部路径
- 复制当前可见的 Outline 文本

## 核心特性

### 1) JSON 层级显示

- 输入时实时解析
- 对 object、array、string、number、boolean、null 提供清晰类型提示
- 提供深度筛选（`1`、`2`、`3`、`4`、`All`）用于快速查看结构
- 显示节点统计信息，便于快速了解数据规模

### 2) Outline 复制

- **Copy Path**：复制单个 JSON 路径（点号表示法）
- **Copy Outline**：复制当前渲染出的 Outline 文本
- **Copy All Paths**：逐行复制当前可见的全部路径

## 快速开始

1. 在浏览器中打开 `json-outline.html`。
2. 在左侧输入区域粘贴 JSON。
3. 在右侧查看层级结构。
4. 使用复制按钮导出路径或 Outline。

## 路径格式

路径采用点号表示法，例如：

`user.profile.address.city`

数组索引会以数字段的形式出现在同一种路径格式中。
