# mizuki-md-forge

> 将任意 Markdown 文档锻造成 Mizuki 博客可直接发布的 Post 格式。

English version: [README.en.md](README.en.md)

---

### 这是什么

`mizuki-md-forge` 是一个 Claude Code Skill，用于将各类来源的 Markdown 文档（Obsidian 笔记、微信公众号文章、原始草稿等）自动转换为 [Mizuki](https://github.com/LyraVoid/Mizuki) 博客兼容格式，输出可直接发布的文件。

### 功能特性

| 处理项 | 说明 |
|---|---|
| Frontmatter 重建 | `date` → `published`，自动生成 `description`、`lang`、`draft`，删除 Obsidian 专有字段 |
| Callout 语法转换 | Obsidian `> [!info/danger/quote/...]` → Mizuki fence `:::note/warning/tip/...` |
| KaTeX `$` 转义 | 正文中所有价格/金额的 `$` 转义为 `\$`，防止 KaTeX 误解析 |
| H1 标题删除 | 删除正文第一行 `# 标题`，避免与 frontmatter 标题重复 |
| Obsidian 清理 | 删除 `<style>` 块、`[[wikilinks]]`、`cssclasses`、`aliases`、`updated` |
| 文件结构决策 | 无本地图片 → 单 `.md` 文件；有本地图片 → 文件夹 + `index.md` |
| 原生语法保留 | `::github{repo="..."}` 卡片、`:spoiler[...]`、`==highlight==`、Expressive Code 扩展属性 |

### 使用方式

在 Claude Code 中说出以下任意触发词，并提供 Markdown 文件或内容：

- `转换为博客格式`
- `上传到博客`
- `发布到 Mizuki`
- `mizuki-md-forge`

Skill 会自动完成所有转换并将文件写入 `src/content/posts/`。

### 输出结构

**无本地图片（单文件）**

```
src/content/posts/
└── my-post.md
```

**含本地图片（文件夹）**

```
src/content/posts/
└── my-post/
    ├── index.md
    ├── cover.jpg
    └── diagram.png
```

### Slug 命名规范

- 全小写英文，单词间用连字符 `-` 分隔
- 取语义而非音译
- 示例：`notion-edu-plus-free-guide`、`kiro-free-claude-tutorial`

### 支持的 Admonition 类型

Mizuki 原生支持五种类型：`note` `tip` `important` `warning` `caution`

```markdown
:::tip[自定义标题]
内容写在这里
:::
```

Obsidian callout 转换对照：

| Obsidian 来源 | Mizuki 输出 |
|---|---|
| `> [!quote]` | 普通 blockquote |
| `> [!info]` / `> [!example]` | `:::note` |
| `> [!danger]` | `:::warning` |
| `> [!success]` | `:::tip` |
| `> [!bug]` | `:::caution` |
| `> [!abstract]` / `> [!summary]` | `:::important` |

### 项目文件结构

```
mizuki-md-forge/
├── README.md                       # 本文件（中文）
├── README.en.md                    # English version
├── SKILL.md                        # Skill 定义与完整工作流
└── references/
    └── mizuki-post-format.md       # 完整格式规范与示例
```

---

## License

MIT
