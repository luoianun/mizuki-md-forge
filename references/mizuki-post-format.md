# Mizuki Post Format Reference

完整格式规范，供 mizuki-md-forge skill 参考。

---

## 1. Frontmatter 完整规范

```yaml
---
title: 文章标题                        # 必填
published: 2026-03-19                  # 必填，YYYY-MM-DD
description: 一两句 SEO 摘要。          # 必填，不超过两句
image: ./cover.jpg                     # 可选，本地图片用相对路径；外链直接写 URL
tags: [tag1, tag2, tag3]               # 必填，内联数组格式
category: 白嫖系列                      # 必填，单个字符串
lang: zh_CN                            # 中文文章必填；英文文章省略
draft: false                           # 必填
pinned: false                          # 可选，true = 置顶（置顶文章在普通文章前，按日期排序）
comment: true                          # 可选，需全局评论功能已开启
---
```

**必须删除的字段**（Obsidian 专有，Mizuki 不识别）：
`date`（→ 重命名为 `published`）、`aliases`、`cssclasses`、`updated`

---

## 2. 文章文件结构

### 2.1 单文件（无本地图片）

```
src/content/posts/
└── my-post.md
```

### 2.2 文件夹结构（含本地图片）

```
src/content/posts/
└── my-post/
    ├── index.md        ← 文章正文
    ├── cover.jpg       ← 封面图（frontmatter: image: ./cover.jpg）
    └── diagram.png     ← 正文内图片
```

文章内引用本地图片：
```markdown
image: ./cover.jpg          # frontmatter 封面

![描述](./diagram.png)      # 正文行内图片
```

外部 CDN 图片直接写完整 URL，不需要文件夹结构：
```markdown
![图片](https://example.com/image.jpg)
```

---

## 3. 支持的 Admonition（提示框）类型

### 3.1 Fence 语法（推荐，支持自定义标题）

五种类型：`note` `tip` `important` `warning` `caution`

```markdown
:::note
无标题 note
:::

:::note[自定义标题]
有标题 note
:::

:::tip[小贴士]
有标题 tip
:::

:::important[重要]
有标题 important
:::

:::warning[警告]
有标题 warning
:::

:::caution[注意]
有标题 caution
:::
```

### 3.2 GitHub 语法（无自定义标题时可用）

```markdown
> [!NOTE]
> 内容

> [!TIP]
> 内容

> [!IMPORTANT]
> 内容

> [!WARNING]
> 内容

> [!CAUTION]
> 内容
```

大小写不敏感。**不支持** `> [!TIP] 内联标题`——有标题必须用 fence 语法。

### 3.3 Callout 转换对照表

| Obsidian / 来源 | Mizuki 输出 | 说明 |
|---|---|---|
| `> [!quote]` | `>` 普通 blockquote | 去掉 `[!quote]` 标记 |
| `> [!info]` | `:::note[Title]` | |
| `> [!example]` | `:::note[Title]` | |
| `> [!danger]` | `:::warning[Title]` | |
| `> [!success]` | `:::tip[Title]` | |
| `> [!bug]` | `:::caution[Title]` | |
| `> [!abstract]` / `> [!summary]` | `:::important[Title]` | |
| `> [!tip] 内联标题` | `:::tip[内联标题]` fence | 有内联标题必须转 fence |
| `> [!note] 内联标题` | `:::note[内联标题]` fence | 有内联标题必须转 fence |
| `> [!warning] 内联标题` | `:::warning[内联标题]` fence | 有内联标题必须转 fence |
| `> [!note]` *(无标题)* | 保持原样 | 原生支持 |
| `> [!tip]` *(无标题)* | 保持原样 | 原生支持 |
| `> [!warning]` *(无标题)* | 保持原样 | 原生支持 |
| `> [!caution]` *(无标题)* | 保持原样 | 原生支持 |
| `> [!important]` *(无标题)* | 保持原样 | 原生支持 |

---

## 4. 美元符号转义（KaTeX 冲突）

Mizuki 全局启用 KaTeX 数学公式渲染。正文中任何 `$` 会被识别为数学定界符，与 `**bold**` 交叉时导致 `*` 裸露显示。

**规则：正文所有价格/金额中的 `$` 转义为 `\$`**

