# Markdown Reviewer

A single-file markdown reviewer with block-level annotations, table of contents, and combined reply export. No build step, no dependencies, no server — just open the HTML file.

![Markdown Reviewer in light mode](screenshots/hero-light.png)

**[Try it live](https://brooksthebuilder.github.io/markdown-reviewer/)**

## What is this?

Markdown Reviewer lets you load any markdown document, read it with proper formatting, and leave annotations on individual blocks (paragraphs, headings, code blocks, tables, etc.). When you're done, copy a combined reply with all your feedback grouped by section — ready to paste into a PR comment, email, or chat.

Built for anyone who reviews markdown docs, architecture specs, READMEs, or technical writing and wants a better workflow than squinting at raw text.

## Features

- **Block-level annotations** — click any paragraph, heading, code block, or table to leave a comment
- **Table of contents** — auto-generated from headings with scroll sync
- **Combined reply** — all annotations grouped by section, one-click copy
- **Export to JSON** — download annotations as structured JSON for tooling
- **Dark / light mode** — follows system preference, toggleable
- **Drag and drop** — drop a `.md` file directly into the browser
- **Paste support** — paste raw markdown into the load modal
- **Progress bar** — reading progress indicator at top of viewport
- **Syntax highlighting** — code blocks highlighted via highlight.js
- **GFM support** — tables, task lists, blockquotes, and all GitHub-flavored markdown
- **Keyboard shortcuts** — `Cmd+Enter` to save, `Escape` to cancel
- **Responsive** — works on smaller screens (sidebar hides gracefully)
- **Zero dependencies at runtime** — single HTML file, CDN-loaded libraries only

## Usage

### Open locally

Download `index.html` and open it in your browser. That's it.

```bash
# Or clone and open
git clone https://github.com/BrooksTheBuilder/markdown-reviewer.git
open markdown-reviewer/index.html
```

### Load content

Three ways to load markdown:

1. **Drag and drop** a `.md` file onto the page
2. **Click "New"** and paste markdown text
3. **Browse** for a file using the file picker

### Annotate

Click any block (paragraph, heading, code block, list, table) to open an annotation card. Type your comment and press `Cmd+Enter` to save (or click Save). Annotated blocks show a blue dot indicator.

### Review your feedback

The right sidebar shows all annotations in document order. The "Combined Reply" section at the bottom groups them by heading — click **Copy** to grab the full text.

![Sidebar with annotations and combined reply](screenshots/sidebar.png)

### Export

Click **Export** in the header to download all annotations as JSON:

```json
{
  "exportedAt": "2026-02-12T...",
  "source": "# Project Architecture...",
  "annotations": [
    {
      "blockId": "block-2",
      "headingContext": "Overview",
      "preview": "The system is built on a microservices architecture...",
      "comment": "Consider adding a diagram here."
    }
  ]
}
```

## Screenshots

### Light mode
![Light mode](screenshots/hero-light.png)

### Dark mode
![Dark mode](screenshots/hero-dark.png)

### Annotation card
![Annotation card open on a block](screenshots/annotation.png)

## How it works

The entire app is a single HTML file (~1650 lines) with embedded CSS and JavaScript. It uses three CDN-loaded libraries:

- [marked](https://github.com/markedjs/marked) — markdown to HTML parsing
- [highlight.js](https://highlightjs.org/) — syntax highlighting for code blocks
- [Inter + JetBrains Mono](https://fonts.google.com/) — typography

Everything else is vanilla JS: DOM manipulation, IntersectionObserver for scroll sync, FileReader for drag-and-drop, Clipboard API for copy. No React, no build step, no bundler.

## License

[MIT](LICENSE)
