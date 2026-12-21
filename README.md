# Weilliptic Claude Code Plugin for Windows

Claude Code plugin that audits AI-assisted code changes on Weilchain. Automatically records every file edit, prompt and commit as a receipt, giving tamper-proof provenance for AI-generated code. This is the Windows build; on macOS use [`claude-code-hooks`](https://github.com/weilliptic-public/claude-code-hooks).

## Setup

### Prerequisites

- Windows 10 or 11, x64
- [Claude Code](https://claude.ai/code) installed
- [Git for Windows](https://git-scm.com/download/win) (Claude Code runs this plugin's hooks in Git Bash)
- Your Weilliptic wallet, exported from the browser extension as `wallet.wc`

The plugin finds the wallet in your **Downloads** folder (`C:\Users\<you>\Downloads\wallet.wc`, or wherever Downloads has been moved, for example into OneDrive). To keep it somewhere else, set `WEILLIPTIC_ACCOUNT_FILE` once in PowerShell and open a new terminal:

```powershell
[Environment]::SetEnvironmentVariable("WEILLIPTIC_ACCOUNT_FILE", "C:\path\to\wallet.wc", "User")
```

### Install

The plugin is listed in the Weilliptic marketplace, next to the macOS and Linux plugins; install the Windows one:

```powershell
claude plugin marketplace add weilliptic-public/claude-plugins-marketplace
claude plugin install weilliptic-receipts-windows@weilliptic-marketplace
```

Or in Claude Code: `/plugin`, then the `weilliptic-marketplace` marketplace, then **weilliptic-receipts-windows**.

**Installed 0.1.0 from this repo's own marketplace (`weilliptic-windows`)?** Move to the Weilliptic marketplace once:

```powershell
claude plugin uninstall weilliptic-receipts@weilliptic-windows
claude plugin marketplace remove weilliptic-windows
```

then install as above.

Restart Claude Code. The first session in a repository installs the git hooks (`post-commit` and `reference-transaction`). The hooks keep their local ledger in `.weilliptic/` in the project; add `.weilliptic/` to the project's `.gitignore`.

### Update

Close Claude Code first (Windows can't replace a running `.exe`), then:

```powershell
claude plugin marketplace update weilliptic-marketplace
claude plugin update weilliptic-receipts-windows@weilliptic-marketplace
```

### Remove

```powershell
claude plugin uninstall weilliptic-receipts-windows@weilliptic-marketplace
```

## What it does

| Hook | Trigger | Purpose |
|---|---|---|
| `pretooluse-hook.exe` | Every Write/Edit/Update/MultiEdit/Bash/PowerShell/MCP tool use (pre) | Checks token balance / audit quota before allowing the tool |
| `audit-hook.exe` | Every Write/Edit/Update/MultiEdit/Bash/PowerShell/MCP tool use (post) | Records each file edit as a blockchain receipt and debits tokens |
| `user-prompt-submit-hook.exe` | Prompt submitted | Records the prompt for the turn's receipts |
| `stop-hook.exe` | End of turn | Debits the turn's LLM calls and links the prompt to its receipts |
| `session-start-hook.exe` | Session start | Installs the git hooks in the project |
| `session-end-hook.exe` | Session end | Session cleanup |
| `git-commit-hook.exe` | Git post-commit | Persists the receipt ledger on commit |
| `git-ref-hook.exe` | Git reference-transaction | Records which commit this `git commit` made, for post-commit |

`bin\SHA256SUMS.txt` lists the SHA-256 of every `.exe`.

## View Receipts

[Codensics](https://codensics.weilliptic.ai) lets you load any GitHub repository and view the audit receipts for each commit: who changed what, when, and with which AI session.

## License

MIT
