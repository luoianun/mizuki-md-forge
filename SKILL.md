---
name: mizuki-md-forge
description: Converts any Markdown document (Obsidian notes, WeChat public account articles, raw drafts) into a Mizuki blog post compatible format. Handles frontmatter transformation, callout/admonition syntax conversion, dollar-sign escaping for KaTeX, H1 removal, Obsidian-specific cleanup (style blocks, wikilinks, cssclasses), file structure decisions (single .md vs folder with index.md), and outputs a ready-to-publish file under src/content/posts/. Use when the user says "转换为博客格式", "上传到博客", "发布到 Mizuki", "mizuki-md-forge", or provides a .md file and asks to publish/convert it for the Mizuki blog.
---

# mizuki-md-forge

Convert source Markdown into a Mizuki-compatible post.

- Full format spec, syntax reference, and complete examples: [references/mizuki-post-format.md](references/mizuki-post-format.md)

## Workflow

1. **Read** the source file
2. **Decide the output structure** (single file vs folder — see §A below)
3. **Apply every rule** in the checklist — work top to bottom, miss nothing
4. **Write** output to `d:\git\mizuki-blog\src\content\posts\`
5. **Run the self-check** before finishing

---

## §A — Output Structure Decision

| Case | Output |
|---|---|
| Article has no local images | Single file: `src/content/posts/<slug>.md` |
| Article has a local cover image or inline local images | Folder: `src/content/posts/<slug>/index.md` + image files in same folder |

**Slug rule**: lowercase English, hyphens only, meaning-derived.
Examples: `notion-edu-plus-free-guide`, `kiro-free-claude-tutorial`

Image reference inside `index.md`:
```markdown
image: ./cover.jpg          # frontmatter cover
![alt](./diagram.png)       # inline image
```

External image URLs (CDN/http) — keep unchanged, no folder needed.

---

## §B — Checklist: Frontmatter

Strip the entire `<style>` block first (Obsidian purple-theme CSS). Then rebuild frontmatter:

| Source field | Target field | Rule |
|---|---|---|
| `title` | `title` | Keep as-is |
| `date` | `published` | Rename; format `YYYY-MM-DD` |
| `tags` (YAML list) | `tags` | Inline array `[tag1, tag2]` |
| `category` | `category` | Keep; infer from tags/title if absent |
| *(absent)* | `description` | Write 1–2 sentence SEO summary |
| *(absent)* | `lang: zh_CN` | Add for Chinese posts; omit for English |
| *(absent)* | `draft: false` | Always add |
| `image` | `image` | Keep if present; use `./cover.jpg` for local |
| `pinned` | `pinned` | Keep if present |
| `comment` | `comment` | Keep if present |
| `aliases`, `cssclasses`, `updated` | *(delete)* | Obsidian-only |

---

## §C — Checklist: Body

### 1. H1 title
Delete the first `# …` heading. Mizuki renders the title from frontmatter.

### 2. Dollar-sign escaping (KaTeX conflict)
KaTeX is globally enabled. `$` in prose triggers math mode and breaks `**bold**` → bare `*`.

**Escape every `$` in prose as `\$`:**
```
$20/月        →  \$20/月
**$10/月**    →  **\$10/月**
（$20/用户/月） →  （\$20/用户/月）
```
**Do NOT escape** inside: fenced code blocks, inline code `` `…` ``, frontmatter `description`, real LaTeX math.

### 3. Callout / Admonition conversion
Five natively supported types: `note` `tip` `important` `warning` `caution`

| Source | Target |
|---|---|
| `> [!quote]` | `>` plain blockquote |
| `> [!info]` | `:::note[Title]` fence |
| `> [!example]` | `:::note[Title]` fence |
| `> [!danger]` | `:::warning[Title]` fence |
| `> [!success]` | `:::tip[Title]` fence |
| `> [!bug]` | `:::caution[Title]` fence |
| `> [!abstract]` / `> [!summary]` | `:::important[Title]` fence |
| `> [!tip] InlineTitle` | `:::tip[InlineTitle]` fence |
| `> [!note] InlineTitle` | `:::note[InlineTitle]` fence |
| `> [!warning] InlineTitle` | `:::warning[InlineTitle]` fence |
| `> [!caution] InlineTitle` | `:::caution[InlineTitle]` fence |
| `> [!important] InlineTitle` | `:::important[InlineTitle]` fence |
| `> [!note/tip/warning/caution/important]` *(no inline title)* | Keep — natively supported |

Fence syntax:
```
:::tip[自定义标题]
内容
:::
```

### 4. Obsidian wikilinks
Remove `[[WikiLink]]` and `[[WikiLink|Alias]]` entirely.

### 5. Obsidian highlight `==text==`
Keep as-is — Mizuki renders it correctly.

### 6. Italic `*text*` adjacent to Chinese characters
`*` at line start/end touching Chinese may render as literal `*`.
- `*最后更新：2026年x月x日*` → `最后更新：2026年x月x日` (plain text)
- `*注：…*` → plain text or `**注：…**`

### 7. Image references
- **External URLs** (http/https): keep unchanged
- **Local images**: use relative path `./filename.jpg`; requires folder structure (§A)
- Do not copy or move image files unless user provides them

### 8. Mizuki-specific syntax to preserve
- `::github{repo="user/repo"}` — GitHub repository card
- `:spoiler[hidden text]` — inline spoiler
- `==highlight==` — highlight

### 9. Math formulas (KaTeX)
Inline `$…$` and block `$$…$$` — preserve if source uses real LaTeX. The `\$` escaping rule (§C.2) applies only to currency/prices, not genuine math.

### 10. Code blocks (Expressive Code)
Preserve extended attributes if present: `` ```js title="file.js" ``, `frame="none"`, diff syntax, etc.

---

## §D — Self-check Before Writing Output

- [ ] `<style>` block removed
- [ ] All Obsidian-only frontmatter fields deleted (`date` renamed, `aliases`/`cssclasses`/`updated` deleted)
- [ ] `published`, `description`, `lang`, `draft` all present
- [ ] H1 deleted
- [ ] Every prose `$` escaped as `\$`
- [ ] No unsupported callout types (`quote`, `info`, `example`, `danger`, `success`, `bug`, `abstract`)
- [ ] No bare `> [!TYPE] InlineTitle` — all with inline titles converted to fence
- [ ] No `[[wikilinks]]` remaining
- [ ] Output path and slug are correct (lowercase English, hyphens only)
- [ ] If local images exist → folder structure chosen, image paths use `./`
