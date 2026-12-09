<p align="center">
  <img src="assets/banner.png" alt="PDF Password Remover — remove passwords from PDF files on macOS" width="900">
</p>

# PDF Password Remover

Batch-remove password protection from PDF files on macOS. Includes a **Finder service** (right-click menu) and a command-line tool for automation.

Passwords are stored in the **macOS Keychain** — encrypted by the system, never written to disk or committed to git.

## Features

- Unlock all PDFs in a folder in one run
- **Recursive** or **current-folder-only** mode
- Try **multiple passwords** from Keychain (useful when files use different passwords)
- If none of those match, **ask for the password** (Terminal prompt, or a dialog from Finder) and optionally save it to Keychain
- Finder service **Unlock PDF**: right-click a PDF or folder → Services → Unlock PDF
- Safe defaults: writes `*-unlocked.pdf` copies; optional in-place replace with backup

## Requirements

- macOS 12 or later
- [Homebrew](https://brew.sh) (install script uses it for [qpdf](https://github.com/qpdf/qpdf))

## Installation

```bash
git clone https://github.com/mortolian/pdf-password-remover.git
cd pdf-password-remover
chmod +x install.sh
./install.sh
```

The installer will:

1. Install `qpdf` via Homebrew (if needed)
2. Install CLI tools to `~/.local/bin`: `pdf-unlock`, `pdf-password`, `pdf-unlock-finder`, `pdf-unlock-service`
3. Copy the **Unlock PDF** Finder service (`UnlockPDF.workflow`) to `~/Library/Services`
4. Remove any legacy Quick Actions from earlier installs

If `~/.local/bin` is not on your `PATH`, add to `~/.zshrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Enable the service if needed: **System Settings → Privacy & Security → Extensions → Finder** (if prompted).

## Quick start

### 1. Store your password(s) in Keychain

```bash
pdf-password add          # name: default
pdf-password add work     # optional second password
pdf-password list         # shows names only, never the passwords
pdf-password trust        # allow Finder/Automator to read Keychain entries
pdf-password test         # verify Keychain access works
```

macOS may prompt once to allow Terminal (or the Finder service) to access the Keychain.

### 2. Unlock PDFs

**Command line — current folder only:**

```bash
pdf-unlock ~/Documents/invoices
```

**Include all subfolders:**

```bash
pdf-unlock -r ~/Documents/invoices
```

**Replace originals** (creates `.bak` backup first):

```bash
pdf-unlock --in-place ~/Documents/invoices
```

**Write unlocked files to another folder:**

```bash
pdf-unlock --output ~/Desktop/unlocked ~/Documents/invoices
```

**Dry run** (see what would happen):

```bash
pdf-unlock -n -r ~/Documents/invoices
```

### If the saved password does not match

`pdf-unlock` asks you to type the password. From Finder, a dialog asks instead. You get three tries per file. Leave the prompt empty to skip that file.

If the password works, the rest of that run reuses it, and you can save it in Keychain under a name you choose (default: `extra`). The tool does not guess passwords.

Scripts and cron jobs should pass `--no-prompt` so they fail instead of waiting for input:

```bash
pdf-unlock --no-prompt -r -q ~/Inbox/PDFs
```

### Use in Finder

After `./install.sh`, one Finder service is installed: **Unlock PDF**

| Right-click on | Menu item |
|----------------|-----------|
| A **PDF file** or **folder** | **Unlock PDF** |

Look under **Services** (hold **⌥ Option** while right-clicking if needed).

When you select a **folder**, a dialog asks whether to process that folder only or include subfolders.

### If the menu item is missing (macOS 26 Tahoe)

**System Settings → Keyboard → Keyboard Shortcuts → Services → Files and Folders**

Turn on **Unlock PDF**, then restart Finder:

```bash
killall Finder
```

### If you see "not configured correctly" or it fails silently

Run these in Terminal:

```bash
pdf-password trust
pdf-password test
./install.sh
```

Then check the log after trying again in Finder:

```bash
tail -20 ~/Library/Logs/pdf-password-remover.log
```

## Where passwords are stored

| Location | Used? | Why |
|----------|-------|-----|
| **macOS Keychain** | Yes | Encrypted, OS-managed, supports multiple labels; best practice on Mac |
| `.env` / config files | No | Risk of accidental git commit |
| Command-line arguments | No | Visible in shell history and process list |
| This git repo | No | Never store secrets in version control |

Keychain service name: `pdf-password-remover`. Account name is the label you choose (`default`, `work`, etc.).

## Output behavior

| Mode | Result |
|------|--------|
| Default | `report.pdf` → `report-unlocked.pdf` |
| `--in-place` | Replaces `report.pdf`; backup at `report.pdf.bak` |
| `--output DIR` | Writes unlocked files under `DIR` |

Non-encrypted PDFs are skipped. Files already named `*-unlocked.pdf` are ignored.

## CLI reference

### `pdf-unlock`

```text
pdf-unlock [options] <path> [<path>...]

  -r, --recursive     Process subfolders recursively
  -i, --in-place      Replace original files (creates .bak backup first)
  -o, --output DIR    Write unlocked PDFs to DIR
  -n, --dry-run       Show what would be processed without changing files
  -q, --quiet         Only print errors and summary
      --no-prompt     Never ask for a password (for scripts)
  -h, --help          Show help
```

Each path can be a folder or a single `.pdf` file.

### `pdf-password`

```text
pdf-password add [name]   Store a password (default name: default)
pdf-password list         List stored password names
pdf-password remove <name>
pdf-password trust        Allow Finder/Automator Keychain access
pdf-password test         Verify Keychain access works
```

`pdf-unlock-finder` and `pdf-unlock-service` are used by the Finder service; you normally do not run them yourself.

## Automation

Use `pdf-unlock` in shell scripts, cron, or [launchd](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BFAutomationConcepts/Articles/BFDispatchQueues.html) jobs:

```bash
#!/bin/zsh
export PATH="$HOME/.local/bin:$PATH"
pdf-unlock --no-prompt -r -q /Users/you/Inbox/PDFs
```

`-q` prints only errors and the summary.

## Uninstall

```bash
./uninstall.sh
```

Removes CLI tools and the Finder service (including legacy Quick Action names). Keychain entries remain until you remove them:

```bash
pdf-password remove default
```

## Project layout

```
pdf-password-remover/
├── assets/
│   └── banner.png              # README banner image
├── bin/
│   ├── pdf-unlock              # Main batch unlock CLI
│   ├── pdf-password            # Keychain password management
│   ├── pdf-unlock-finder       # Finder helper (dialogs / folder mode)
│   ├── pdf-unlock-service      # Finder service entry wrapper + logging
│   └── lib/
│       └── keychain.sh         # Shared Keychain helpers
├── quick-action/
│   └── UnlockPDF.workflow      # Finder service (menu: Unlock PDF)
├── install.sh
├── uninstall.sh
├── README.md
├── SECURITY.md
└── LICENSE
```

Legacy workflow folders may still exist under `quick-action/` for older installs; `./install.sh` removes them from `~/Library/Services` and installs only `UnlockPDF.workflow`.

## Security

See [SECURITY.md](SECURITY.md). Use only on PDFs you own or are authorized to decrypt.

## License

[MIT](LICENSE)
