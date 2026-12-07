---
title: Stale Settings Cards Alert
week: 2026-W50
stale_count: 16
---

# Stale Settings Cards Alert

The following settings/knowledge cards are past their freshness threshold (half-life) and require manual re-verification.

| Brand / Card | Last Verified | Threshold (Days) | Elapsed (Days) | Verification Command & Recheck Links |
| :--- | :---: | :---: | :---: | :--- |
| **Research — AI/LLM news watch (scope: ai-news)**<br>(card.refresh.ai-news) | 2026-11-25 | 2 | **12** | `cat ~/reposoma/raw.research/ai-news/draft/sources.jsonl \| wc -l`<br>[[link](~/reposoma/raw.research/ai-news/draft/sources.jsonl)] [[link](https://www.interconnects.ai/recommendations)] [[link](https://magazine.sebastianraschka.com/recommendations)] [[link](https://newsletter.ruder.io/recommendations)]  |
| **Research — Arch Linux workstation health (scope: arch)**<br>(card.arch) | 2026-10-08 | 7 | **60** | `curl -s https://archlinux.org/feeds/news/ \| grep -c '<item>'`<br>[[link](~/reposoma/raw.research/arch/draft/sources.jsonl)] [[link](https://archlinux.org/feeds/news/)] [[link](https://security.archlinux.org/advisory)]  |
| **LARVA — Houston / CapCom (autonomous orchestration layer)**<br>(card.autonomous-orchestrator) | 2026-10-08 | 60 | **60** | <br>[[link](raw.card.claude-code.md)] [[link](raw.claude-agents.harness.*.md)]  |
| **Anthropic — claude.ai (chat + Projects)**<br>(card.claude-ai) | 2026-10-08 | 21 | **60** | <br>[[link](https://support.claude.com/en/articles/12138966-release-notes)] [[link](https://www.anthropic.com/news)] [[link](https://releasebot.io/updates/anthropic/claude)]  |
| **Anthropic — Claude Code (CLI)**<br>(card.claude-code) | 2026-11-23 | 14 | **14** | `claude --version`<br>[[link](https://code.claude.com/docs/en/changelog)] [[link](https://github.com/anthropics/claude-code)] [[link](https://code.claude.com/docs/en/claude-directory)]  |
| **OpenAI — Codex CLI**<br>(card.codex-cli) | 2026-11-23 | 10 | **14** | `codex --version`<br>[[link](https://learn.chatgpt.com/codex/changelog)] [[link](https://learn.chatgpt.com/codex/developer-commands)] [[link](https://github.com/openai/codex/releases)] [[link](https://developers.openai.com/codex/config-reference)]  |
| **eagle**<br>(eagle) | 2026-10-08 | 30 | **60** | <br> |
| **Google — Gemini CLI**<br>(card.gemini-cli) | 2026-11-25 | 7 | **12** | `gemini --version`<br>[[link](https://geminicli.com/docs/changelogs/)] [[link](https://github.com/google-gemini/gemini-cli/releases)] [[link](https://google-gemini.github.io/gemini-cli/ROADMAP.html)] [[link](https://antigravity.google/docs/cli/gcli-migration)] [[link](https://github.com/google-antigravity/antigravity-cli/releases)] [[link](https://aistudio.google.com/docs/changelog)]  |
| **Research — Laravel / PHP ecosystem (scope: laravel)**<br>(card.laravel) | 2026-11-25 | 7 | **12** | `curl -s https://feed.laravel-news.com \| grep -c '<item>'`<br>[[link](~/reposoma/raw.research/laravel/draft/sources.jsonl)] [[link](https://feed.laravel-news.com)] [[link](https://github.com/laravel/mcp/releases)] [[link](https://github.com/laravel/boost/releases)]  |
| **reposoma**<br>(reposoma) | 2026-10-08 | 30 | **60** | <br> |
| **Cross-tool — Claude Code CLI · Cursor IDE · Gemini CLI (session hygiene + token distro)**<br>(card.session-hygiene) | 2026-10-08 | 28 | **60** | <br>[[link](https://code.claude.com/docs/en/sub-agents)] [[link](https://code.claude.com/docs/en/context-window)] [[link](https://geminicli.com/docs/core/subagents/)] [[link](https://github.com/google-gemini/gemini-cli/issues/8609)] [[link](https://cursor.com/changelog)] [[link](https://code.claude.com/docs/en/prompt-caching)] [[link](https://code.claude.com/docs/en/model-config)] [[link](https://code.claude.com/docs/en/remote-control)] [[link](https://code.claude.com/docs/en/costs)] [[link](https://code.claude.com/docs/en/checkpointing)] [[link](https://learn.chatgpt.com/docs/developer-commands?surface=cli)] [[link](https://cursor.com/docs/models-and-pricing)]  |
| **guide:germline-forge**<br>(germline-forge) | 2026-10-07 | 30 | **61** | <br> |
| **guide:remote-cli**<br>(remote-cli) | 2026-09-11 | 60 | **87** | `tmux has-session -t agentive && grep -c -- '--bed' ~/.config/zsh/system/tailscale.zsh`<br> |
| **guide:remote-control**<br>(remote-control) | 2026-10-08 | 42 | **60** | `claude --version`<br> |
| **guide:sella**<br>(sella) | 2026-09-01 | 42 | **97** | `ls ~/reposoma/raw.guides/sella/ && ls ~/reposoma/raw.guides/sella/src ~/reposoma/raw.guides/sella/raw`<br> |
| **guide:sublime-observer**<br>(sublime-observer) | 2026-11-07 | 30 | **30** | `python3 -I -S -B /home/hruzam/unikuklatrix/nablarva/.dev/session/termbrana-sublime-observer/implementation/observer.py instances`<br> |

---
*Automated notification from the zsh card-freshness checker (week 2026-W50), published once per ISO week by the scheduled host from its own clone. Do not edit. To dismiss, `git mv` it to `_mail/toAll/archive/` and commit. To run manually: `harness-stale`.*
