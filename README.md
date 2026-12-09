# LinkedIn Ads by PaidSync.ai for Cursor

Campaign management, B2B targeting, lead gen forms, creatives and budgets for LinkedIn Ads: job title, company and industry targeting, matched audiences, conversion tracking, campaign QA and ROAS reporting, from Cursor.

This plugin connects Cursor to your own LinkedIn Ads account through PaidSync's hosted LinkedIn Ads MCP server, `https://mcp.paidsync.ai/mcp/linkedin-ads`. Every change waits for your approval.

## Install in Cursor

1. Open **Customize** in the Cursor sidebar, search for **LinkedIn Ads by PaidSync.ai** and click **Install**. Until the listing is live, use the setup without the marketplace below.
2. Cursor opens PaidSync's sign-in in your browser. Sign in, or create an account (the free plan needs no card), then connect your LinkedIn Ads account.
3. Ask something like "QA every live LinkedIn campaign against a launch checklist."

**Without the marketplace.** Add the server to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project, then open Cursor Settings, MCP, and sign in when Cursor asks:

```json
{
  "mcpServers": {
    "paidsync-linkedin-ads": {
      "type": "http",
      "url": "https://mcp.paidsync.ai/mcp/linkedin-ads"
    }
  }
}
```

This gives you the LinkedIn Ads tools. The skills, commands, rule and agent below come with the plugin.

## Try asking

```text
QA every live LinkedIn campaign against a launch checklist.
What is my cost per lead by campaign this month?
Build an audience of VP Marketing at 200 to 1000 employee SaaS companies.
Upload my target account list as a company audience.
Which job titles and industries convert best?
```

## What the plugin adds

| Component | What ships |
| --- | --- |
| MCP server | 1: `paidsync-linkedin-ads`, `https://mcp.paidsync.ai/mcp/linkedin-ads` (see `mcp.json`), LinkedIn Ads tools only |
| Skills | 10, listed below |
| Commands | 3: `/linkedin-ads-audit`, `/linkedin-ads-report`, `/linkedin-ads-connect` |
| Agent | 1: `paidsync-linkedin-ads-specialist` |
| Rule | 1: `use-paidsync-linkedin-ads` (pick the account, read before writing, approval for every change) |
| Hooks, scripts, binaries | None |

**Skills:**
- `linkedin-ads`: LinkedIn Ads campaign management
- `linkedin-ads-campaign-qa`: LinkedIn Ads campaign QA
- `linkedin-ads-audit`: LinkedIn Ads audit
- `linkedin-ads-targeting`: LinkedIn Ads B2B targeting
- `linkedin-ads-lead-gen-forms`: LinkedIn lead gen forms
- `linkedin-ads-launch-campaign`: Launch a LinkedIn Ads campaign
- `linkedin-ads-ad-copy`: Write LinkedIn Ads ad copy
- `linkedin-ads-optimize`: Optimize LinkedIn Ads
- `linkedin-ads-reporting`: LinkedIn Ads reporting
- `linkedin-ads-setup`: Connect LinkedIn Ads to Cursor

## Approval model

- Reads come first. Every change to a LinkedIn Ads account is drafted, previewed with a dry run where the tool offers one, and applies only after you say yes.
- Pausing, removing or disabling needs an explicit confirmation for that exact change.
- Cursor also asks before it runs each tool unless you turn on auto-run.
- PaidSync changes campaign settings only. It never moves money or processes payments; billing stays between you and LinkedIn.

## Network and execution surface

- **One network endpoint**: `https://mcp.paidsync.ai/mcp/linkedin-ads`. No local server, no other host.
- **OAuth in the browser, no keys.** You sign in to PaidSync, then connect LinkedIn Ads on LinkedIn's own OAuth screen. No API key or token goes in the plugin, your config or the chat.
- **Nothing runs on your machine.** Skills, commands, the rule and the agent are plain Markdown.

Details: [Security](https://paidsync.ai/security) · [Privacy](https://paidsync.ai/privacy) · [Terms](https://paidsync.ai/terms) · [SECURITY.md](SECURITY.md)

## Links and support

- Product: https://paidsync.ai
- Documentation: https://paidsync.ai/docs
- Support: support@paidsync.ai
- All platforms in one plugin: https://github.com/PaidSync/paidsync-skill

PaidSync is an independent product. It is not affiliated with, endorsed by or sponsored by LinkedIn. LinkedIn Ads is a trademark of its owner, used here only to describe compatibility.

## License

MIT. See [LICENSE](LICENSE).
