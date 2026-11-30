---
title: Stale Settings Cards Alert
week: 2026-W49
stale_count: 10
---

# Stale Settings Cards Alert

The following settings/knowledge cards are past their freshness threshold (half-life) and require manual re-verification.

| Brand / Card | Last Verified | Threshold (Days) | Elapsed (Days) | Verification Command & Recheck Links |
| :--- | :---: | :---: | :---: | :--- |
| **Research — AI/LLM news watch (scope: ai-news)**<br>(card.refresh.ai-news) | 2026-11-25 | 2 | **5** | `cat ~/reposoma/raw.research/ai-news/draft/sources.jsonl \| wc -l`<br>[[link](~/reposoma/raw.research/ai-news/draft/sources.jsonl)] [[link](https://www.interconnects.ai/recommendations)] [[link](https://magazine.sebastianraschka.com/recommendations)] [[link](https://newsletter.ruder.io/recommendations)]  |
| **Research — Arch Linux workstation health (scope: arch)**<br>(card.arch) | 2026-10-08 | 7 | **53** | `curl -s https://archlinux.org/feeds/news/ \| grep -c '<item>'`<br>[[link](~/reposoma/raw.research/arch/draft/sources.jsonl)] [[link](https://archlinux.org/feeds/news/)] [[link](https://security.archlinux.org/advisory)]  |
| **Anthropic — claude.ai (chat + Projects)**<br>(card.claude-ai) | 2026-10-08 | 21 | **53** | <br>[[link](https://support.claude.com/en/articles/12138966-release-notes)] [[link](https://www.anthropic.com/news)] [[link](https://releasebot.io/updates/anthropic/claude)]  |
| **eagle**<br>(eagle) | 2026-10-08 | 30 | **53** | <br> |
| **reposoma**<br>(reposoma) | 2026-10-08 | 30 | **53** | <br> |
| **Cross-tool — Claude Code CLI · Cursor IDE · Gemini CLI (session hygiene + token distro)**<br>(card.session-hygiene) | 2026-10-08 | 28 | **53** | <br>[[link](https://code.claude.com/docs/en/sub-agents)] [[link](https://code.claude.com/docs/en/context-window)] [[link](https://geminicli.com/docs/core/subagents/)] [[link](https://github.com/google-gemini/gemini-cli/issues/8609)] [[link](https://cursor.com/changelog)] [[link](https://code.claude.com/docs/en/prompt-caching)] [[link](https://code.claude.com/docs/en/model-config)] [[link](https://code.claude.com/docs/en/remote-control)] [[link](https://code.claude.com/docs/en/costs)] [[link](https://code.claude.com/docs/en/checkpointing)] [[link](https://learn.chatgpt.com/docs/developer-commands?surface=cli)] [[link](https://cursor.com/docs/models-and-pricing)]  |
| **guide:germline-forge**<br>(germline-forge) | 2026-10-07 | 30 | **54** | <br> |
| **guide:remote-cli**<br>(remote-cli) | 2026-09-11 | 60 | **80** | `tmux has-session -t agentive && grep -c -- '--bed' ~/.config/zsh/system/tailscale.zsh`<br> |
| **guide:remote-control**<br>(remote-control) | 2026-10-08 | 42 | **53** | `claude --version`<br> |
| **guide:sella**<br>(sella) | 2026-09-01 | 42 | **90** | `ls ~/reposoma/raw.guides/sella/ && ls ~/reposoma/raw.guides/sella/src ~/reposoma/raw.guides/sella/raw`<br> |

---
*Automated notification from the zsh card-freshness checker (week 2026-W49), published once per ISO week by the scheduled host from its own clone. Do not edit. To dismiss, `git mv` it to `_mail/toAll/archive/` and commit. To run manually: `harness-stale`.*
