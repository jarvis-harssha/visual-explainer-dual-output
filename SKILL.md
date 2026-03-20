# Visual Explainer: Dual-Output (HTML + Markdown)

> **Pattern ID:** `visual-explainer-dual-output`  
> **Version:** 1.0.0  
> **Category:** Documentation / Diagramming

---

## Purpose

When generating visual explainer spec documents (HTML), also generate a Markdown export alongside for:
- **Version control** — MD files diff cleanly in git
- **Accessibility** — Screen readers and text-only consumption
- **Portability** — Easy sharing in Slack, Notion, GitHub
- **Archival** — Long-term readable without browser rendering

The Markdown is **generated at build time**, not extracted client-side. Both files share a base name and stay in sync.

---

## Implementation Pattern

### Build-Time Generation (Not Client-Side)

```javascript
// ❌ DON'T: Extract MD in the browser
const md = turndown.turndown(document.body.innerHTML);

// ✅ DO: Generate both files at build time
const result = generateDualOutput({
  html: htmlContent,
  metadata: { title, description }
}, 'spec-name-abc123', '~/.agent/diagrams');
// Creates: spec-name-abc123.html + spec-name-abc123.md
```

### Module Structure

Create `export-md.js` module for HTML→MD conversion:

```
~/.hermes/skills/visual-explainer/references/
└── export-md.js          ← Reusable conversion module
```

Key functions exported:

| Function | Purpose |
|----------|---------|
| `generateDualOutput(content, baseName, outputDir, metadata)` | Generate both .html and .md files |
| `exportToMarkdown(htmlContent, outputPath, metadata)` | Convert HTML string to MD file |
| `htmlToMarkdown(html, options)` | Core HTML→MD transformer |
| `markdownDownloadButton(mdFilename)` | Generate HTML button markup |
| `markdownDownloadStyles()` | Generate CSS for download button |

---

## Output Structure

Both files share the same base name and output directory:

```
~/.agent/diagrams/
├── spec-name-abc123.html   ← Visual spec with download button
└── spec-name-abc123.md     ← Markdown export (YAML frontmatter)
```

### Generation Example

```javascript
const { generateDualOutput } = require('./export-md.js');

const html = generateDiagramHTML({ title, sections, mermaidDiagrams });

const result = generateDualOutput(
  { html, mermaidDiagrams },
  'system-architecture-v2',
  '~/.agent/diagrams',
  {
    title: 'System Architecture v2',
    description: 'Overview of the microservices architecture',
    tags: ['architecture', 'microservices', 'docs'],
    author: 'Agent',
    version: '2.0'
  }
);

// result.paths.html = '/home/user/.agent/diagrams/system-architecture-v2.html'
// result.paths.markdown = '/home/user/.agent/diagrams/system-architecture-v2.md'
```

---

## Markdown Format

### YAML Frontmatter

Every `.md` file begins with standard frontmatter:

```markdown
---
title: "System Architecture v2"
date: 2026-03-20
source: visual-explainer-generated
description: "Overview of the microservices architecture"
author: Agent
version: "2.0"
tags:
  - architecture
  - microservices
  - docs
---
```

### Mermaid Diagrams

Preserved as fenced code blocks with `mermaid` language tag:

```markdown
## Architecture Flow

```mermaid
graph TD
    A[Client] --> B[API Gateway]
    B --> C[Service A]
    B --> D[Service B]
```
```

### Tables

Converted to GitHub-flavored Markdown tables:

```markdown
| Component | Status | Notes |
|-----------|--------|-------|
| API Gateway | ✅ | Rate limited |
| Service A | ✅ | Healthy |
| Service B | ⚠️ | Degraded |
```

### Code Blocks

Preserved with language annotations:

```markdown
```javascript
const config = {
  retries: 3,
  timeout: 5000
};
```
```

---

## Template Updates Required

### 1. DUAL-OUTPUT CONTRACT Banner

Add to HTML template `<head>` comment:

```html
<!--
  DUAL-OUTPUT CONTRACT: This HTML file has a corresponding Markdown export at:
  [filename].md — Generated alongside HTML, not client-side extracted.
  Both files stay in sync. See SKILL.md "Dual-Output (HTML + Markdown)" section.

  [rest of template documentation...]
-->
```

### 2. Download Button CSS

Add `.md-download` styles (floating top-right, theme-aware):

