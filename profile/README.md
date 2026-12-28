<div align="center">

<a href="https://pocketalert.app">
  <img src="logo.svg" alt="Pocket Alert" width="96">
</a>

# Pocket Alert

**Push notifications to your phone from anything that can make an HTTP request.**

Deploys, cron jobs, backups, monitoring, AI agents: one API call and it's on your phone. Your code can also ask a question and wait until you tap Approve or Deny.

[Website](https://pocketalert.app) · [Docs](https://info.pocketalert.app) · [iOS](https://apps.apple.com/us/app/pocket-alert/id6446805143) · [Android](https://play.google.com/store/apps/details?id=com.pocketalert.app) · [Chrome extension](https://info.pocketalert.app/browser-extension)

</div>

---

## Quick start

1. Install the app ([iOS](https://apps.apple.com/us/app/pocket-alert/id6446805143), [Android](https://play.google.com/store/apps/details?id=com.pocketalert.app)) and sign in.
2. Create an API key at [pocketalert.app/account/apikeys](https://pocketalert.app/account/apikeys).
3. Send your first push:

```bash
curl https://api.pocketalert.app/v1/messages \
  -H "Token: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "Deploy finished", "message": "v1.4.2 is live"}'
```

The free plan includes 50 messages a day and one device. See [pricing](https://pocketalert.app/pricing).

## SDKs

| Language | Install | Requires |
|---|---|---|
| [**Node.js and TypeScript**](https://github.com/PocketAlert/pocketalert-node) | `npm install pocketalert` | Node.js 20+ |
| [**Python**](https://github.com/PocketAlert/pocketalert-python) | `pip install pocketalert` | Python 3.10+ |
| [**Go**](https://github.com/PocketAlert/pocketalert-go) | `go get github.com/PocketAlert/pocketalert-go` | Go 1.22+ |
| [**PHP**](https://github.com/PocketAlert/pocketalert-php) | `composer require pocketalert/pocketalert-php` | PHP 8.1+ |
| [**Laravel**](https://github.com/PocketAlert/laravel-client) | `composer require pocketalert/laravel-client` | Laravel 12+, PHP 8.2+ |
| [**.NET**](https://github.com/PocketAlert/pocketalert-dotnet) | `dotnet add package PocketAlert` | .NET 8+ or .NET Framework 4.6.2+ |
| [**Ruby**](https://github.com/PocketAlert/pocketalert-ruby) | `bundle add pocketalert` | Ruby 3.2+ |
| [**Rust**](https://github.com/PocketAlert/pocketalert-rust) | `cargo add pocketalert` | Rust 1.85+ |

Every SDK reads the key from `POCKETALERT_API_KEY`. This is how a Node.js script asks before it deploys:

```ts
import PocketAlert from 'pocketalert';

const client = new PocketAlert();

const { answer } = await client.ask({
  question: 'Deploy v1.4.2 to production?',
  details: '14 commits, migrations included',
  timeout: 900, // seconds
  default_answer: 'deny',
});

if (answer?.option === 'approve') {
  console.log('deploying');
}
```

Examples for each language: [pocketalert.app/sdks](https://pocketalert.app/sdks). Another language? Use the [REST API](https://info.pocketalert.app/getting-started) or the [OpenAPI file](https://pocketalert.app/openapi.json).

## Tools

| Repo | What it does | Get it |
|---|---|---|
| [**cli**](https://github.com/PocketAlert/cli) | Send from the terminal, get a push when a long job ends, watch logs, approve coding agents | `brew install pocketalert/tap/pocketalert` |
| [**notification-action**](https://github.com/PocketAlert/notification-action) | Send a push from a GitHub Actions workflow | `uses: PocketAlert/notification-action@v1.0.0` |
| [**CardputerZeroApp**](https://github.com/PocketAlert/CardputerZeroApp) | Read, send and manage alerts on the M5Stack CardputerZero | [CardputerZero app store](https://cardputer.cc/#/apps/PA01) |
| [**homebrew-tap**](https://github.com/PocketAlert/homebrew-tap) | Homebrew formulae for the CLI | `brew tap pocketalert/tap` |

<details>
<summary><b>CLI</b></summary>

```bash
pocketalert auth                                   # paste your API key once
pocketalert send "Backup" "Nightly backup done"
pocketalert exec -- make release                   # push with exit code, duration and last output lines
tail -f /var/log/app.log | pocketalert watch       # bursts arrive as one push

# Wait for Approve or Deny on the phone
if pocketalert ask "Deploy v1.4.2 to production?"; then ./deploy.sh; fi
```

[CLI docs](https://info.pocketalert.app/cli)

</details>

<details>
<summary><b>GitHub Actions</b></summary>

```yaml
- name: Notify on failure
  if: failure()
  uses: PocketAlert/notification-action@v1.0.0
  with:
    token: ${{ secrets.POCKET_ALERT_TOKEN }}
    title: "Deploy failed"
    message: "${{ github.repository }}@${{ github.sha }}"
```

</details>

## AI agents

Approve what a coding agent wants to run from your phone. This command adds the hooks to Claude Code:

```bash
pocketalert hooks install
```

Or connect the MCP server, and the agent can send you pushes and ask questions as tool calls:

```bash
claude mcp add --transport http pocketalert https://mcp.pocketalert.app/mcp
```

Setup for other agents: [pocketalert.app/agents](https://pocketalert.app/agents). Docs: [approvals](https://info.pocketalert.app/features/ai-approvals), [MCP server](https://info.pocketalert.app/mcp).

## What you get

- **Approvals.** Send a question with buttons and get the answer back in the same call.
- **Alert levels.** Levels run from `silent` to `critical`, and critical alerts get through Do Not Disturb.
- **Action buttons.** Open a URL, call a webhook or copy text right from the notification.
- **Scheduled delivery.** Send at a set time or after a delay, and cancel any time.
- **Webhooks.** Give any service a [webhook URL](https://pocketalert.app/webhooks) and get its events as pushes.
- **Forms.** Publish a [form](https://pocketalert.app/forms) and get each submission on your phone.
- **Several devices.** Send to one device or to all of them.

Images, the critical level and more than one device need a [paid plan](https://pocketalert.app/pricing).

---

<div align="center">

**[Create a free account](https://pocketalert.app/signup)**

<sub>Questions or ideas? Open an issue in any repo.</sub>

</div>
