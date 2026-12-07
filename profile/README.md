# ndoc.ai

**The office suite, reimagined for AI.**

[**Explore ndoc.ai**](https://ndoc.ai)

ndoc is an AI-native workspace that brings data, quantitative analysis, written documents, live presentations, interactive dashboards, and mini-apps together in a single, self-contained file that you build with AI and your team.

Rather than adding AI to traditional office formats, we're building a new medium for human–AI collaboration, designed from the ground up around open, interoperable technologies.

## One ndoc, four connected surfaces

| Surface | Description |
| --- | --- |
| **Stage** | Interactive dashboards, data visualizations, simulations, calculators, and functional mini-apps. |
| **Slides** | Live presentations with custom themes, interactive controls, and data-backed content. |
| **Narrative** | Documents, reports, and research papers with rich formatting, LaTeX math, citations, and figures linked to their underlying computations. |
| **Model** | Datasets and Python analysis, organized as a visual dependency graph with inspectable tables and scripts. |

These surfaces share the same underlying project state. When an assumption changes, AI can rerun the analysis and update the related content within the same ndoc.

## Built from first principles

- **AI-native component formats:** Markdown for narrative, React and TypeScript for interactive experiences and slides, Python for quantitative analysis, Parquet and SQL for data, and JSON for themes and metadata.
- **Traceable results:** Inspect the Python run and datasets behind linked numbers and figures.
- **Built-in context and memory:** Each ndoc carries its own purpose, audience, tone, and custom instructions, alongside document-, personal-, and workspace-level memory.
- **Collaborative workflows:** Work together on shared drafts with anchored comments, tasks, named versions, and role-based sharing permissions.
- **Interactive sharing:** Let readers explore scenarios, inspect calculations, and ask AI questions grounded in the work itself.
- **Sandboxed execution:** Interactive Stage code and Python analysis run in isolated, network-free environments.

## The `.ndoc.html` format

An ndoc can be exported as a single, self-contained `.ndoc.html` file for interactive offline use in a browser and re-imported into ndoc.ai.

The format brings data, code, narrative, slides, and interactive experiences together using open component formats, so the work is not tied to a collection of proprietary office files.

## Connect your AI agent

ndoc supports the **Model Context Protocol (MCP)**, allowing external AI agents to connect to authorized ndoc workspaces.

**Remote MCP endpoint:** `https://ndoc.ai/mcp`

Claude Code:

```sh
claude mcp add --transport http ndoc https://ndoc.ai/mcp
```

Codex:

```sh
codex mcp add ndoc --url https://ndoc.ai/mcp
codex mcp login ndoc
```

Gemini CLI:

```sh
gemini mcp add --transport http ndoc https://ndoc.ai/mcp
```

Then run `/mcp auth ndoc` inside Gemini CLI.

## Our mission

We want to remove the glue work between tools, so people can spend less time keeping files in sync and more time exploring ideas, analyzing data, and sharing their work.

**Think with AI, not just prompt it.**

[**Get started at ndoc.ai**](https://ndoc.ai)
