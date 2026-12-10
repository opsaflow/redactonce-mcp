# RedactOnce MCP server

A local [MCP](https://modelcontextprotocol.io) server that lets your AI agent
redact PDFs on your own computer. It works with Claude Desktop, Claude Code,
Cursor and other MCP clients that can start a local server.

Your agent passes file paths and gets back categories, counts, page numbers and
random IDs. It never receives the document's text, the file contents or the
values you redact. Redacted copies are saved next to the originals, read back
and checked first, with the same engine as the [RedactOnce](https://redactonce.com)
web app.

This repository holds the release files and their documentation. The source
code isn't public.

**Full documentation: [redactonce.com/mcp](https://redactonce.com/mcp)**

## Privacy model

- **Your PDFs stay on your computer.** The server reads and redacts them where
  they are. They are never uploaded, to RedactOnce or to the AI model.
- **What the agent sees:** the file paths you give it (and the names of the PDFs
  in a folder you give it), categories, counts, page numbers, random finding
  and list-value IDs, list names and how many values they hold, the check
  result, installed OCR language codes, missing OCR language names, your page
  balance and fixed error codes.
- **What it never sees:** the document's text or file contents, the values in
  your lists, the values found by detection (masked or not), and the sign-in
  code or access token.
- **What reaches RedactOnce:** your sign-in, the number of pages and files in
  each export and a random key that stops retries charging twice, plus normal
  connection details such as your IP address. No documents, paths, file names,
  list values or finding IDs. The server keeps local redaction history containing only the metadata
  described below, and sends no history or document contents to RedactOnce.
- **Lists** of names and identifiers to redact are typed into a private editor that the server
  opens in your browser, or imported from a file, and stored in an encrypted
  file on your computer with its key in your system keychain. Without a system
  keychain, a passphrase entered in the editor protects your lists instead; it
  is never stored and locks after 15 minutes without use. They never pass
  through the chat and are never sent to RedactOnce.

Limits: the server can't stop other tools your agent has from reading your
files; anything you type into the chat goes to your AI provider; file paths,
list names, categories and counts do reach the model, so a file named after a
person shares that name.

## Download

Download from the [latest release](https://github.com/opsaflow/redactonce-mcp/releases/latest).
Choose the **Claude Desktop extension (.mcpb)** to install in Claude Desktop, or
the **archive**, which holds the program on its own, for Claude Code, Cursor and
other clients. No Rust or Node.js needed.

| Platform | Claude Desktop extension | Archive |
| --- | --- | --- |
| macOS, Apple silicon (M1 and later) | [.mcpb](https://github.com/opsaflow/redactonce-mcp/releases/latest/download/redactonce-mcp-aarch64-apple-darwin.mcpb) | [.tar.gz](https://github.com/opsaflow/redactonce-mcp/releases/latest/download/redactonce-mcp-aarch64-apple-darwin.tar.gz) |
| macOS, Intel | [.mcpb](https://github.com/opsaflow/redactonce-mcp/releases/latest/download/redactonce-mcp-x86_64-apple-darwin.mcpb) | [.tar.gz](https://github.com/opsaflow/redactonce-mcp/releases/latest/download/redactonce-mcp-x86_64-apple-darwin.tar.gz) |
| Windows x64 | [.mcpb](https://github.com/opsaflow/redactonce-mcp/releases/latest/download/redactonce-mcp-x86_64-pc-windows-msvc.mcpb) | [.zip](https://github.com/opsaflow/redactonce-mcp/releases/latest/download/redactonce-mcp-x86_64-pc-windows-msvc.zip) |
| Linux x64 (glibc) | [.mcpb](https://github.com/opsaflow/redactonce-mcp/releases/latest/download/redactonce-mcp-x86_64-unknown-linux-gnu.mcpb) | [.tar.gz](https://github.com/opsaflow/redactonce-mcp/releases/latest/download/redactonce-mcp-x86_64-unknown-linux-gnu.tar.gz) |
| Linux ARM64 (glibc) | [.mcpb](https://github.com/opsaflow/redactonce-mcp/releases/latest/download/redactonce-mcp-aarch64-unknown-linux-gnu.mcpb) | [.tar.gz](https://github.com/opsaflow/redactonce-mcp/releases/latest/download/redactonce-mcp-aarch64-unknown-linux-gnu.tar.gz) |

Every file has a `.sha256` checksum file beside it in the release.

- **macOS** builds can be signed with an Apple Developer ID and notarized by
  Apple when release signing is configured. Check the release's signing status.
  These archives contain a bare executable, so Apple's ticket cannot be attached
  to it: macOS checks online on first use. Offline first launch can be blocked.
  A build without signing may show an unidentified-developer warning or a
  message that Apple could not check it.
- **Windows** builds include the C runtime; no vcruntime DLL installation is
  needed. They aren't code-signed yet. Your browser may warn about the
  download, and SmartScreen may show "Windows protected your PC" if you open
  the program yourself: check the checksum first, then choose More info, then
  Run anyway. If Smart App Control is turned on, Windows may block unsigned
  programs altogether, and the server won't run on that PC.
- **Linux** builds require glibc 2.28 or later (not Alpine). Sign-in needs a
  running Secret Service keyring (GNOME Keyring, KWallet, or KeePassXC with its
  Secret Service integration on). Lists also work without one: open the local
  editor and choose a passphrase. Keep it safe; it cannot be recovered. When
  lists lock, ask your agent to open `edit_list` and enter the passphrase there,
  never in chat.

## Verify the checksum

Download the file and its `.sha256` into the same folder, then run, with the
name of the file you downloaded:

```sh
# macOS
shasum -a 256 -c redactonce-mcp-aarch64-apple-darwin.tar.gz.sha256
# Linux
sha256sum -c redactonce-mcp-x86_64-unknown-linux-gnu.tar.gz.sha256
```

Both print the file name followed by `OK`. On Windows, in PowerShell, this
prints `True`:

```powershell
$file = "redactonce-mcp-x86_64-pc-windows-msvc.zip"
(Get-FileHash $file -Algorithm SHA256).Hash -eq (Get-Content "$file.sha256").Split(" ")[0]
```

## Quick setup

### Claude Desktop

Double-click the `.mcpb` file, or drag it onto the Extensions page in Claude
Desktop's settings, then click Install.

### Claude Code

Put the program somewhere permanent, then add it:

```sh
# macOS and Linux, from your Downloads folder
cd ~/Downloads
mkdir -p ~/.local/bin
tar -xzf redactonce-mcp-*.tar.gz -C ~/.local/bin redactonce-mcp
claude mcp add --transport stdio --scope user redactonce -- ~/.local/bin/redactonce-mcp
```

```powershell
# Windows (PowerShell), from your Downloads folder
cd ~\Downloads
Expand-Archive .\redactonce-mcp-x86_64-pc-windows-msvc.zip -DestinationPath "$env:LOCALAPPDATA\Programs\RedactOnce"
claude mcp add --transport stdio --scope user redactonce -- "$env:LOCALAPPDATA\Programs\RedactOnce\redactonce-mcp.exe"
```

`--scope user` makes it available in every project. Run `claude mcp list` to
see it connected.

### Cursor

Add this to `~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one
project), with the full path to the program. On Windows, write each backslash
in the path twice.

```json
{
  "mcpServers": {
    "redactonce": {
      "command": "/Users/you/.local/bin/redactonce-mcp",
      "args": []
    }
  }
}
```

### Other MCP clients

Any client that can start a local server over stdio works: point it at the
program, with no arguments. Some clients also want `"type": "stdio"` in the
entry above.

## First run

1. Ask your agent to **sign in to RedactOnce**. It calls the `sign_in` tool.
2. Your browser opens **redactonce.com/device** with a code. Sign in to
   RedactOnce if asked, check the code and the label belong to the sign-in you
   just started, and click **Approve**. Approve only a sign-in you started.
3. Ask your agent to redact a PDF or a folder of PDFs.

Scanning, checking and lists are free. Each redacted copy uses one page from
your RedactOnce balance for every page in the file, the same balance as the
web app; new accounts start with 10 free pages. Retries never charge twice.
See [pricing](https://redactonce.com/pricing).

The tools are `scan`, `redact`, `history`, `clear_history`, `check`, `edit_list`,
`import_list`, `lists`, `balance` and `sign_in`. Their inputs and outputs are documented at
[redactonce.com/mcp#tools](https://redactonce.com/mcp#tools).

## Local redaction history

Ask your agent “what have you redacted?” to call `history`. It returns source
paths exactly as supplied and output paths with the same parent spelling, plus
categories, accepted-finding counts, page counts and redacted page numbers. It
also reports whether the check passed or you accepted unchecked pages (with
page numbers/reasons), unsupported-script acknowledgement, billing state, export
time, list name and a shortened client name. Output existence is checked using
metadata only. Relative paths are checked from the server's current working
directory, which can differ between clients.

The redacted text is never stored in history: no matched or masked values,
extracted/OCR text, list values, hashes, finding IDs or credentials. Paths and
list names can themselves contain personal information and are visible to your
AI provider when it calls history. Output paths are included so you can locate
past copies without exposing internal or canonical paths.

`history` defaults to the newest 20 exports; `limit` accepts 0–200 and `since`
is an inclusive Unix-seconds cutoff. `more:true` means more retained exports
match your filter. The newest 2,000 exports are kept in `history.json` in the
local data folder listed under Uninstall. Totals retain all recorded exports,
files, pages and redactions since the last clear, even after older entries are
removed. Pending billing is updated when a retry succeeds, including after a
restart; only random pending export IDs are retained after their entries are
pruned, and those IDs are not returned separately to the model.

On macOS/Linux the data directory is private (0700) and history is readable and
writable only by your user (0600); Windows uses your private profile permissions.
History is local plaintext metadata, limited to 8 MiB. Other clients can update
it safely. If recording fails, your export still succeeds with
`history_recorded:false`; missing history is empty, while corrupt or unreadable
history returns `store_unavailable`. History may therefore omit exports if a
write failed or the server stopped immediately after saving a copy.

Ask your agent to clear history to use `clear_history {confirm:true}`. This
resets retained entries and all totals, including pending-ID bookkeeping. It
also lets you replace corrupt history. It does not delete redacted copies,
lists or billing receipts, and does not cancel pending charges. Billing retries
do not restore cleared entries. Clearing is not secure erasure of backups.

## Scanned pages (optional)

Scanned pages are read with [Tesseract](https://github.com/tesseract-ocr/tesseract),
if it is installed and on your PATH; it isn't included in the download.
Language selection is automatic for English, French, Spanish, German, Italian,
Portuguese, Dutch and Polish, using the language packs installed on your computer.
Scans report the available supported language codes. Pages that need a missing
pack report `ocr_unreliable_reason: "missing_pack"` and, when a language was
reliably identified, `ocr_missing_language: "French"` (for example). Only the
language name is shared, never document text. Without Tesseract, scanned pages
aren't read. A redacted copy
with unread pages is saved only after you confirm those pages, marked as not verified.

```sh
brew install tesseract                                  # macOS: English
brew install tesseract-lang                             # macOS: additional languages
sudo apt install tesseract-ocr tesseract-ocr-eng          # Ubuntu, Debian: English
sudo apt install tesseract-ocr-fra                       # French; add other packs as needed
sudo dnf install tesseract tesseract-langpack-eng       # Fedora
winget install UB-Mannheim.TesseractOCR                 # Windows, then add C:\Program Files\Tesseract-OCR to your PATH
```

On Debian/Ubuntu, the other supported packages are `tesseract-ocr-spa` (Spanish),
`tesseract-ocr-deu` (German), `tesseract-ocr-ita` (Italian),
`tesseract-ocr-por` (Portuguese), `tesseract-ocr-nld` (Dutch) and
`tesseract-ocr-pol` (Polish). See the [Tesseract installation guide](https://tesseract-ocr.github.io/tessdoc/Installation.html)
and [Homebrew language package](https://formulae.brew.sh/formula/tesseract-lang).

On Windows, run the [UB Mannheim installer](https://github.com/UB-Mannheim/tesseract/wiki)
and select the languages you need under **Additional language data (download)**
in its component options. Keep English selected. If you installed through
`winget` with the defaults, run the installer to add the missing languages.

For a custom model directory, set `TESSDATA_PREFIX` to the directory containing
the `.traineddata` files themselves, including `eng.traineddata`. For example:

```sh
export TESSDATA_PREFIX="/absolute/path/to/tessdata"
tesseract --list-langs
```

```powershell
$env:TESSDATA_PREFIX = 'C:\Program Files\Tesseract-OCR\tessdata'
tesseract --list-langs
```

Set this variable in the environment of the MCP server (for clients that support
it, the server entry's `env` object). A desktop client may not inherit terminal
environment variables. The same directory is used for inventory and recognition;
it replaces the default model location, so include English alongside other packs.
Restart your MCP client after installing packs or changing its environment, then
scan again. A reliable detection of a language whose pack is absent remains
unchecked even when the English reader reports high OCR confidence. Weak or
non-English-leaning uncertain reads with only English installed also remain
unchecked (`missing_pack`) rather than reporting `ok`, while clean English
pages still verify without installing all eight packs. Low-quality or unread
pages always require review.

## Tool behaviour notes

- **Do not open PDFs with other tools:** the server instructs agents not to open
  or read source PDFs or redacted copies with other file tools, to use `check`
  for automated inspection, and to ask you to open the file when a visual look
  is needed.
- **Lists for names and other identifiers:** `scan` results include a fixed
  `note` reminding that names, places, vehicle numbers and other identifiers are
  found only from a list (`edit_list`). `redact` results include a fixed `note`
  confirming that checks verify selected and listed values only.
- **Selecting one finding removes all copies:** selecting a single finding ID
  redacts every occurrence of that value across every page and file in the
  export, including occurrences detection did not flag. Verification remains
  unchanged.
- **Per-file errors:** `scan` reports each file separately. A failed file gets a
  fixed `error` code (`encrypted`, `damaged`, `too_large`, `unsupported`, or
  `unavailable`) and no findings while other files continue normally. `redact`
  skips failed files and lists their supplied paths and codes in `not_redacted`;
  if every file failed, nothing is saved or billed. Empty-user-password PDFs are
  supported. Dynamic XFA forms (with no AcroForm fields) return `unsupported`
  and must first be saved as a flattened PDF.
- **Bounded memory caches:** scans and export candidates expire after 15
  minutes. At most four of each are held in memory: a new scan replaces the
  oldest scan; a new export replaces the oldest saved export first, or the
  oldest unsaved candidate if none are saved. An evicted scan must be scanned
  again; an evicted unsaved export must be prepared again. Saved copies and
  durable billing receipts are retained, so pending debits can be recovered
  using the same idempotency key.

## Uninstall and revoke

1. Revoke the sign-in on redactonce.com under **Account › Connected agents**.
2. Remove the server from your client: uninstall it on Claude Desktop's
   Extensions page, run `claude mcp remove --scope user redactonce` in Claude
   Code, or delete the `redactonce` entry from your client's config.
3. Delete the program. Its data (encrypted lists, redaction history and billing receipts) is in
   `~/Library/Application Support/com.redactonce.mcp` on macOS,
   `%LOCALAPPDATA%\RedactOnce\MCP` on Windows and
   `~/.local/share/redactonce-mcp` on Linux; its keychain entries are named
   `com.redactonce.mcp`. Keep the data folder while an export is waiting for a
   billing retry.

## Support

- Help and questions: [support@redactonce.com](mailto:support@redactonce.com)
- Security reports: see [SECURITY.md](SECURITY.md)
- Terms: [redactonce.com/terms](https://redactonce.com/terms) ·
  Privacy: [redactonce.com/privacy](https://redactonce.com/privacy)

## License

The RedactOnce MCP server is free to download and use with a RedactOnce account
under the [RedactOnce Terms](https://redactonce.com/terms); see
[LICENSE](LICENSE). It is not open source. Third-party components are listed,
with their licenses, in `THIRD_PARTY_NOTICES.txt` in every release archive.
