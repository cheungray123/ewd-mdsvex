# @cheungray/mdsvex

Fork of [pngwn/MDsveX](https://github.com/pngwn/MDsveX) v0.12.7, fully adapted for **Svelte 5** production use with additional features for developer experience and type safety.

## What's New (v0.12.9)

### Svelte 5 Runes Deep Adaptation

- **`$props()` pattern**: Frontmatter keys are now exposed via `const { title, date } = $props();` in the instance script, enabling Svelte 5's reactive prop system.
- **Layout children snippet**: Layout wrapping uses Svelte 5's children snippet pattern — content between `<Layout_MDSVEX_DEFAULT>` tags is automatically available as a `children` snippet prop.
- **Event handler modernization**: Auto-converts deprecated Svelte 4 `on:click` directive syntax to Svelte 5 native `onclick` event handler syntax.
- **Snippet type declarations**: `globals.d.ts` now declares `Snippet` type for children, compatible with Svelte 5's component API.

### Source Map Support

- Full source map generation using VLQ-encoded mappings (version 3 format).
- Enabled by default (`sourceMap: true`).
- Tracks original-to-generated line/column mappings for debugging.

### Vite Plugin + HMR

- New `mdsvexVitePlugin` for native Vite integration.
- Hot Module Replacement (HMR) support for `.svx` and `.md` files.
- Usage: `import { mdsvexVitePlugin } from '@cheungray/mdsvex/vite'`.

### Frontmatter Schema (Zod Integration)

- Optional `schema` option for type-safe frontmatter validation.
- Compatible with Zod schemas (`.parse()` method).
- Added to `defineMDSveXConfig` for seamless integration.

### Shiki Syntax Highlighting

- Built-in Shiki integration with VS Code-compatible themes.
- Auto-fallback to basic highlighting when Shiki is not installed.
- Usage: `highlight: { shiki: { theme: 'github-dark' } }`.

### Type Safety Improvements

- Eliminated `any` types throughout the codebase.
- Added `SvelteParseResult`, `SvelteHtmlChild`, `SvelteScriptNode` types.
- Added `RawNode` type for HAST raw nodes.
- Proper TypeScript declarations for all Svelte 5 AST structures.

## Install

```bash
npm install @cheungray/mdsvex
```

Optional peer dependencies:

```bash
npm install -D shiki   # for Shiki syntax highlighting
npm install -D zod     # for frontmatter schema validation
```

## Usage

### As Svelte Preprocessor

```js
// svelte.config.js
import { mdsvex } from '@cheungray/mdsvex';

export default {
  preprocess: mdsvex({
    extensions: ['.svx', '.md'],
    highlight: { shiki: { theme: 'github-dark' } },
  }),
};
```

### As Vite Plugin (with HMR)

```js
// vite.config.js
import { mdsvexVitePlugin } from '@cheungray/mdsvex/vite';

export default {
  plugins: [mdsvexVitePlugin({
    extensions: ['.svx', '.md'],
  })],
};
```

### Type-Safe Config with Schema

```js
// mdsvex.config.js
import { defineMDSveXConfig } from '@cheungray/mdsvex';
import { z } from 'zod';

export default defineMDSveXConfig({
  extensions: ['.svx', '.md'],
  schema: z.object({
    title: z.string(),
    date: z.coerce.date(),
    tags: z.array(z.string()).optional(),
  }),
  highlight: { shiki: { theme: 'github-dark' } },
  sourceMap: true,
});
```

### Layout (Svelte 5 Snippet Pattern)

```svelte
<!-- Layout.svelte -->
<script>
  let { children, ...metadata } = $props();
</script>

{@render children()}
```

## Svelte 5 Layout Pattern

The generated `.svx` content wraps HTML inside `<Layout_MDSVEX_DEFAULT {...metadata}>` tags. In Svelte 5, content between component tags is automatically available as a `children` snippet prop. The layout component should use:

```svelte
<script>
  let { children, ...metadata } = $props();
</script>

{@render children()}
```

This is the recommended Svelte 5 pattern for content composition.

---

# Comparison with Upstream MDsveX

# 与上游 MDsveX 的详细对比

This document provides a comprehensive comparison between `@cheungray/mdsvex` (this fork) and the upstream [`pngwn/MDsveX`](https://github.com/pngwn/MDsveX) in both English and Chinese.

本文件提供了 `@cheungray/mdsvex`（本 Fork 仓库）与上游 [`pngwn/MDsveX`](https://github.com/pngwn/MDsveX) 之间的全面对比，包含英文和中文两种语言。

---

## Overview / 概述

| Aspect / 方面 | Upstream / 上游 | This Project / 本项目 |
|----------------|-----------------|------------------------|
| **Repository / 仓库** | `pngwn/MDsveX` | `@cheungray/mdsvex` |
| **npm Package / npm 包名** | `mdsvex` | `@cheungray/mdsvex` |
| **Current Version / 当前版本** | **0.12.8** | **0.12.9** |
| **Forked From / Fork 自** | — (original) | pngwn v0.12.7 |
| **Stars / Star 数** | 3,036 | — |
| **License / 许可证** | MIT | MIT |
| **Architecture / 架构** | Monorepo (`packages/`) | Single package |
| **Package Manager / 包管理器** | `pnpm` | `npm` |
| **Build Tool / 构建工具** | `rollup` | `rollup` |
| **Language / 语言** | English (README, docs) | English (README) + Chinese (plugins.ts) |

---

## What's Different / 差异详解

### 1. Syntax Highlighting / 语法高亮

| | Upstream / 上游 | This Project / 本项目 |
|---|-----------------|------------------------|
| **Engine / 引擎** | Prism (via `MdsvexLanguage` + `PrismMeta`) | Shiki (VS Code-compatible themes) |
| **Theme Support / 主题支持** | Limited Prism themes | Any Shiki theme (e.g., `github-dark`, `nord`) |
| **Line Numbers / 行号** | ❌ No | ✅ `highlight: { shiki: { lineNumbers: true } }` |
| **Copy Button / 复制按钮** | ❌ No | ✅ `highlight: { shiki: { copyButton: true } }` |
| **Language Aliases / 语言别名** | Via `MdsvexLanguage` map | Via `highlight.shiki.alias` |
| **Fallback / 回退** | None | Auto-fallback to basic HTML escaping |

**Code Highlight Config / 高亮配置示例:**

Upstream (Prism):
```js
highlight: {
  highlighter: code_highlight,
  languages: ['javascript', 'typescript'],
}
```

This project (Shiki):
```js
highlight: {
  shiki: {
    theme: 'github-dark',
    themes: { light: 'github-light', dark: 'github-dark' },
    lineNumbers: true,
    copyButton: true,
  },
}
```

### 2. Source Maps / 源码映射

| | Upstream / 上游 | This Project / 本项目 |
|---|-----------------|------------------------|
| **Source Map / 源码映射** | ❌ Not supported | ✅ VLQ-encoded, version 3, default enabled |
| **Config Option / 配置选项** | — | `sourceMap: true` |
| **Implementation / 实现方式** | — | `SourceMapTracker` class in `transformers/index.ts` |

### 3. Vite Plugin + HMR / Vite 插件 + 热更新

| | Upstream / 上游 | This Project / 本项目 |
|---|-----------------|------------------------|
| **Vite Plugin / Vite 插件** | ❌ Not included | ✅ `mdsvexVitePlugin` |
| **HMR Support / 热更新支持** | ❌ No | ✅ Full HMR for `.svx`/`.md` files |
| **Installation / 安装** | — | `import { mdsvexVitePlugin } from '@cheungray/mdsvex/vite'` |

**Usage / 用法:**

```js
// vite.config.js
import { mdsvexVitePlugin } from '@cheungray/mdsvex/vite';

export default {
  plugins: [mdsvexVitePlugin({
    extensions: ['.svx', '.md'],
  })],
};
```

### 4. Frontmatter Schema / 前端元数据模式

| | Upstream / 上游 | This Project / 本项目 |
|---|-----------------|------------------------|
| **Zod Integration / Zod 集成** | ❌ No | ✅ `schema` option on `MdsvexOptions` |
| **Type Validation / 类型验证** | Manual only | Automatic via Zod `.parse()` or custom `validate` function |
| **Type Inference / 类型推导** | ❌ No | ✅ Generic `T` inferred from schema |

**Example / 示例:**

```js
import { defineMDSveXConfig } from '@cheungray/mdsvex';
import { z } from 'zod';

export default defineMDSveXConfig({
  schema: z.object({
    title: z.string(),
    date: z.coerce.date(),
    tags: z.array(z.string()).optional(),
    draft: z.boolean().optional(),
  }),
});
```

### 5. Svelte 5 Adaptation / Svelte 5 适配

| Feature / 功能 | Upstream / 上游 | This Project / 本项目 |
|----------------|-----------------|------------------------|
| **Layout Prop Forwarding / 布局 Props 转发** | `layoutPropForwarding: 'legacy' \| 'runes'` | Uses `$props()` + children snippet pattern |
| **Frontmatter Access / 前端元数据访问** | Via layout props spreading | Via `const { title } = $props()` in instance script |
| **Event Handlers / 事件处理器** | Svelte 4 `on:click` syntax preserved | Auto-converted to Svelte 5 `onclick` syntax |
| **Layout Wrapping / 布局包裹** | Props-based | Children snippet-based (`{@render children()}`) |
| **Metadata Export / 元数据导出** | Inline in script | `export const metadata = {...}` in module script |

**Frontmatter Access Pattern / 前端元数据访问模式:**

Upstream (layout props):
```svelte
<!-- Layout.svelte -->
<script>
  let { title, date, ...rest } = $props();
</script>
```

This project (`$props()` from metadata):
```svelte
<!-- Layout.svelte -->
<script>
  let { children, ...metadata } = $props();
</script>

{@render children()}
```

The instance script in the generated `.svx` file automatically creates:
```svelte
<script>
  const { title, date } = metadata;
</script>
```

### 6. A11y Enhancements / 可访问性增强

| Feature / 功能 | Upstream / 上游 | This Project / 本项目 |
|----------------|-----------------|------------------------|
| **Auto `alt` for Images / 图片自动 alt** | ❌ No | ✅ Generates alt text from filename |
| **`aria-label` for Empty Links / 空链接 aria-label** | ❌ No | ✅ Adds `aria-label="外部链接"` |
| **Link Optimization / 链接优化** | Basic | External links get `rel="nofollow"` + `target="_blank"` + `aria-label` |

### 7. Plugin Presets / 插件预设

| | Upstream / 上游 | This Project / 本项目 |
|---|-----------------|------------------------|
| **`preset()` Helper / 辅助函数** | ❌ No | ✅ `preset()` assembles plugins into `MdsvexOptions` format |
| **Install Commands / 安装命令** | ❌ No | ✅ `installCommands` map with recommended `npm install` commands |

**Usage / 用法:**

```js
import { mdsvex, preset } from '@cheungray/mdsvex';
import remarkGfm from 'remark-gfm';
import rehypeSlug from 'rehype-slug';

export const config = mdsvex({
  extensions: ['.svx', '.md'],
  ...preset({
    remark: [remarkGfm],
    rehype: [rehypeSlug],
  }),
});
```

**Recommended Install Commands / 推荐安装命令:**

```js
import { installCommands } from '@cheungray/mdsvex';

// installCommands.headings: 'npm i -D rehype-slug rehype-autolink-headings'
// installCommands.gfm: 'npm i -D remark-gfm'
// installCommands.externalLinks: 'npm i -D rehype-external-links'
// installCommands.toc: 'npm i -D remark-toc'
// installCommands.all: 'npm i -D rehype-slug rehype-autolink-headings remark-gfm rehype-external-links remark-toc'
```

### 8. Type Safety / 类型安全

| | Upstream / 上游 | This Project / 本项目 |
|---|-----------------|------------------------|
| **`any` Types / `any` 类型** | Some `any` usages | ✅ Eliminated entirely |
| **Svelte AST Types / Svelte AST 类型** | Basic | ✅ `SvelteParseResult`, `SvelteHtmlChild`, `SvelteScriptNode`, `SvelteNode` |
| **HAST Raw Node / HAST 原始节点** | Not typed | ✅ `RawNode` interface |
| **TypeScript Declarations / TypeScript 声明** | Basic | ✅ Comprehensive for all Svelte 5 AST structures |

---

## File-by-File Comparison / 文件逐项对比

| File / 文件 | Upstream Lines / 上游行数 | Fork Lines / Fork 行数 | Difference / 差异 |
|-------------|---------------------------|------------------------|-------------------|
| `src/index.ts` | 415 | 386 | Fork is 29 lines shorter (different import structure, streamlined) |
| `src/main.ts` | 17 | 13 | Fork has fewer re-exports |
| `src/types.ts` | 343 | 427 | **Fork has +84 lines** (Zod schema types, Shiki options, SourceMapOptions) |
| `src/utils.ts` | 65 | 10 | Upstream has Prism/language utilities; Fork only has `to_posix` |
| `src/define-config.ts` | 4 (stub) | 28 | Fork adds typed generic config helper |
| `src/vite-plugin.ts` | **N/A** | 65 | **Fork only feature** |
| `src/plugins.ts` | **N/A** | 89 | **Fork only feature** |
| `src/parsers/index.ts` | 26 | 25 | Nearly identical |
| `src/parsers/svelte.ts` | 138 | 137 | Virtually identical |
| `src/parsers/html_block.ts` | 116 | 115 | Virtually identical |
| `src/parsers/re_tag.ts` | 44 | 43 | Virtually identical |
| `src/transformers/index.ts` | 916 | 773 | Upstream has +143 lines (Prism highlighting, different layout logic) |
| `src/parsers/html_block.ts` | 2,711 bytes | 2,711 bytes | Identical |
| `src/parsers/svelte.ts` | 2,909 bytes | 2,909 bytes | Identical |
| `src/parsers/re_tag.ts` | 1,052 bytes | 1,052 bytes | Identical |
| `src/transformers/index.ts` | 24,496 bytes | 22,810 bytes | Upstream larger (Prism integration) |

---

## Upstream Features Not in Fork / 上游有但本仓库没有的功能

| Feature / 功能 | Description / 描述 |
|----------------|---------------------|
| **Prism Highlighting** | Native Prism integration with `MdsvexLanguage` and `PrismLanguage` types for fine-grained language control |
| **`layoutPropForwarding`** | Explicit option to control how props are forwarded to layout components (`'legacy'` vs `'runes'`) |
| **Monorepo Structure** | Separate packages for parsing (`svast`, `svelte-parse`, `pfm-parse`) enabling reuse in other tools |
| **`vite.config.ts`** | Dedicated Vite development configuration |
| **`changesets`** | Structured changelog and version management workflow |
| **`prettier`** | Consistent code formatting enforced via CI |
| **`vitest`** | Standardized testing framework with watch mode, coverage, etc. |

---

## Fork Features Not in Upstream / 本仓库有但上游没有的功能

| Feature / 功能 | Description / 描述 |
|----------------|---------------------|
| **Shiki Highlighting** | VS Code-compatible themes, line numbers, copy button, dual-theme support (light/dark) |
| **Source Maps** | Full VLQ-encoded source map generation (version 3) for debugging preprocessed output |
| **Vite Plugin + HMR** | Native Vite integration with Hot Module Replacement for `.svx` and `.md` files |
| **Zod Schema** | Type-safe frontmatter validation with automatic TypeScript type inference |
| **`preset()` Helper** | Convenient plugin assembly into `MdsvexOptions` format |
| **`installCommands`** | Quick-reference installation commands for common remark/rehype plugins |
| **A11y Auto-features** | Automatic `alt` text for images, `aria-label` for empty external links |
| **Event Handler Modernization** | Auto-convert deprecated `on:click` to native `onclick` syntax |
| **`$props()` Frontmatter Pattern** | Frontmatter accessible via destructuring from `$props()` instead of layout props |
| **Type Safety** | All `any` types eliminated; structured Svelte AST types throughout |
| **`defineMDSveXConfig<T>()`** | Generic type-safe configuration helper with full inference |
| **Test Suite** | 11 automated tests covering Svelte 5 compatibility and new features |

---

## Dependency Comparison / 依赖对比

| Dependency / 依赖 | Upstream / 上游 | This Project / 本项目 | Notes / 说明 |
|--------------------|-----------------|------------------------|--------------|
| `svelte` | `^5.0.0` (peer) | `^5.56.1` (dev) | Same peer dep; fork uses newer dev version |
| `remark-parse` | ✅ | ✅ | Identical |
| `remark-rehype` | ✅ | ✅ | Identical |
| `remark-frontmatter` | ✅ | ✅ | Identical |
| `remark-external-links` | ✅ | ✅ | Identical |
| `@starptech/prettyhtml-hast-to-html` | ✅ | ✅ | Identical |
| `unified` | ✅ | ✅ | Identical |
| `shiki` | ❌ | ✅ (optional peer) | **Fork only** — Shiki-based highlighting |
| `zod` | ❌ | ✅ (optional peer) | **Fork only** — Schema validation |
| `retext` + `retext-smartypants` | ✅ | ✅ | Identical |
| `js-yaml` | ✅ | ✅ | Identical |
| `escape-html` | ✅ | ✅ | Identical |
| `vfile-message` | ✅ | ✅ | Identical |
| `unist-util-visit` | ✅ | ✅ | Identical |
| `@types/mdast` | ✅ | ✅ | Identical |
| `@types/unist` | ✅ | ✅ | Identical |
| `@types/hast` | ✅ | ✅ | Identical |
| `@types/estree` | ✅ | ✅ | Identical |
| `toml` | ✅ | ❌ | Upstream has TOML frontmatter support |
| `rehype-slug` | ✅ (dev, used internally) | ✅ (dev) | Used by both |

---

## Configuration Reference / 配置参考

### MdsvexOptions / MdsvexOptions

| Option / 选项 | Upstream / 上游 | This Project / 本项目 |
|---------------|-----------------|------------------------|
| `extensions` | ✅ | ✅ |
| `extension` | ✅ (deprecated) | ✅ (deprecated) |
| `layout` | ✅ | ✅ |
| `layoutPropForwarding` | ✅ `'legacy'` \| `'runes'` | ❌ (uses children snippet pattern instead) |
| `frontmatter` | ✅ | ✅ |
| `smartypants` | ✅ | ✅ |
| `highlight` | ✅ (Prism-based) | ✅ (Shiki-based, extends Prism options) |
| `remarkPlugins` | ✅ | ✅ |
| `rehypePlugins` | ✅ | ✅ |
| `schema` | ❌ | ✅ (Zod or custom) |
| `sourceMap` | ❌ | ✅ |
| `filename` | (compile only) | (compile only) |

---

## Upgrade Guide / 升级指南

### From Upstream to This Fork / 从上游迁移到本 Fork

1. **Change the package name:**
   ```bash
   npm uninstall mdsvex
   npm install @cheungray/mdsvex
   ```

2. **Update imports:**
   ```js
   // Before / 旧代码
   import { mdsvex } from 'mdsvex';

   // After / 新代码
   import { mdsvex } from '@cheungray/mdsvex';
   ```

3. **If using Vite, add the plugin:**
   ```js
   import { mdsvexVitePlugin } from '@cheungray/mdsvex/vite';
   ```

4. **If using Shiki (recommended):**
   ```bash
   npm install -D shiki
   ```

5. **If using frontmatter schema (recommended):**
   ```bash
   npm install -D zod
   ```

### Key Configuration Changes / 关键配置变更

| Upstream Config / 上游配置 | Fork Equivalent / Fork 等效配置 | Notes / 说明 |
|----------------------------|----------------------------------|--------------|
| `highlight.languages` | Remove (Shiki auto-discovers languages) | Shiki handles language loading automatically |
| `layoutPropForwarding: 'runes'` | Not needed (default behavior) | Fork uses children snippet pattern by default |
| — | `highlight.shiki.theme` | New: set VS Code theme for Shiki |
| — | `highlight.shiki.lineNumbers` | New: enable line numbers |
| — | `highlight.shiki.copyButton` | New: enable copy button |
| — | `sourceMap: true` | New: enable source maps (default: true) |
| — | `schema: z.object({...})` | New: enable frontmatter type validation |

---

## Build & Test Reference / 构建与测试参考

### Upstream (pngwn/MDsveX) / 上游

```bash
pnpm build              # Build the monorepo
pnpm test               # Run vitest
pnpm changeset          # Create a changeset
pnpm changeset version  # Bump version
```

### This Project (@cheungray/mdsvex) / 本项目

```bash
npm run build           # rollup -c
npm test                # node test/test.js
```

---

## License / 许可证

MIT — same as upstream.

MIT — 与上游相同。