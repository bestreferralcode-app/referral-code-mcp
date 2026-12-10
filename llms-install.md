# Installing Best Referral Code in Cline

This is a hosted MCP server at `https://bestreferralcode.app/mcp`. Nothing has to be cloned, built or run on the machine, and it needs no API key, account or environment variables.

## Add the server

Open the MCP settings file. In the Cline panel, click the MCP Servers icon, open the Configure tab and click Configure MCP Servers. The Cline CLI keeps the same file at `~/.cline/data/settings/cline_mcp_settings.json`.

Add this entry under `mcpServers` and keep any servers already in the file:

```json
{
  "mcpServers": {
    "referral-code-mcp": {
      "type": "streamableHttp",
      "url": "https://bestreferralcode.app/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `type` to `streamableHttp`. Without it Cline assumes the older SSE transport.

The Remote Servers tab does the same thing without editing JSON: enter `referral-code-mcp` as the name, `https://bestreferralcode.app/mcp` as the URL, and pick Streamable HTTP.

From the Cline CLI:

```
cline mcp add referral-code-mcp https://bestreferralcode.app/mcp --transport http --yes
```

## Check that it works

Once saved, the server lists six tools: `find_referral_code`, `get_signup_steps`, `search_platforms`, `compare_bonuses`, `list_recent_offers` and `submit_referral_code`. A safe first call is `find_referral_code` with the platform `bybit`. It only reads the directory.

## Before a sign-up

These are referral codes, so the person who shared a code, or the site, may get a reward when it is used. Tell the person that and wait for a yes before applying one. `submit_referral_code` sends a person's own code to the site for review, so leave it out of `autoApprove` and call it only when the person asks. The whole flow is in the [agent skill](skills/referral-code-mcp/SKILL.md).
