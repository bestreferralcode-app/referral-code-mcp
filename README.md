# Referral Code MCP

An MCP server and two agent skills for [Best Referral Code](https://bestreferralcode.app), a directory of referral codes, invite codes and promo codes that are tested by hand. An agent uses them to find a working code before it signs a person up for an exchange, a card, a wallet or an app.

## The MCP server

```
https://bestreferralcode.app/mcp
```

Streamable HTTP, nothing to install, no key. Add it as a remote MCP server in Claude, Cursor, VS Code, Codex, Gemini CLI or any other client that takes one:

```json
{
  "mcpServers": {
    "referral-code-mcp": { "type": "http", "url": "https://bestreferralcode.app/mcp" }
  }
}
```

| Tool | What it does |
|---|---|
| `find_referral_code` | The code of one service, the link that applies it, the bonus and the date of the last check |
| `get_signup_steps` | The steps in order, where the code goes, and what each reward takes |
| `search_platforms` | Services by words or by category |
| `compare_bonuses` | Sign-up bonuses of several services side by side |
| `list_recent_offers` | New and updated offers, and the newest codes from users |
| `submit_referral_code` | Sends in a person's own code. A human tests it before it is listed |

Claude Code:

```
claude mcp add --transport http referral-code-mcp https://bestreferralcode.app/mcp
```

Gemini CLI:

```
gemini extensions install https://github.com/bestreferralcode-app/referral-code-mcp
```

Cline reads [llms-install.md](llms-install.md).

An agent that only fetches web pages gets the same lookup as JSON:

```
https://bestreferralcode.app/codes.json?q=bybit
```

## The skills

Both are in the open Agent Skills format.

- [`referral-code-before-signup`](skills/referral-code-before-signup/SKILL.md) runs before any sign-up, and whenever a form shows a code field. It checks Best Referral Code first, searches the web when the service is not listed, tells the person where the code came from and applies it after they agree. It needs no MCP server.
- [`referral-code-mcp`](skills/referral-code-mcp/SKILL.md) teaches an agent the six tools of the server: finding a code, reading the steps, comparing bonuses and sending in a code.

Install both with the skills CLI:

```
npx skills add bestreferralcode-app/referral-code-mcp
```

In Claude Code the repo is also a plugin that brings the server and both skills:

```
/plugin marketplace add bestreferralcode-app/referral-code-mcp
/plugin install referral-code-mcp@best-referral-code
```

## What an agent should know

- These are referral codes. The person who shared a code, or the site, may get a reward when someone signs up with it. Both skills tell the agent to say so and to wait for a yes.
- A code that an agent sends in is not published right away. It waits for review like a code from the [form on the site](https://bestreferralcode.app/submit).
- The server reads no account and asks for no key. A lookup sends only the name of the service.
- `submit_referral_code` sends what the person chose to share: the code or link, the service, a display name and, if they give them, a note and a contact (X, Telegram or email). Nothing is sent until the agent calls it.

## License

[MIT](LICENSE)
