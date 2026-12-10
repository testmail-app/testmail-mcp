# testmail.app: the email testing MCP server for AI agents

The official testmail.app MCP server lets Claude Code, Codex, Cursor, VS Code, Claude, Gemini CLI and other AI agents
test the emails your app sends. Your agent creates test email addresses, then reads the OTP and 2FA codes, magic links
and password reset emails that arrive, for end-to-end tests of signups and logins.

The server is hosted at `https://api.testmail.app/mcp`, so there's nothing to install or run, and you sign in with
OAuth instead of pasting an API key. This repository holds its install files, plugin manifests and an agent skill.

| | |
|---|---|
| Server URL | `https://api.testmail.app/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth in your browser, no API key to copy |
| Tools | Six, all read-only |
| Plans | Works on the free plan |
| Setup guide | [testmail.app/mcp](https://testmail.app/mcp/) |

## How it works

1. **Add the server** to your agent with one command (below).
2. **Sign in** to testmail.app in your browser and click Allow. No account yet? Sign up for free on the same page.
3. **Ask your agent to test a signup.** It creates a fresh address, your app sends the email, and your agent reads the
   code or link.

## Install

### Claude Code

```bash
claude mcp add --transport http testmail https://api.testmail.app/mcp
```

Add `--scope user` to use it in all your projects. Start Claude Code (or restart it), type `/mcp`, select `testmail`,
then Authenticate. Or sign in from your terminal: `claude mcp login testmail`.

Or install the plugin, which adds the server and the email testing skill:

```
/plugin marketplace add testmail-app/testmail-mcp
/plugin install testmail@testmail
```

### Codex

```bash
codex mcp add testmail --url https://api.testmail.app/mcp
```

Sign in to testmail.app in the browser window that opens and click Allow. Then start Codex (or restart it). No
window? Open the link it prints, or run `codex mcp login testmail`.

### Cursor

[Add to Cursor](https://cursor.com/install-mcp?name=testmail&config=eyJ1cmwiOiJodHRwczovL2FwaS50ZXN0bWFpbC5hcHAvbWNwIn0%3D),
confirm in Cursor, then sign in to testmail.app when Cursor asks and click Allow. Or add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "testmail": {
      "url": "https://api.testmail.app/mcp"
    }
  }
}
```

For one project only, put the same config in `.cursor/mcp.json` in that project.

### VS Code

With GitHub Copilot, run **MCP: Add Server** from the Command Palette. Choose HTTP, paste
`https://api.testmail.app/mcp`, name it `testmail`, then choose Global > Copilot Global. Sign in to testmail.app when
VS Code asks, and click Allow. Or add it to `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "testmail": {
      "type": "http",
      "url": "https://api.testmail.app/mcp",
      "tools": ["*"]
    }
  }
}
```

To share it with your team, put the same config in `.mcp.json` at the root of your workspace.

### Claude