```css
/* ============ DUAL-OUTPUT: Markdown download button ============ */
.md-download {
  position: fixed;
  top: 16px;
  right: 16px;
  z-index: 1000;
}

.md-download__btn {
  display: flex;
  align-items: center;
  gap: 8px;
  background: var(--surface, #fff);
  border: 1px solid var(--border, rgba(0,0,0,0.1));
  border-radius: 8px;
  padding: 8px 14px;
  font-family: var(--font-mono, monospace);
  font-size: 12px;
  font-weight: 500;
  color: var(--text, #333);
  text-decoration: none;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  transition: all 0.2s ease;
}

.md-download__btn:hover {
  background: var(--surface2, #f5f5f5);
  border-color: var(--accent, #666);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.12);
}

@media (max-width: 768px) {
  .md-download {
    position: relative;
    top: auto;
    right: auto;
    margin: 0 0 16px auto;
    width: fit-content;
  }
}
```

### 3. Download Button HTML

Add after `<body>` tag:

```html
<!-- DUAL-OUTPUT: Markdown download button -->
<div class="md-download">
  <a href="FILENAME.md" download class="md-download__btn" title="Download Markdown version">
    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
      <polyline points="14 2 14 8 20 8"/>
      <line x1="16" y1="13" x2="8" y2="13"/>
      <line x1="16" y1="17" x2="8" y2="17"/>
      <polyline points="10 9 9 9 8 9"/>
    </svg>
    Download Markdown
  </a>
</div>
```

Replace `FILENAME.md` with the actual matching filename (e.g., `architecture.md`).

---

## Sync Contract

> ⚠️ **CRITICAL:** Both files must stay in sync.

### When HTML Template Changes:

1. **Update the MD generator** — If you add new semantic elements to HTML, ensure `htmlToMarkdown()` can convert them
2. **Update both exports** — Regenerate `.html` and `.md` together; never one without the other
3. **Update the button link** — If the base name changes, update the `href` in the download button

### Validation Checklist

Before committing dual-output changes:

- [ ] Both `.html` and `.md` files exist with matching base names
- [ ] HTML has working download button linking to the `.md` file
- [ ] Markdown has complete YAML frontmatter
- [ ] Mermaid diagrams render correctly in both formats
- [ ] Tables are readable in Markdown source
- [ ] Code blocks preserve language annotations
- [ ] Both files were generated in the same operation (same timestamp)

---

## Reference Implementation

### Module Location

```
~/.hermes/skills/productivity/visual-explainer/references/export-md.js
```

### Template Examples

```
~/.hermes/skills/productivity/visual-explainer/templates/
├── architecture.html     ← CSS Grid architecture layout
├── data-table.html       ← Requirements audit table
├── mermaid-flowchart.html ← Mermaid.js diagrams
└── slide-deck.html       ← Presentation-style layout
```

Each template includes:
- DUAL-OUTPUT CONTRACT comment header
- `.md-download` CSS styles
- Download button in body
- Link to corresponding `.md` file

---

## Usage Examples

### CLI Conversion

```bash
node export-md.js input.html output.md "Optional Title"
```

### Programmatic Usage

```javascript
const { 
  generateDualOutput, 
  exportToMarkdown,
  markdownDownloadButton,
  markdownDownloadStyles 
} = require('./export-md.js');

// Full dual output
const result = generateDualOutput(htmlString, 'my-spec', '~/.agent/diagrams', {
  title: 'My Specification',
  tags: ['docs', 'spec']
});

// Just convert existing HTML
const md = exportToMarkdown(htmlString, '~/output.md', { title: 'Exported' });

// Get button markup for templates
const buttonHTML = markdownDownloadButton('my-spec.md');
const buttonCSS = markdownDownloadStyles();
```

---

## Benefits Summary

| Aspect | HTML Output | Markdown Output |
|--------|-------------|-----------------|
| **Visual fidelity** | ✅ Rich CSS, animations, diagrams | ❌ Plain text |
| **Version control** | ❌ Binary-like diffs | ✅ Clean line-based diffs |
| **Accessibility** | ⚠️ Browser required | ✅ Any text reader |
| **Sharing** | ⚠️ File or hosted | ✅ Pastes anywhere |
| **Archival** | ⚠️ Browser-dependent | ✅ Future-proof |
| **Automation** | ⚠️ Parsing difficult | ✅ Easy to parse/process |

**Dual-output gives you the best of both worlds.**

---

## See Also

- `visual-explainer` skill (parent skill)
- `export-md.js` reference implementation
- Template examples in `~/.hermes/skills/productivity/visual-explainer/templates/`
