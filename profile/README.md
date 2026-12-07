<div align="center">
  <a href="https://ndoc.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndoc-ai/.github/main/assets/logo-light.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndoc-ai/.github/main/assets/logo-dark.png">
      <img src="https://raw.githubusercontent.com/ndoc-ai/.github/main/assets/logo-dark.png" alt="ndoc logo" width="50" height="50">
    </picture>
  </a>
  <h1>ndoc.ai</h1>
  <p><strong>The office suite, reimagined for AI.</strong></p>
  <p><a href="https://ndoc.ai">Explore ndoc.ai</a></p>
</div>

---

ndoc.ai is the office suite reimagined for AI: your data, quant analysis, written argument, live slides, dashboards, and mini-apps living together in one ndoc you build with AI and your team.

Rather than bolting AI onto legacy office files, ndoc is designed from first principles as a unified medium for human–AI collaboration.

## One ndoc, four connected surfaces

| Surface | Description |
| --- | --- |
| **Stage** | Interactive experiences for exploring results, including dashboards, simulations, and mini-apps. |
| **Slides** | Live, data-backed presentations for sharing work in meetings and reviews. |
| **Narrative** | Publication-grade written work with prose, tables, LaTeX math, citations, and figures linked to their computations. |
| **Model** | The underlying datasets and Python analysis, with inspectable tables, scripts, and dependency graphs. |

These surfaces share the same project state, so when assumptions change, the analysis and the related content can update together in the same ndoc.

## Built from first principles

- **AI-native formats:** Markdown, React, Python, Parquet, and JSON.
- **Traceable results:** Numbers and figures can be traced back to the run and data that produced them.
- **Built-in context:** Every ndoc carries its own Purpose, Audience, Tone, and Custom Instructions.
- **Three-level memory:** ndoc can remember conventions at the ndoc, personal, and workspace levels.
- **Collaborative workflows:** Shared drafts, anchored comments, tasks, named versions, and governed sharing.
- **Interactive sharing:** Readers can explore scenarios, inspect calculations, and ask AI questions grounded in the work itself.
- **Safe by design:** Stage code and Python analysis run in isolated, network-free environments.

## The `.ndoc.html` format

Every ndoc can be exported as a single, self-contained `.ndoc.html` file for interactive offline viewing and clean re-import into ndoc.ai.

## Connect your AI agent

ndoc works with AI agents such as Claude, ChatGPT, and Gemini through MCP.

**Remote MCP endpoint:** `https://ndoc.ai/mcp`

### Claude Code

```bash
claude mcp add --transport http ndoc https://ndoc.ai/mcp
```

### Codex

```bash
codex mcp add ndoc --url https://ndoc.ai/mcp
codex mcp login ndoc
```

### Gemini CLI

```bash
gemini mcp add --transport http ndoc https://ndoc.ai/mcp
```

Then run `/mcp auth ndoc` inside Gemini CLI.

## Our mission

ndoc exists to remove the glue work between tools, so people can spend less time stitching files together and more time thinking, analyzing, and sharing their work.

**Think with AI, not just prompt it.**

## Explore ndocs on ndoc Crafts

On [ndoc Crafts](https://crafts.ndoc.ai/) you can discover interactive Stages made with ndoc and shared by the community: dashboards, models, decks, and mini-apps. Explore a Stage, then open the ndoc behind it.

**Explore at [crafts.ndoc.ai](https://crafts.ndoc.ai/).**

---

**Useful links:**
- [What is ndoc](https://ndoc.ai/)
- [Blog](https://ndoc.ai/s/01a1f492-eb98-7212-88ef-5bc7231eab49)
- [Crafts](https://crafts.ndoc.ai)
- [Linkedin](https://www.linkedin.com/company/ndoc-ai)

---

**ndoc.ai is committed to open-sourcing the ndoc format. It is not open source yet.*

[Privacy](https://ndoc.ai/s/01a15c93-adeb-70f5-b3e9-2f9fe8e14b40) · [Terms](http://ndoc.ai/s/01a15cb3-13c7-70e8-be7e-5d33424d2252)
