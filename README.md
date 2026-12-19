# Kurir for agents

Claude Code or Codex as your mail client. Ask for your Imbox, screen new senders, and have replies drafted, on the mail account you already have. Kurir asks you itself before it sends a mail, rejects a sender, or deletes an event, a contact or a collection.

You need a license from https://kurir.io/agents/ and a mail account with IMAP. It runs on:

- macOS on Apple silicon.
- Linux on x86_64 with glibc 2.30 or later (Ubuntu 20.04, Debian 11, Fedora 31, RHEL 9, or newer) and a keyring: GNOME Keyring, KWallet 5.97 or later, or KeePassXC 2.5 or later. The KWallet in Ubuntu 22.04, Debian 11 and older systems does not work, and neither does the KeePassXC in Ubuntu 20.04. In KeePassXC, turn on **Secret Service Integration** in the settings. Then make a new group for Kurir, and expose only that group in the settings of your database. KeePassXC selects the whole database unless you choose a group, and every program you run could then ask for all your passwords.

## Install

Claude Code:

```
claude plugin marketplace add cfarvidson/kurir-agents
claude plugin install kurir@kurir
```

Codex:

```
codex plugin marketplace add cfarvidson/kurir-agents
codex plugin add kurir@kurir
```

Start a new session and write "Set up Kurir". It answers with a command to run in a terminal window of your own, where you enter the license key and sign in to your mail account. The password goes to your computer's keychain, not through the agent. With an address on a domain of your own, setup also asks for the IMAP and SMTP servers, even when Google Workspace, iCloud or Fastmail has your mail.

## Try

- "Show my Imbox"
- "Go through my Screener"
- "Give me a mail briefing"
- "Work through Reply Later"

## Connect another agent over HTTP

The plugin uses stdin and stdout by default and opens no network port. For an agent that connects by URL, complete setup first. On the computer with the mail account, run the following in a terminal of your own. Use the same path to the program as for setup. On Linux it is `~/.local/share/kurir-mcp/kurir-mcp`, on a Mac `"$HOME/Library/Application Support/kurir-mcp/kurir-mcp"`.

```sh
kurir-mcp serve
```

Leave it running. It prints `http://127.0.0.1:8790/mcp`. Use `--port 8791` if that port is taken. Give the URL to a Streamable HTTP client on this computer. Stop the listener with Ctrl-C. Local plugin sessions keep working.

For a **different computer**, put a trusted HTTPS reverse proxy on the server. Forward the whole origin, including `/.well-known/`, `/oauth/` and `/mcp`, to `http://127.0.0.1:8790`. Preserve the Authorization header. Restrict access to your private network if possible. Start Kurir with the exact address clients will use, for example

```sh
kurir-mcp serve --url https://mail.example.org/mcp
```

This sets the address for OAuth discovery. The listener stays on loopback. The proxy supplies TLS.

### Choose access for each client

| Level | What it allows |
|---|---|
| `read` (default) | Read and search mail, drafts, collections, calendars and contacts available to Kurir |
| `draft` | Read, upload attachments, save and delete drafts across devices |
| `send` | All of the above plus sending mail |
| `full` | All tools, including sorting mail, screening senders and editing calendars, contacts and collections |

For **OAuth**, give the client just the URL. Check the client name and return address on Kurir's sign-in page. In a second terminal on the server, run `kurir-mcp approve` for read access or `kurir-mcp approve draft` to allow drafts too. Enter the printed code on the page. It works once for ten minutes. A new code replaces the previous one. The client can renew its one-hour access token automatically.

For a **manual token**, run `kurir-mcp token create laptop read`. Save the token when it appears. Supply it in the client's `Authorization: Bearer <token>` header. Keep codes and tokens out of chats, logs and shared configuration.

```sh
kurir-mcp token list
kurir-mcp token revoke laptop
```

Both methods appear in the list. Revoke by name or by the ID in the first column if names repeat. This stops further calls and OAuth renewals. Stopping the server leaves grants in place for the next start. To change access, revoke and reconnect.

Only give `send` or `full` to clients you trust. Sending requires a client that supports MCP confirmation requests. The client supplies the answer, so a client can answer for you. The levels apply to this HTTP service only. A program running as your local user can still use the plugin directly.

For a private Tailscale network, replace the example name with your server's full tailnet DNS name. Run the first command as the account owner. In another terminal, run the second with permission to manage Tailscale. The HTTPS address stays inside your tailnet. Use a trusted, single-user host so another user cannot take the local port while Kurir is stopped.

```sh
kurir-mcp serve --url https://mail.example.ts.net/mcp
tailscale serve --bg --https=443 http://127.0.0.1:8790
```

Tailscale remembers its proxy across restarts. Keep the Kurir process running separately. To withdraw this HTTPS endpoint, use `tailscale serve --https=443 off`.

## Update

Kurir has no built-in updater. Claude Code leaves automatic updates off by default for third-party marketplaces. You can enable them for Kurir under `/plugin` → Marketplaces. A plugin download alone does not restart a running HTTP server.

If you run `serve`, stop it before updating. Run these commands on the computer that hosts Kurir.

Claude Code:

```
claude plugin marketplace update kurir
claude plugin update kurir@kurir
```

Codex:

```
codex plugin marketplace upgrade kurir
```

Then start new sessions. The first one with the new version takes over from the old one, and sessions that were open before lose Kurir until you start them again. Your account, settings and HTTP grants stay. Check `kurir-mcp --version` using the setup path, then restart `serve` with the same options. The first new plugin session refreshes that path.

## Good to know

The mail the agent reads goes to the AI service it runs on. Kurir's questions stop what a mail talks the agent into. They do not stop an agent that you let run any command on your computer: it can start Kurir by itself and answer the questions, and on Linux it can read your mail password from the keyring, which is open to every program you run. Keep the agent's permission prompts on.

## Remove

First take the mail account off this computer:

```
~/.local/share/kurir-mcp/kurir-mcp remove                                # Linux
"$HOME/Library/Application Support/kurir-mcp/kurir-mcp" remove           # Mac
```

Then uninstall the plugin:

```
claude plugin uninstall kurir@kurir
codex plugin remove kurir@kurir
```

If you uninstalled the plugin first, your account is still on this computer. Run the first command anyway: it can go on working for a while after the plugin is uninstalled. If it is gone, install the plugin again, start a session so that it makes the command again, and then do both steps in order.

If you have set `KURIR_MCP_DIR`, the program is in that folder instead. On Linux with `XDG_DATA_HOME` set, it is `kurir-mcp/kurir-mcp` in that one.

## License

[LICENSE](LICENSE) says what you may do with Kurir for agents. The libraries in it have [licenses of their own](kurir/THIRD-PARTY-LICENSES.txt).