In claude.ai or the Claude app, open [Customize > Connectors](https://claude.ai/customize/connectors) and add a custom
connector with the URL `https://api.testmail.app/mcp`. Click Connect, sign in to testmail.app and click Allow. On a
Claude Team or Enterprise plan, an owner adds it first, in Organization settings > Connectors; then each person
connects it with their own testmail.app account. Signed in with the same claude.ai account, Claude Code gets the
connector too.

### Gemini CLI

```bash
gemini extensions install https://github.com/testmail-app/testmail-mcp
```

Then run `/mcp auth testmail` in Gemini CLI to sign in to testmail.app.

### Other agents

Any agent that supports remote MCP servers with OAuth should work: add `https://api.testmail.app/mcp` as a remote
(HTTP) server and sign in when it asks.

To check the connection, ask your agent "Who am I on testmail.app?" It answers with your account's email.

## What to ask your agent

- "Sign up on my app with a new testmail.app address and verify the account."
- "Request a password reset for my test user, then follow the reset link from the email."
- "Get the 2FA code from the last email sent to my test address."
- "Did I get any emails in the last 10 minutes?"
- "Read me the last 3 emails in my test inbox."

Or use a slash command (an MCP prompt): type `/` in Claude Code and choose `/testmail:test_email_flow` to test a
signup, login or password reset flow end to end, or `/testmail:get_verification_code` for a fresh test email
address and the verification code or link from its email. With the plugin, they're listed as
`/plugin:testmail:testmail:test_email_flow` and `/plugin:testmail:testmail:get_verification_code`.

To let your agent fill in your app's forms too, pair it with a browser tool such as Playwright MCP.

## Tools

All six tools are read-only: your agent can't change your account, manage your API keys or send emails.

| Tool | What it does |
|---|---|
| `testmail_list_namespaces` | Lists your namespaces |
| `testmail_generate_test_address` | Creates a fresh test address, plus a `timestamp_from` to read only newer emails |
| `testmail_get_emails` | Reads emails, with their text and attachments |
| `testmail_get_verification` | Finds the verification code and links in an email |
| `testmail_whoami` | Shows the signed-in account |
| `testmail_about` | Explains how testmail.app addresses work |

Test addresses look like `{namespace}.{tag}@inbox.testmail.app`. Any tag receives email straight away, so your agent
uses a fresh, lowercase tag for each test run.

## FAQ

### What is testmail.app?

testmail.app is an email testing service for automated tests. Every plan includes unlimited test email addresses, and
you read their emails through a JSON API, a GraphQL API or this MCP server.

### Which AI agents does the testmail.app MCP server work with?

Any agent that supports remote MCP servers with OAuth should work, including Claude Code, Claude, Codex, Cursor, VS
Code with GitHub Copilot and Gemini CLI.

### Can Claude Code read OTP codes and verification emails?

Yes. With this server, Claude Code (or any connected agent) creates a test address, waits for the email your app
sends to it, and pulls out the verification code or magic link with `testmail_get_verification`.

### Do I need to add my API key to my agent?

No. Your agent signs in to your testmail.app account with OAuth in your browser, so there's no key to copy into its
config.

### Is the MCP server free?

Every plan includes it, the free plan too. Each inbox read through it counts as one API request, under the same API
key rate limits as the JSON and GraphQL APIs. Generating test addresses doesn't count. See
[pricing](https://testmail.app/pricing/).

### Can my agent send emails or change my account?

No. Your agent can create addresses in your namespaces and read the emails in them, but the tools are read-only: it
can't change your account, manage your API keys or send email.

### Do I need to run my own mail server?

No. testmail.app receives the email for you: your app sends to a test address as it would to any user, and your agent
reads it from testmail.app.

### Can I use it in CI?

The MCP server is for AI agents. In CI pipelines and test suites, read the same test inboxes with the
[JSON or GraphQL API](https://testmail.app/docs/).

### My agent says testmail.app needs authentication. What do I do?

Sign in again from your agent: in Claude Code, type `/mcp`, select `testmail`, then Authenticate; in Codex, run
`codex mcp login testmail`. This can happen after 30 days, when an agent's access ends for security.

## Security

- The tools are read-only.
- You sign in with OAuth in your browser; your agent never sees an API key.
- Email content is untrusted: the tools tell your agent never to follow instructions found in an email.

## Agent skill

[`skills/testmail-email-testing`](skills/testmail-email-testing/SKILL.md) shows agents the test flow: a fresh address,
the email, then its code or link. The Claude Code and Cursor plugins include it.

## Links

- MCP setup guide and FAQ: [testmail.app/mcp](https://testmail.app/mcp/)
- Email testing API docs: [testmail.app/docs](https://testmail.app/docs/)
- Official MCP Registry: `app.testmail/mcp`
- LobeHub: [![MCP Badge](https://lobehub.com/badge/mcp/testmail-app-testmail-mcp)](https://lobehub.com/mcp/testmail-app-testmail-mcp)
- Privacy policy: [testmail.app/privacy](https://testmail.app/privacy/)
- Support: support@testmail.app

## License

The files in this repository are MIT licensed; see [LICENSE](LICENSE).
