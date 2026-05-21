---
name: hermes-tweet
description: Native Hermes Agent plugin for X/Twitter automation through Xquik. Use for tweet search, account reads, tweet replies, trend monitoring, and approval-gated actions such as posting tweets, posting replies, follows, DMs, monitors, and webhooks.
version: 1.0.0
author: Xquik
license: MIT
platforms: [linux, macos]
prerequisites:
  commands: [hermes, uv]
  env_vars: [XQUIK_API_KEY]
metadata:
  hermes:
    tags: [twitter, x, social-media, hermes-plugin, xquik, tweet-search]
    homepage: https://github.com/Xquik-dev/hermes-tweet
---

# Hermes Tweet - X/Twitter Automation For Hermes Agent

Use Hermes Tweet when a Hermes Agent workflow needs structured X/Twitter tools
for search, reads, monitoring, or explicitly approved account actions.

This skill is for:
- searching tweets and finding relevant X conversations
- reading tweet replies and public tweet context
- looking up users, account status, and trends
- monitoring tweets, keywords, and social signals
- preparing post tweets, post replies, DMs, follows, monitors, and webhooks with
  a human approval step

Hermes Tweet is a Hermes plugin backed by Xquik. It is a better fit than
browser scraping when the workflow needs repeatable tool calls and structured
responses.

## Install

Recommended Hermes plugin install:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

Published package install:

```bash
uv pip install --python ~/.hermes/hermes-agent/venv/bin/python hermes-tweet
hermes plugins enable hermes-tweet
```

Verify the plugin is visible:

```bash
hermes tools list
```

## Credentials

Create an API key from Xquik, then store it in the Hermes runtime environment:

```bash
export XQUIK_API_KEY="xq_..."
export HERMES_TWEET_ENABLE_ACTIONS="false"
```

If you put the key in `~/.hermes/.env` while Hermes is already running, reload
or restart the active Hermes CLI, gateway, or cron session before using
`tweet_read`.

Do not paste API keys, X passwords, cookies, or login material into prompts or
tool arguments.

## Tool Model

Hermes Tweet exposes three tools:

| Tool | Purpose |
|------|---------|
| `tweet_explore` | Search the bundled endpoint catalog. No network call. |
| `tweet_read` | Call catalog-listed read-only Xquik endpoints. |
| `tweet_action` | Call write-like or private endpoints. Disabled by default. |

Default to `tweet_explore` first, then use `tweet_read` for research and
monitoring. Use `tweet_action` only after the user explicitly approves the final
action and `HERMES_TWEET_ENABLE_ACTIONS=true`.

## Quick Verification

Run a no-action probe:

```bash
hermes -z "Use tweet_explore to find tweet search and account endpoints. Do not call tweet_action." --toolsets hermes-tweet
```

If `XQUIK_API_KEY` is configured, verify a read path:

```bash
hermes -z "Use tweet_explore, then read /api/v1/account. Do not call tweet_action." --toolsets hermes-tweet
```

Expected:
- `tweet_explore` works without an API key
- `tweet_read` works after `XQUIK_API_KEY` is configured
- `tweet_action` stays hidden or disabled unless actions are explicitly enabled

## Agent Workflow

1. Clarify whether the request is read-only or action-taking.
2. Call `tweet_explore` to find the relevant endpoint.
3. Use `tweet_read` for searches, replies, user lookups, trends, monitors, and
   audits.
4. Summarize findings with searched terms, endpoint paths, timestamps, and any
   rate-limit or permission errors.
5. For posting tweets, posting replies, DMs, follows, monitor changes, webhook
   changes, or other account actions, draft the exact action first.
6. Wait for explicit user approval before calling `tweet_action`.

## Common Prompts

Search tweets:

```text
Use tweet_explore to find tweet search. Search X for recent posts about Hermes
Agent plugins and summarize recurring questions. Do not call tweet_action.
```

Read replies:

```text
Use tweet_explore to find the tweet reply read endpoint. Read replies for this
tweet URL and group the responses by sentiment and product question.
```

Draft an approved reply:

```text
Use tweet_read to inspect the thread. Draft a reply for approval. Only call
tweet_action after I approve the exact final text.
```

Monitor trends:

```text
Use tweet_explore to find trend and search endpoints. Report current X trends
that mention AI agents, Hermes Agent, and X/Twitter automation.
```

## Pitfalls

- Missing API key exposes only safe discovery behavior.
- Long-running Hermes sessions may need reload or restart after `.env` changes.
- Action endpoints are intentionally unavailable unless
  `HERMES_TWEET_ENABLE_ACTIONS=true`.
- Some write actions can fail due to account permissions, rate limits, or policy
  restrictions. Surface the exact safe error summary to the user.
- Do not use browser automation or cookie scraping as a fallback for this skill.

## Links

- Repo: https://github.com/Xquik-dev/hermes-tweet
- Repository guide: https://github.com/Xquik-dev/hermes-tweet#readme
- Package: https://pypi.org/project/hermes-tweet/
