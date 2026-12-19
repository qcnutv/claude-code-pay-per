# Claude Code without subscription: how to pay per token instead of $20 a month, what a heavy month really costs, and when Pro is still cheaper

Yes, Claude Code runs without any Claude subscription. Anthropic's setup docs list a Claude Console account billed per token as one of the supported login paths, and the Claude Help Center states plainly that "Claude Code prioritizes environment variable API keys over authenticated subscriptions" (re-checked November 2026). At Anthropic's list prices from late October 2026, Claude Sonnet 5.5 costs $2 per million input tokens and $10 per million output tokens, so the real question is whether metered billing beats the $20 Pro plan for how often you actually code.

To be clear about what this route involves: you still pay per request from a funded account, and nothing here is free. What changes is that a week without coding costs $0, and there is no five-hour session window or weekly cap.

> **Quick pick:** if you use Claude Code a few sessions a week or less, or your usage comes in bursts, pay per token. PayPerQ (ppq.ai), a prepaid AI gateway, runs Claude Code through an Anthropic-compatible endpoint with balances you can top up from $0.10 by card or crypto, no subscription attached. 👉 [Check PayPerQ's prepaid pricing and top up a balance](https://ppq.ai/invite/febae3ed). If you run it several hours every day, read the "when the subscription is still cheaper" section before deciding.

## How Claude Code works without a subscription

The free claude.ai plan does not include Claude Code at all. Anthropic's setup page says it requires a Pro, Max, Team, Enterprise or Console account, and the pricing table confirms Claude Code appears only in paid plans. So if `claude` installs fine and then asks you to sign in, you have three ways forward that involve no recurring plan:

1. **A Claude Console account**, the official route. You sign in with a Console account (or set `ANTHROPIC_API_KEY`) and pay per token at Anthropic's API rates, funded by prepaid usage credits. Console sign-in without creating an API key needs Claude Code v2.1.242 or later, and your first Console login creates a workspace named "Claude Code" where you can set spend limits. Note that `/usage` inside Claude Code is only a local estimate at list prices; the Console's Usage page is the authoritative bill.
2. **An Anthropic-compatible gateway.** You point `ANTHROPIC_BASE_URL` at a third-party endpoint and put that provider's key in `ANTHROPIC_AUTH_TOKEN`. Gateways set their own prices, sometimes below Anthropic's list rates, and they accept payment methods Anthropic doesn't.
3. **A cloud provider.** If your company already pays for Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry, Claude Code can bill there per token. Spend controls live in that cloud's billing console, which makes this mostly an organizational route.

All three bill per token. The differences are price, payment methods, and who controls the spend caps.

## Every option and plan, compared

| Option | Claude Code? | Price (as listed Oct 2026) | How usage works | Best fit |
| --- | --- | --- | --- | --- |
| Free claude.ai | No | $0 | Chat only | Not usable for Claude Code |
| Pro | Yes | $20/mo, or $17/mo billed annually ($200 up front) | Shared pool with Claude chat; 5-hour session limit plus weekly limit | One person coding most days |
| Max | Yes | From $100/mo | 5x Pro's usage per 5-hour session | Heavy daily use |
| Ultra | Yes | $200/mo | Verified accounts have no 5-hour limit | All-day agent runs |
| Team | Yes | Per seat | Seat allowance | Small orgs |
| Enterprise | Yes | $20/seat/mo + usage at API rates | Usage billed at API rates | Orgs with procurement |
| Console API (no subscription) | Yes | Prepaid credits, per token | API list rates; no session windows | Light or irregular use |
| [ PayPerQ gateway, top up from $0.10 and pay per request](https://ppq.ai/invite/febae3ed) | Yes | Prepaid balance | Per request at recorded upstream cost; card or crypto | Light or irregular use, mixed models |

On October 30, 2026, Anthropic renamed Max 5x to Max and Max 20x to Ultra; prices didn't change. Pro works out to $240 a year on monthly billing versus $200 on annual. Prices shift, so treat the checkout page as the final word.

The key tradeoff: Pro's $20 buys a predictable bill, but the usage pool is shared across web, desktop, mobile and Claude Code, so a long chat in the browser drains the same pool your terminal draws from. Metered billing has no windows, though a heavy week can run past $20 quickly; the arithmetic is in the next sections.

## The credential order that decides what you pay

This is the part most articles skip, and it answers "why am I being billed per token when I have Pro," or the reverse, "why is my key being ignored." Anthropic's authentication docs rank credentials in this order:

1. Cloud provider flags: `CLAUDE_CODE_USE_BEDROCK`, `_VERTEX`, `_FOUNDRY`
2. `ANTHROPIC_AUTH_TOKEN`, sent as a Bearer header (this is the gateway variable)
3. `ANTHROPIC_API_KEY`, sent as an X-Api-Key header; interactive mode asks you to approve it once
4. The output of an `apiKeyHelper` script
5. `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token` (this one uses your subscription)
6. Anthropic profile and federation credentials
7. The subscription login you created with `/login`

Two practical consequences follow. A stray `ANTHROPIC_API_KEY` left in your environment beats your Pro login, so you pay API rates without realizing it; run `echo $ANTHROPIC_API_KEY` before a long session if you're on a plan. And there's a trap for gateway users specifically: Anthropic's gateway docs state that when both a shell export and the `env` block in `~/.claude/settings.json` set the same variable, the settings-file value applies, so a stale token in settings.json overrides the fresh one you just exported. Run `/status` inside Claude Code to see which credential is actually active, and `/logout` to clear an old Anthropic login still saved on the machine.

## What pay-per-token Claude Code actually costs

There is no honest universal monthly number, because Claude Code is an agent loop: it reads context, calls tools, spawns subagents, and every one of those moves tokens. But there are real anchors to work from.

Anthropic's own costs page reports that across enterprise deployments the average is roughly $13 per developer per active day, or $150 to $250 per developer per month, with 90% of users staying under $30 per active day (as of October 2026). A light user can spend well under a Pro subscription; a heavy user can spend far more than Max.

At list prices, a single large request is easy to price by hand: 100K input tokens plus 20K output on Sonnet 5.5 comes to $0.20 + $0.20, or $0.40. The same request on Opus 5.5 is $0.80, and on Haiku 5.5, whose rate applies to prompts up to 100K tokens, it's $0.02. Haiku costs about a fortieth of Opus per uncached token, which is why routing quick turns to a cheap model changes the bill more than any other setting. One measurement of real Claude Code tasks (AutoRouter's, October 28, 2026) put the cost at about $0.084 per task on Opus 5.5, $0.037 on Sonnet 5.5 and $0.0035 on Haiku 5.5, or roughly $84, $37 and $3.50 per 1,000 tasks.

Prompt caching cuts these figures further. Claude Code keeps session context stable so repeated parts get cached automatically, and APIVAI, one gateway, lists Sonnet 4.6 cache reads at $0.11 per million tokens against $1.14 for normal input. If roughly 80% of a session's input is read from cache, the input portion of the bill drops to about a third of the uncached figure. All the estimates above ignore caching, so treat them as upper bounds.

One more billing detail worth knowing: thinking tokens count as output tokens, so reasoning-heavy models inflate the output side of the bill.

## Running Claude Code through PayPerQ

PayPerQ is a prepaid gateway with no account tiers and no subscription: you top up a balance from $0.10 by card or crypto and pay per request. The company says most of its users spend about $4 a month; that figure covers general chat use, and a Claude Code agent loop burns far more tokens than a chat session, so budget from the cost section above rather than from that number.

Setup is two environment variables:

bash
export ANTHROPIC_BASE_URL="https://api.ppq.ai"
export ANTHROPIC_AUTH_TOKEN="<your PayPerQ key>"


Then, in order:

1. Create your key from the API docs page and put a budget on it, so one runaway session can't drain the whole balance.
2. Start `claude` from the same shell and run `/status`; the Anthropic base URL line should read `https://api.ppq.ai`.
3. If a previous Anthropic login is saved on the machine, run `/logout` once so the PayPerQ credential is the one in use.
4. Pick the model by ID. Claude models work under short aliases like `claude-sonnet-5.5`, and routing suffixes let you choose between providers: `:floor` routes to the cheaper one, `:nitro` to the faster one, and `:online` adds web search, with its fee, on paid requests. Billing is recorded after each request from the upstream provider's reported usage, so you pay the real generation cost either way; per-model prices live in the model catalog and move with the market.

👉 [Create your PayPerQ key and check current per-model prices](https://ppq.ai/invite/febae3ed)

If you'd rather drop Claude bills entirely, the same guide covers a private mode that proxies open-weight models: export `PPQ_API_KEY`, run `npx -y ppq-private-mode`, and the proxy prints settings pointing Claude Code at a local endpoint with `private/glm-5-3` as the main model and `private/deepseek-v4-1-flash` as the fast one (gpt-oss-120b, llama3-3-70b and kimi-k3-1-pro also support tool calls). One open model in the catalog, qwen3.7-flash, was listed at $0.03165 per million input tokens and $0.13715 per million output at the time of writing. That's per-token billing with zero Anthropic spend, at the cost of a weaker model on hard problems.

## When the $20 subscription is still the better deal

Metered billing loses in three specific situations:

- You code with it for several hours every day. At the enterprise average of $150–$250 a month, a $100 Max plan or $200 Ultra plan costs less than the equivalent tokens, and neither comes with a per-token bill to babysit.
- You also use Claude in the browser or on your phone. On a plan, chat and Claude Code share one pool, so the subscription covers both surfaces. On API billing, your web chats are a separate product with separate costs.
- You need subscription-only features. Claude Code on the Web always uses subscription credentials; environment variable keys and gateway tokens can't override it, and cloud sessions sit in the same category.

Predictability counts too: $20 a month is $20 a month, while metered spend swings from day to day. If you do switch, compare at least a few weeks of Console or gateway spend against the plan price before cancelling anything, because single-day comparisons mislead in both directions.

## Traps and error codes worth knowing first

- No free trial exists. The free plan doesn't include Claude Code, and there's no trial of it either.
- Max's included API credits don't pay for Claude Code. Anthropic's help article says those credits can't be used in Claude Code or the Claude apps.
- A request cut off mid-flight still gets billed if it was already on a successful track. Failed calls aren't charged; interrupted-but-succeeding ones are.
- Prepaid Anthropic credits expire one year after purchase, with no extension and no refund. Auto-reload is available if you want the balance to refill itself. Anthropic accepts cards only, no PayPal or Venmo.
- 401 Unauthorized: the key is wrong, revoked, or fighting a leftover credential in an old settings.json. Copy the key again, remove the extra one, and check `/status`.
- 404 Not Found: the base URL has a typo. For PayPerQ it must be exactly `https://api.ppq.ai`.
- 402 insufficient quota: the key's budget is exhausted, or what's left is too small for the model you picked. Top up or switch to a cheaper model.
- "Login expired, run /login": the environment variables never loaded in that terminal. Open a new shell rather than logging in again, which would put you back on subscription credentials.

## Which one should you pick?

A few sessions a week, or bursty usage, points to pay-per-token, because a week off costs nothing and there are no windows to hit. Coding most days as one person points to Pro at $20 ($17 a month on annual billing), moving to Max only if you keep hitting the five-hour window. All-day autonomous runs point to Ultra at $200, whose verified accounts have no 5-hour limit, or to metered billing with a spend cap if you'd rather pay for exactly what you use. A team sharing one budget can go metered with a separate key and budget per person, or take a Team plan if seat allowances suit it better.

Before paying on either route, confirm the current price on the checkout page, since per-token rates and plan details change. If the metered route fits how you work, 👉 [top up a PayPerQ balance and run Claude Code without a subscription](https://ppq.ai/invite/febae3ed) — balances start at ten cents, and the same balance covers chat and other models if Claude Code turns out to be only part of what you need.
