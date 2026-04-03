# swapper

Switch between multiple Claude Code subscriptions from the terminal.

**macOS only.** Uses Keychain to store and swap OAuth credentials.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/gentry-tran/swapper/main/claude-swap -o ~/.local/bin/claude-swap
chmod +x ~/.local/bin/claude-swap
```

Or clone:

```bash
git clone https://github.com/gentry-tran/swapper.git
ln -sf "$(pwd)/swapper/claude-swap" ~/.local/bin/claude-swap
```

## Setup

Add each Claude account. Use a different browser for each — you need to be logged into that account in that browser.

```bash
claude-swap add work --email alice@company.com --browser Chrome
claude-swap add personal --email alice@gmail.com --browser Safari
claude-swap add side --email alice.alt@gmail.com --browser Firefox
```

Login each one. This opens the Claude OAuth flow in the specified browser:

```bash
claude-swap login work
claude-swap login personal
claude-swap login side
```

## Usage

```bash
claude-swap use work       # switch to work account
claude-swap use personal   # switch to personal
claude-swap which          # show active account
claude-swap list           # show all accounts
```

Switching only affects **new** CLI sessions. Running sessions keep their auth.

## Commands

| Command | Description |
|---------|-------------|
| `add <name> --email <email> [--browser <app>]` | Register an account |
| `remove <name>` | Remove an account |
| `login <name>` | OAuth login via browser + save credentials |
| `use <name>` | Switch to saved credentials |
| `save <name>` | Snapshot current Keychain creds |
| `list` | Show all accounts |
| `which` | Show active account |

## How it works

Claude Code stores OAuth tokens in the macOS Keychain under `Claude Code-credentials`. `claude-swap` saves/restores these entries per account. Credentials are backed up to `~/.claude/.auth-vault/` (chmod 600).

## Browser options

Any macOS app name works: `Safari`, `Chrome`, `"Google Chrome"`, `Firefox`, `"Brave Browser"`, `Arc`, `Dia`, `"Microsoft Edge"`, etc.

## Requirements

- macOS (uses `security` command for Keychain access)
- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code)
- Multiple Claude subscriptions, each logged into a different browser

## License

MIT
