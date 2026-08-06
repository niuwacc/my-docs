# 快速开始

欢迎来到笔记板块！这里是你的知识整理起点。

## 如何添加新笔记

1. 在 `docs/notes/` 目录下创建新的 `.md` 文件
2. 在 `mkdocs.yml` 的 `nav` 部分添加导航条目
3. 运行 `mkdocs serve` 预览效果

## Markdown 示例

### 代码块

```python
def hello():
    print("Hello, World!")
```

### 提示框

!!! note "笔记"
    这是一个笔记提示框，用于记录重要信息。

!!! warning "注意"
    这是一个警告提示框，用于标记需要注意的内容。

!!! tip "技巧"
    这是一个技巧提示框，用于分享实用技巧。

### 标签页

=== "Python"

    ```python
    print("Hello from Python!")
    ```

=== "JavaScript"

    ```javascript
    console.log("Hello from JavaScript!");
    ```

### 折叠块

??? question "什么是 MkDocs？"
    MkDocs 是一个快速、简单的静态文档站点生成器，使用 Markdown 编写文档，YAML 配置站点结构。

### 表格

| 功能 | 说明 |
|------|------|
| 搜索 | 内置全文搜索，支持中文 |
| 暗色模式 | 自动切换亮色/暗色主题 |
| 代码高亮 | 支持多种编程语言 |
| 响应式 | 完美适配手机和桌面 |
