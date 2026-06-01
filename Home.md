# Memcore Cloud Wiki

<p align="center">
  <img src="https://raw.githubusercontent.com/strmforge/memcore-cloud/main/assets/brand/yifanchen-logo.jpg" alt="Memcore Cloud" width="220"/>
</p>

<p align="center">
  <strong>Local-first, source-backed memory for AI agents.</strong>
</p>

**Memcore Cloud** helps Claude Desktop, Claude Code CLI, Codex, OpenClaw, Hermes, and other local AI tools remember what matters without replacing your original records with summaries.

**忆凡尘 / Yifanchen** remains the Chinese name and codename.

## What This Wiki Is For

The Wiki is the user manual, not a second changelog. Use it to understand:

- what Memcore Cloud does;
- how to install it;
- how to run the first safe capability check;
- which local AI tools are visible and which ones can run a safe check;
- what source-backed memory means;
- what boundaries stay in place.

For release history, use [Update history](https://github.com/strmforge/memcore-cloud/blob/main/UPDATE_HISTORY.md). For low-level engineering changes, use [CHANGELOG](https://github.com/strmforge/memcore-cloud/blob/main/CHANGELOG.md).

## 中文概览

Memcore Cloud（忆凡尘 / Yifanchen）是一个本机 AI 记忆中心。它把你在 AI 工具里留下的有用线索保存在自己的电脑上，并尽量带着来源，让下一个窗口、下一个 agent 不用每次从零开始。

它不是新的聊天入口，也不是摘要仓库。原始记录仍然是最高事实；知意和行策只是从原始记录上长出的经验。

## Start Here

- [[安装]]
- [[第一次使用]]
- [[平台接入]]
- [[知意]]
- [[经验与数据]]
- [[常见问题]]

## Current Version

| Item | Value |
|---|---|
| Current release | `2026.6.1` |
| Repository | https://github.com/strmforge/memcore-cloud |
| Release | https://github.com/strmforge/memcore-cloud/releases/tag/v2026.6.1 |
| Local page | `http://127.0.0.1:9850` |
| Local MCP | `http://127.0.0.1:9851/mcp` |

## Safe First Check

After installation, do not start with real recall. Ask the connected client to call `zhiyi_recall` with:

```json
{"query":"capability check","mode":"capability_check"}
```

A healthy first result should say:

```text
read_only: true
recall_performed: false
raw_excerpt_returned: false
mcp_tools: ["zhiyi_recall"]
```

Real memory recall should be tested only after you intentionally choose to do it.

## Core Idea

Memcore Cloud keeps the trail of work on your own machine:

- original records stay original;
- recalled memories can point back to sources;
- Claude Desktop and Claude Code CLI stay separate;
- official-login, relay, and CLI-related records keep attribution boundaries;
- installing a skill means connection intent, not permission to read chat bodies.
- finding a local AI tool means Memcore Cloud saw an entry point, not that it can read or import that tool's memory.

## One Sentence

Memcore Cloud lets the AI tools you already use remember useful context with sources, without turning your private local records into unverifiable summaries.
