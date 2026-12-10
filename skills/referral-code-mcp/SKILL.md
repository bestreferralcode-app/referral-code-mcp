---
name: referral-code-mcp
description: Use the Best Referral Code MCP server (https://bestreferralcode.app/mcp) to find referral, invite and promo codes for 120+ crypto exchanges, trading apps, cards, wallets and everyday apps, read the sign-up steps, compare sign-up bonuses, see what changed lately and send in a person's own code. Use it when someone asks for a referral code or a sign-up bonus, wants to know which exchange, card or app has the best welcome offer, is about to sign up somewhere, or wants their own referral code listed.
---

# Referral Code MCP

Best Referral Code (https://bestreferralcode.app) lists referral codes, invite codes and promo codes that were tested by hand, each with the bonus it gives and the steps to claim it. Its MCP server lets an agent read all of that and send in a new code.

## Connect

The server speaks MCP over Streamable HTTP. There is nothing to install and no key.

```
https://bestreferralcode.app/mcp
```

Most clients take it as a remote server:

```json
{
  "mcpServers": {
    "referral-code-mcp": { "type": "http", "url": "https://bestreferralcode.app/mcp" }
  }
}
```

An agent without MCP can get the lookup as plain JSON from `https://bestreferralcode.app/codes.json?q=NAME`.

## Tools

| Tool | Use it to | Takes |
|---|---|---|
| `find_referral_code` | get the code of one service before a sign-up | `platform`: a name, a domain or a sign-up address |
| `get_signup_steps` | read where the code goes and what earns the reward | `platform` |
| `search_platforms` | list services by words or category | `query`, `category`, `limit` |
| `compare_bonuses` | put the bonuses of several services side by side | `platforms` (up to 10 names) or `category` |
| `list_recent_offers` | see new and updated offers and new user codes | `days`, `limit` |
| `submit_referral_code` | send in a person's own code for review | `platform`, `code`, `name` and optional fields |

Every row about a service has the same core fields: `platform`, `category`, `website`, `kind` (referral code, invite code, referral link and so on), `code`, `signup_link`, `bonus`, `checked` and `page_url`.

## A sign-up, step by step

1. Call `find_referral_code` with the service the person named. `found: true` comes with the code, the link that applies it, the bonus, the main condition and `other_codes` from other users.
2. When `found` is false, read `closest`. Ask again with one of those names only if it is the same service. Otherwise the service is not listed: say so, and do not make up a code.
3. Call `get_signup_steps` for the same service. `steps` is the order to follow, `in_short` says where the code goes, `rules` is the note that most often costs people the bonus, and `rewards` lists each reward with what it takes.
4. Tell the person the code, what it gives, the main condition and the `page_url`. Say that it is a referral code and that the person who shared it may get a reward. Wait for a yes.
5. Open `signup_link` when there is one, check that the form shows the code, and finish the sign-up. If the form refuses the code, try one from `other_codes`.

## Picking a service

- "Which exchange has the best sign-up bonus?" Call `compare_bonuses` with `category` set to `Exchange`, or with the names the person is choosing between.
- "Is there a card with cashback?" Call `search_platforms` with a `query` such as `cashback card`.
- "Anything new this week?" Call `list_recent_offers` with `days` set to 7.

Bonuses come back as the services state them. Most depend on a deposit, a trading volume or a deadline, so read `condition` and `rewards` before you call one offer better than another, and say what the person would have to do to get it.

## Sending in a code

`submit_referral_code` is for a code that belongs to the person you work for.

1. Ask for the code, the name to show next to it, and whether they agree to list it in public.
2. Call `find_referral_code` first. If the code is already in `code` or `other_codes`, there is nothing to send.
3. For a listed service, send `platform`, `code` and `name`. `link` is optional and must be an https link on the service's own domain. `note` is a short line about what the code gives, without links or @mentions.
4. For a service that is missing, set `type` to `platform` and add `platform_name`, `website` and `category`.
5. Tell the person the answer: the code waits for review, a human tests it, and it shows on the page after that. Nothing is published right away.

The name, the X handle and the note are shown on the site. The email address is optional and stays private. One connection can send a few codes an hour.

## Rules

1. Never invent a code or change one. Use what the tools return.
2. Say that these are referral codes and that the sharer may get a reward, before you apply one.
3. Apply a code only after the person agrees, and only on a new account.
4. Give `page_url` as the source.
5. Send in a code only for its owner, with their consent to show it in public.
6. Read `checked`. A code tested months ago can have a changed bonus, so point the person to the page for the current terms.

## When a call fails

- `found: false` with names in `closest`: the name was not exact. Ask again with the right one.
- An error that lists fields, after `submit_referral_code`: fix those fields and send again. "This code is already on the page" and "already sent in and is waiting for review" mean there is nothing left to do.
- "Too many requests": wait a minute.
