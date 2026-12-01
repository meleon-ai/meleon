<!-- The source of the public repo https://github.com/meleon-ai/meleon. Change it here, then copy it there. -->
# Meleon for your agent

Meleon lets your AI agent make images, video and films. This package adds the Meleon connection to your agent, plus one Skill that teaches the agent to show the price before spending, to wait for videos properly and to follow Meleon's tested recipes. You sign in once in your browser with Google or your email, and new accounts start with 100 free credits.

## Install

**Claude Code**

```
/plugin install meleon --marketplace meleon-ai/meleon
```

or `claude plugin marketplace add meleon-ai/meleon`, then `claude plugin install meleon@meleon`.

**Gemini CLI**

```
gemini extensions install https://github.com/meleon-ai/meleon
```

**Codex**

```
codex plugin marketplace add meleon-ai/meleon
```

**Everything else** (ChatGPT, Claude, Grok, Cursor, VS Code, Devin, Zed, Cline, Goose): see https://meleon.ai/install/. The server address is `https://meleon.ai/mcp`.

## What you get

| Tool | What it does |
| --- | --- |
| `get_account` | Credits left and how you pay |
| `generate_image`, `edit_image` | Images from words, or from your own images |
| `generate_video` | Short videos from words or from a start image |
| `get_run`, `list_runs` | Anything you made, in any chat |
| `get_skill` | Read a Meleon recipe |
| `quote_film` | Price a whole film before making it |

Every result is kept in your workspace at https://meleon.ai/workspace/.

## Privacy and terms

https://meleon.ai/privacy/ and https://meleon.ai/terms/. Support: hello@meleon.ai.
