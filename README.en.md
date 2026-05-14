# mizuki-md-forge

> Forge any Markdown document into a ready-to-publish Mizuki blog post.

中文版：[README.md](README.md)

---

### What is this

`mizuki-md-forge` is a Claude Code Skill that converts Markdown documents from various sources — Obsidian notes, WeChat articles, raw drafts — into the [Mizuki](https://github.com/LyraVoid/Mizuki) blog-compatible format, producing files ready to publish without any manual editing.

### Features

| Transform | Description |
|---|---|
| Frontmatter rebuild | Renames `date` → `published`, generates `description` / `lang` / `draft`, removes Obsidian-only fields |
| Callout conversion | Obsidian `> [!info/danger/quote/...]` → Mizuki fence `:::note/warning/tip/...` |
| KaTeX `$` escaping | Escapes every prose `$` (prices, currency) to `\$` to prevent KaTeX from mis-parsing it |
| H1 removal | Strips the first `# Heading` line so the title isn't rendered twice |
| Obsidian cleanup | Removes `<style>` blocks, `[[wikilinks]]`, `cssclasses`, `aliases`, `updated` |
| File structure | No local images → single `.md`; local images present → folder + `index.md` |
| Native syntax | Preserves `::github{repo="..."}` cards, `:spoiler[...]`, `==highlight==`, Expressive Code attributes |

### How to use

In Claude Code, say any of the following trigger phrases and provide a Markdown file or content:

- `convert to blog format`
- `publish to Mizuki`
- `mizuki-md-forge`

The skill handles all transformations and writes the output to `src/content/posts/`.

### Output structure

**No local images (single file)**

```
src/content/posts/
└── my-post.md
```

**With local images (folder)**

```
src/content/posts/
└── my-post/
    ├── index.md
    ├── cover.jpg
    └── diagram.png
```

### Slug naming rules

- Lowercase English letters, words separated by hyphens `-`
- Meaning-derived, not phonetic transliteration
- Examples: `notion-edu-plus-free-guide`, `kiro-free-claude-tutorial`

### Supported admonition types

Mizuki natively supports five types: `note` `tip` `important` `warning` `caution`

```markdown
:::tip[Custom Title]
Content goes here.
:::
```

Obsidian callout mapping:

| Obsidian source | Mizuki output |
|---|---|
| `> [!quote]` | plain blockquote |
| `> [!info]` / `> [!example]` | `:::note` |
| `> [!danger]` | `:::warning` |
| `> [!success]` | `:::tip` |
| `> [!bug]` | `:::caution` |
| `> [!abstract]` / `> [!summary]` | `:::important` |

### Repository structure

```
mizuki-md-forge/
├── README.md                       # Chinese version
├── README.en.md                    # This file
├── SKILL.md                        # Skill definition and full workflow
└── references/
    └── mizuki-post-format.md       # Complete format spec and examples
```

---

## License

MIT
