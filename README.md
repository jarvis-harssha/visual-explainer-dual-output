# Visual Explainer: Dual-Output (HTML + Markdown)

[![Skill](https://img.shields.io/badge/skill-visual--explainer-blue)](https://github.com/harssha6/visual-explainer-dual-output)

> **Pattern ID:** `visual-explainer-dual-output`  
> **Version:** 1.0.0  
> **Category:** Documentation / Diagramming

## Purpose

When generating visual explainer spec documents (HTML), also generate a Markdown export alongside for:

- **Version control** — MD files diff cleanly in git
- **Accessibility** — Screen readers and text-only consumption
- **Portability** — Easy sharing in Slack, Notion, GitHub
- **Archival** — Long-term readable without browser rendering

The Markdown is **generated at build time**, not extracted client-side. Both files share a base name and stay in sync.

## Key Features

- **Build-time generation** of both HTML and Markdown formats
- **YAML frontmatter** in Markdown for metadata
- **Mermaid code blocks** preserved in Markdown
- **GFM tables** for structured data
- **Download button** in HTML templates for easy MD access
- **Sync contract** to keep generators aligned

## Quick Start

```javascript
const { generateDualOutput } = require('./export-md.js');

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

// Creates:
// - system-architecture-v2.html  (visual spec with download button)
// - system-architecture-v2.md    (markdown export with YAML frontmatter)
```

## Output Structure

```
~/.agent/diagrams/
├── spec-name-abc123.html   ← Visual spec with download button
└── spec-name-abc123.md     ← Markdown export (YAML frontmatter)
```

## Documentation

See [SKILL.md](./SKILL.md) for full implementation details, including:

- Module structure and API reference
- Markdown format specifications
- HTML template integration
- Sync contract between generators
- Testing checklist

## License

MIT