```markdown
❌ 错误
Cursor Pro **$20/月**，GitHub Copilot **$10/月**起步

✅ 正确
Cursor Pro **\$20/月**，GitHub Copilot **\$10/月**起步
```

**例外（不转义）：**
- 代码块内（` ```…``` `）
- 行内代码（`` `…` ``）
- frontmatter `description` 字段
- 真正的 LaTeX 数学公式（`$E=mc^2$`）

---

## 5. 其他 Markdown 扩展语法

### 5.1 GitHub 仓库卡片

页面加载时从 GitHub API 拉取仓库信息渲染为卡片：

```markdown
::github{repo="LyraVoid/Mizuki"}
```

### 5.2 Spoiler（遮罩）

```markdown
内容 :spoiler[这段文字被隐藏] 继续
```

### 5.3 数学公式（KaTeX）

```markdown
行内公式：$E = mc^2$

块级公式：
$$
\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$
```

### 5.4 高亮（Obsidian 兼容）

```markdown
==高亮文字==
```

Mizuki 正常渲染，迁移时保留。

### 5.5 代码块（Expressive Code）

支持行号、标题、差异高亮、复制按钮等扩展语法：

````markdown
```js title="example.js"
const x = 1;
```

```diff
- 删除的行
+ 新增的行
```

```js frame="none"
// 无边框代码块
```
````

---

## 6. Slug 命名规范

| 规则 | 示例 |
|---|---|
| 全小写英文 | ✅ `notion-edu-plus-free-guide` |
| 用连字符分隔单词 | ✅ `kiro-free-claude-tutorial` |
| 不含中文、空格、下划线 | ❌ `notion_教育版` |
| 取意义而非音译 | ✅ `notion-edu-plus-free-guide`，❌ `bai-piao-xi-lie-notion` |

---

## 7. 文章置顶与评论控制

```yaml
pinned: true    # 置顶。置顶文章按日期排序显示在普通文章之前
comment: false  # 关闭该文章评论（全局开启评论时有效）
```

---

## 8. 完整示例

```markdown
---
title: 【白嫖系列】Notion免费领Plus会员：学生优惠+edu邮箱购买全攻略
published: 2026-03-19
description: 一个教育邮箱，省下每年 $120。学生免费领取 Notion Plus，附 edu.kg 购买方式和完整图文步骤。
tags: [Notion, 教育优惠, 白嫖, 效率工具]
category: 白嫖系列
lang: zh_CN
draft: false
---

> 一个教育邮箱，省下每年 **\$120**。这笔账，不算不知道。

---

## 一、Notion 是什么？

正文内容，价格写作 **\$10/月**，不是 **$10/月**。

:::tip[可选模型]
- Free 用户：Sonnet 4.5
- Pro 及以上：Opus 4.6
:::

:::warning[几个坑提前说]
- 积分 **30天有效期**，过期作废
- 免费版每月只有 **50积分**
:::

> [!note]
> 这是原生支持的 note，无需转换。

| 功能 | 免费版 | Plus |
|---|---|---|
| 文件上传 | 有限制 | 无限制 |
| 价格 | 免费 | \$10/月 |

::github{repo="LyraVoid/Mizuki"}

> 白嫖不是目的，用好才是。——牛马翻身计划

最后更新：2026年3月19日
```

---

## 9. 常见错误速查

| 问题现象 | 根本原因 | 修复 |
|---|---|---|
| 正文中 `*` 字面显示 | `$` 触发 KaTeX，破坏 `**bold**` 解析 | 转义所有价格 `$` → `\$` |
| 行首/行尾 `*` 字面显示（中文旁） | 中文字符导致斜体边界识别失败 | 改为纯文本或 `**bold**` |
| Callout 不渲染，显示原始文本 | 使用了不支持的类型（`info`/`danger`/`quote` 等） | 按转换表替换为 fence 语法 |
| 文章标题重复出现两次 | 保留了正文 H1 | 删除正文第一行 `# 标题` |
| wikilink `[[...]]` 显示为原文 | Obsidian 专有语法 | 删除或替换为纯文本 |
| frontmatter `date` 字段不识别 | Mizuki 用 `published` | 重命名字段 |
| 本地图片 404 | 单文件结构放了本地图片 | 改用文件夹结构，图片与 `index.md` 同目录 |
