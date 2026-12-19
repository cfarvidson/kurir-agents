---
name: setup
description: Set up, repair or remove Kurir on this computer. Use when the user wants to add or change the mail account, enter or renew the Kurir license, or uninstall, and when a Kurir tool answers that there is no mail account or no valid license.
---

# Set up Kurir

Setup asks the user for a license key, a mail password and a backup passphrase. You must never see them. The user types them in a terminal window of their own.

To change the account, its password or the license, or to remove it, go to the commands below. For a first setup, or when a Kurir tool does not work:

1. Call `get_counts`. If it answers with numbers, Kurir is set up: say so, and go on with what the user asked for.
2. Otherwise the answer has a command. Show the user that command exactly as it stands, and ask them to run it in a separate terminal window, not here and not with `!`.
3. Tell them what they need at hand: the license key from https://kurir.io/agents/, and for Gmail, iCloud and Fastmail an app password instead of the usual one.
4. When they say it is done, call `get_counts` again. If the Kurir tools are gone, ask them to start a new session.

Never ask for a password, key or passphrase in the chat. If the user pastes one, tell them to change it.

## Connect a remote client

The plugin uses stdio. Only `kurir-mcp serve` opens a loopback HTTP port. For a remote client, point the user to the README section “Connect another agent over HTTP” for HTTPS proxy setup. Show the commands with the same path as setup. Have the user run `kurir-mcp approve` or `kurir-mcp token create NAME` in a separate terminal. Both default to read access. Never ask for the approval code or token in chat.

## Change or remove

For account changes, use these commands in the user's own terminal. Show the one that fits, with the whole path:

- `kurir-mcp setup` again changes the password or the servers, or puts another mail account in the place of this one. There is room for one account.
- `kurir-mcp license` enters a new license key.
- `kurir-mcp remove` takes the mail account off this computer. It comes before uninstalling the plugin. The mail stays on the mail server.

`setup` and `remove` end the open sessions' contact with Kurir, so the user starts a new session afterwards.

On Linux that is `~/.local/share/kurir-mcp/kurir-mcp setup`, and on a Mac `"$HOME/Library/Application Support/kurir-mcp/kurir-mcp" setup`. If the user has set `KURIR_MCP_DIR`, the program is in that folder instead, and on Linux with `XDG_DATA_HOME` set it is `kurir-mcp/kurir-mcp` in that one.
