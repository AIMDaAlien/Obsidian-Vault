---
type: project-showcase
topic: Lilac Search
category: Agents & Tooling
created: 2026-10-25
updated: 2026-11-27
tags: [lilac-search, searxng, mcp, agents, homelab, search, evaluation, showcase]
publish: true
machine: bigrig
title: "Lilac Search: self-hosted web access for my agents"
---
# Lilac Search: self-hosted web access for my agents

**Category:** [[Agents & Tooling]] · **Vault:** [[Vault Map]]

Every AI agent I run, on the desktop and on the Mac (Claude Code, Codex, opencode, Hermes), reaches the web through one gateway on my Unraid server. Their built-in web search and fetch are switched off. The gateway sits in front of a self-hosted SearXNG and gives agents two tools over MCP and REST: **search** and **fetch**, which returns a page's readable text. One place to log, cache, rate-limit and improve web access, without paying for search API keys.

## Architecture

```mermaid
flowchart LR
  A[Agents on desktop and Mac] -->|MCP / REST| G[Lilac Search gateway<br/>Unraid · <lan-ip-5>:8084]
  G --> S[SearXNG]
  S --> E[Public search engines]
  G -->|fetch + extract| W[Web pages]
  G --- C[(Cache + call log)]
```

- **search**: SearXNG results, merged and de-duplicated, top 5 by default.
- **fetch**: up to 10 URLs, extracted to text or Markdown. Each URL reports its own error (`http_403`, `needs_js`, `timeout`…) instead of failing the call.
- The gateway answers only IP literals and known names, which blocks DNS rebinding from browser pages.

## v2: a better ranking that lost to my own judgement

v2 was a full tuning pass (October 2026): engine choice per index, a new ranker with priors, reading the top pages during the search to re-sort them, verbatim passages, prefetch, and later a "rescue" step that read blocked pages via arXiv, the Internet Archive or a headless Chromium.

On paper it won. On 80 frozen query pools with about 2,000 Claude-judged labels, ranking roughly tied v1, and readable pages in the top 4 rose from 82 % to 93 %. So I judged it myself in two **blind A/B rounds**: the same query, two top-3 lists, sides shuffled.

| Round | v1 wins | v2 wins | Tie |
|---|---|---|---|
| 1: v1 vs v2 (30 queries) | 11 | 9 | 10 |
| 2: v1 vs v2.1, 20 new queries | **10** | 5 | 5 |
| 2: v1 vs v2.1, the 10 round-1 losses | **8** | 1 | 1 |

v2 kept swapping official sources (project docs, GitHub repos, papers) for third-party pages. The Claude judge didn't mind; I did. Version 2.1 added a primary-source signal (the site or repo owner the query names ranks higher), and it still lost. **Lesson:** an LLM judge is a good filter but not the final word. What "a good result" means for my agents is my call, and two blind rounds were enough to settle it.

The rescue step taught a second lesson. A live check claimed 16 of 28 blocked pages rescued, but reading the copies showed 7 were bot-check pages ("Performing security verification") and one was nothing but a shop's menus. Only 9 were real. It now rejects walls and copies that don't carry the result's title.

## v1.1: keep v1's ranking, take the speed

Each v2 stage has a switch, and with all of them off the gateway behaves exactly like v1. So I measured each speed lever live on top of v1's ranking: 7 configurations side by side, 24 real queries, replaying what an agent does (search, think 2 s, fetch the top 3). The order of configurations was shuffled per query. Running v1 twice set the noise floor: only 79 % of the top 3 repeat, because engines are flaky.

| Configuration | Agent time p50 / p95 | Fetch p50 | Top 3 shared with v1 |
|---|---|---|---|
| v1 | 1,213 / 2,379 ms | 460 ms | — |
| v1 again (noise) | 1,164 / 2,650 ms | 410 ms | 0.79 |
| + SearXNG timeout cap | 1,242 / 2,708 ms | 504 ms | 0.83 |
| **+ prefetch** | **711 / 1,812 ms** | **2 ms** | 0.83 |
| + prefetch + rescue | 776 / 6,028 ms | 2 ms | 0.82 |
| + engine plan | 714 / 2,623 ms | 2 ms | 0.53 |
| + read and re-sort | 1,394 / 2,563 ms | 1 ms | 0.56 |

**Prefetch** is the one lever that pays: as soon as a search returns, the gateway downloads the top results in the background, so the agent's fetch is served from cache. Half the time the agent waits, with the same results. Rescue saved 1 page in 24 queries at the cost of a 6-second tail. The engine plan and the re-sort changed the ranking, the thing I had just voted against twice.

**Deployed 2026-11-09:** v1's engines and ranking plus prefetch, plus the v2 code's crash-isolated page parsing (libxml2 had crashed the gateway under concurrent extraction). Live check: agent p50 812 ms, 22 of 30 pages already prefetched. The MCP tool descriptions now describe only the stages that are switched on, so agents aren't promised passages they won't get.

## What I'd keep from this

- Build every stage behind a switch. It turned "port the good parts" into a configuration change, and made the live comparison cheap.
- Measure against a noise floor (the same system run twice) before calling a change "ranking-neutral".
- Read the output, not the counter: a "rescued" page can be a bot wall.
