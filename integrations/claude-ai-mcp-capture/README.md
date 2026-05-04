# Claude.ai MCP Capture

> Use Claude.ai's native MCP connector for ambient capture and recall against your Open Brain. The thought lands in OB1 from wherever the conversation formed.

## What It Does

Adds Claude.ai (web) as an ambient input/output surface for your Open Brain. Once the connector is wired up, the four core OB1 tools — `capture_thought`, `search_thoughts`, `list_thoughts`, `thought_stats` — are available in any Claude.ai conversation. Mid-discussion, ask Claude to capture an insight, recall a prior decision, or summarize what's in your brain.

The gap this addresses: deliberate capture (terminal, dashboard, slash command) loses the *aha moments that sit on top of the work, not inside it* — the thoughts that surface mid-review, mid-call, mid-video. By the time you're back at a structured capture surface, they're gone. Claude.ai is already where many of those conversations happen — this recipe makes capture frictionless from there.

This is a **configuration recipe**, not a code change. Zero new server code. Zero new dependencies. Works against OB1's existing `?key=` auth surface today.

## Prerequisites

- A working Open Brain setup ([Getting Started](../../docs/01-getting-started.md)) — you need the MCP server deployed and your `MCP_ACCESS_KEY`
- A **Claude.ai** account on **Pro**, **Team**, or **Enterprise** (custom MCP connectors are not available on the Free tier)
- Your OB1 MCP Edge Function URL: `https://<your-project-ref>.supabase.co/functions/v1/open-brain-mcp`

## Cost

No additional cost. The connector reuses your existing Open Brain infrastructure (Supabase + OpenRouter). Claude.ai's MCP connector is included in Pro/Team/Enterprise plans at no extra charge.

---

## Credential Tracker

Copy this block into a text editor and fill it in as you go.

```text
CLAUDE.AI MCP CAPTURE -- CREDENTIAL TRACKER
--------------------------------------

FROM YOUR OPEN BRAIN SETUP
  Supabase project ref:   ____________
  MCP_ACCESS_KEY:         ____________

CONSTRUCTED CONNECTOR URL
  Full URL:               https://____________.supabase.co/functions/v1/open-brain-mcp/?key=____________

--------------------------------------
```

---

## Step 1: Construct Your Connector URL

Take your Supabase project ref and `MCP_ACCESS_KEY` and assemble the URL:

```text
https://<project-ref>.supabase.co/functions/v1/open-brain-mcp/?key=<MCP_ACCESS_KEY>
```

The `?key=` query parameter is how OB1's MCP server today accepts authentication (see `server/index.ts`). Save this full URL — you'll paste it once into Claude.ai.

> **Security note:** the access key sits in the URL. For personal-use Claude.ai connectors this is acceptable — connector configs are scoped to your account and aren't visible in browser history. If you'd prefer Bearer-token OAuth, follow the upstream PR adding OAuth 2.1 + a Cloudflare Worker proxy; once that lands you can migrate the connector to the OAuth flow for stronger key handling, especially relevant for Claude Desktop where URLs sit in local config files.

---

## Step 2: Add the Connector in Claude.ai

1. Open [claude.ai](https://claude.ai) and sign in
2. Click your profile picture → **Settings**
3. Open the **Connectors** section (location varies by plan — may be under **Capabilities** or **Tools**)
4. Click **Add custom connector**
5. Name it: **Open Brain** (or whatever you'll recognize in a tool list)
6. Paste your full URL from Step 1
7. Click **Save** / **Connect**

Claude.ai performs an MCP `initialize` handshake and discovers your tools. Within a few seconds the connector should show **four tools** available:

- `capture_thought`
- `search_thoughts`
- `list_thoughts`
- `thought_stats`

If the count is wrong or no tools appear, see [Troubleshooting](#troubleshooting) below.

---

## Step 3: Test It

Start a new Claude.ai chat. Ask Claude to capture something:

> "Capture this thought: my Q3 strategy memo's strongest argument is that we don't need to grow headcount to grow revenue if we ship the agent infrastructure first."

Claude calls `capture_thought` and replies with the captured `type` + `topics`. You should see something like:

```text
Captured as observation — strategy, agents
```

Confirm by asking in the same chat:

> "List my last three captured thoughts."

That should call `list_thoughts` and surface the new one. You can also verify by opening Supabase dashboard → Table Editor → `thoughts` for the new row.

---

## Expected Outcome

Mid-conversation capture and recall, available from any Claude.ai chat:

- **"Capture this insight..."** — lands in your `thoughts` table with embedding + metadata
- **"What did I think about <X>?"** — semantic recall via `search_thoughts`
- **"What have I been thinking about lately?"** — recent log via `list_thoughts`
- **"What's in my brain?"** — top-level stats via `thought_stats`

Connector configuration is account-level, so the same surface is available in:

- Any new Claude.ai chat
- Any existing chat (after the connector is enabled)
- Claude mobile and desktop apps signed into the same account

---

## Troubleshooting

**No tools appear after adding the connector**

Verify the URL is exactly: `https://<project-ref>.supabase.co/functions/v1/open-brain-mcp/?key=<MCP_ACCESS_KEY>`. Note the **trailing slash before `?`** — Supabase Edge Functions resolve the path more reliably with it present.

**"Connection failed" or "Could not initialize"**

Test the URL manually:

```bash
curl -X POST "https://<project-ref>.supabase.co/functions/v1/open-brain-mcp/?key=<MCP_ACCESS_KEY>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
```

A working server returns a JSON-RPC response with `serverInfo`. If you get HTML, a 401, or a CORS error, the URL or key is wrong — re-check both against your Supabase deployment.

**Connector is added but Claude doesn't call the tools**

Claude won't always volunteer connector tools without a direct cue, especially if its built-in capabilities seem sufficient. Be explicit:

- *"Use the Open Brain connector to capture..."*
- *"Search my Open Brain for thoughts about..."*

After a few uses Claude learns the pattern within a session and starts calling the tools more proactively.

**"Authentication required" or 401 errors**

Your `MCP_ACCESS_KEY` may be wrong or has been rotated. Re-check the value:

```bash
supabase secrets list
```

If you rotated it, update the URL in Claude.ai's connector settings to match.

**Free-tier Claude.ai account**

Custom MCP connectors are gated behind paid plans (Pro, Team, or Enterprise as of 2026). If you don't see a "Connectors" section in Settings, your plan likely doesn't include them — upgrade or use Claude Desktop instead (which supports MCP on all tiers).

---

## Tool Surface Area

This integration exposes **4 tools** to Claude.ai's context. See the [MCP Tool Audit & Optimization Guide](../../docs/05-tool-audit.md) for managing total tool count as your Open Brain grows across multiple integrations.

---

## What You Just Built

Ambient capture and recall in Claude.ai. The thoughts that surface mid-conversation no longer require an app-switch back to a dedicated capture interface — they go directly into the same brain that any other AI tool you connect (Claude Desktop, Cursor, Claude Code) reads from. **One brain, multiple front-doors.**

This recipe works today against OB1's existing `?key=` auth surface — no server changes required. When the upstream OAuth + Cloudflare Worker PR lands, you can optionally migrate this connector to Bearer-token auth for stronger key handling.

---

*Community contribution by [@yuens1002](https://github.com/yuens1002) — part of the [Open Brain project](https://github.com/NateBJones-Projects/OB1).*