# zk-digest

A terminal-native agent that reads your daily `zk` lab notes and produces digests with cross-note connections and task suggestions, powered by a local LLM via Ollama.

Digests are written back as zk notes — searchable, linkable, and part of your Zettelkasten.

## Requirements

- Python 3.11+ (for `tomllib`; or install `tomli` for 3.10)
- [zk](https://github.com/zk-org/zk) — your note tool
- [Ollama](https://ollama.com) — local LLM runtime (installed locally by this project)

No pip dependencies. Just the standard library.

## Commands

| Command | What it does |
|---|---|
| `ollama serve` | Starts the local LLM server (must be running before using the other commands) |
| `zk-digest daily` | Generates a standalone daily digest note from today's (or a given date's) lab notes using the LLM |
| `zk-lab` | Creates a new daily lab entry via `zk new lab` with yesterday's LLM-generated digest and source note links injected at the top |

## Install

### 1. Clone the repo

```bash
git clone <this-repo> && cd zk-install
```

### 2. Install Ollama locally

Ollama runs LLMs on your machine. The install script downloads the binary (~40 MB) into the project directory — no sudo required.

```bash
# Download and extract Ollama into the project
curl -fSL -o ollama-linux-amd64.tar.zst \
  https://github.com/ollama/ollama/releases/latest/download/ollama-linux-amd64.tar.zst
mkdir -p ollama-local ollama-models
tar --use-compress-program=zstd -xf ollama-linux-amd64.tar.zst -C ollama-local
```

Verify it works:

```bash
./ollama-local/bin/ollama --version
```

### 3. Pull a model

Start the Ollama server and pull the default model (~4.7 GB download, ~5 GB RAM):

```bash
# Start the server (keep this running in a separate terminal)
OLLAMA_MODELS=./ollama-models ./ollama-local/bin/ollama serve

# In another terminal, pull the model
OLLAMA_MODELS=./ollama-models ./ollama-local/bin/ollama pull llama3.1:8b
```

Bigger models give better analysis if your hardware supports them:

| Model | Download | RAM | Quality |
|---|---|---|---|
| llama3.1:8b (default) | ~4.7 GB | ~5 GB | Good for daily digests |
| llama3.2:3b | ~2 GB | ~3 GB | Lighter, still usable |
| mistral | ~4 GB | ~5 GB | Good general purpose |
| qwen2.5:14b | ~9 GB | ~10 GB | Strong reasoning |

### 4. Add to your shell

Add these lines to your `~/.bashrc` (or `~/.zshrc`):

```bash
# zk-digest + local Ollama
export ZK_INSTALL="/path/to/zk-install"          # change this to your actual path
export OLLAMA_MODELS="$ZK_INSTALL/ollama-models"
export PATH="$ZK_INSTALL/ollama-local/bin:$PATH"
alias zk-digest='python3 $ZK_INSTALL/zk-digest'
alias zk-lab='python3 $ZK_INSTALL/zk-lab'
```

Then reload: `source ~/.bashrc`

### 5. Configure for your notebook

Create a config file inside your zk notebook at `.zk/zk-digest.toml`:

```toml
# .zk/zk-digest.toml
notebook_dir = "/path/to/your/notebook"

# LLM settings
ollama_url = "http://localhost:11434"
model = "llama3.1:8b"
temperature = 0.4
num_ctx = 8192

# Digest settings
digest_dir = "digests"
daily_tag = "digest/daily"
weekly_tag = "digest/weekly"
context_days = 3
```

See `config.example` for all options.

## Usage

### Start Ollama first

Before using any commands, make sure the Ollama server is running:

```bash
ollama serve
```

### zk-digest — generate standalone digests

```bash
# Daily digest for today
zk-digest daily

# Daily digest for a specific date
zk-digest daily --date 2026-02-10

# Preview without creating a note
zk-digest daily --dry-run

# Weekly digest (last 7 days)
zk-digest weekly

# Weekly digest ending on a specific date
zk-digest weekly --week-ending 2026-02-09

# Override model on the fly
zk-digest daily -m mistral

# Override notebook dir (run from anywhere)
zk-digest daily -W /path/to/notebook

# Create note AND print to terminal
zk-digest daily --print
```

### zk-lab — daily entry with yesterday's digest

`zk-lab` combines `zk-digest` and `zk new` into one command. It:

1. Generates a digest of yesterday's notes using the local LLM
2. Creates a new daily lab entry via `zk new lab`
3. Injects the digest (with source note links) into the entry

```bash
# Create today's lab entry with yesterday's digest
zk-lab

# Pass extra args to zk new
zk-lab --title "Special Title"
```

The created note looks like:

```markdown
# 2026-02-11 - Lab Notes

## Yesterday's Digest

## Summary
Today's work focused on completing metadata for turkey sequences...

## Connections
The current work is building upon the SNP analysis from 2026-02-09...

## Suggested Tasks
1. **Annotate SNPs**: Continue annotating SNPs...
2. **Run PAML for positive selection**: ...

---

## Source Notes
- [[lab/2026-02-09.md]]
- [[lab/2026-02-10.md]]

## Goals

-

## Work Log

### Morning

### Afternoon

## Results / Observations

## Issues / Troubleshooting

## Tomorrow

-

## Links
```

The `[[wiki-links]]` in Source Notes are clickable in zk, so you can navigate directly to the notes the digest drew from.

### Template setup

`zk-lab` requires a `<!-- DIGEST -->` placeholder in your daily template. Add it to `.zk/templates/daily.md`:

```markdown
# {{format-date now}} - {{title}}

## Yesterday's Digest

<!-- DIGEST -->

## Goals

-

## Work Log
...
```

If you use `zk new lab` directly (without `zk-lab`), the placeholder stays as-is and the section will be empty.

## How it works

1. Uses `zk list` to find notes by date range (respects your notebook config)
2. Reads note content, including YAML front matter
3. For daily digests: includes the last N days of notes as context (configurable via `context_days`)
4. Sends everything to your local LLM via Ollama's HTTP API
5. Writes the digest back as a new zk note with:
   - `[[wiki-links]]` back to source notes
   - Appropriate tags (`digest/daily`, `digest/weekly`)
   - Generation metadata

## Project structure

```
zk-install/
├── zk-digest          # Main digest script (Python)
├── zk-lab             # Daily entry wrapper with digest injection (Python)
├── install.sh         # Legacy install script
├── config.example     # Example TOML config with all options
├── ollama-local/      # Ollama binary (downloaded during install)
│   └── bin/ollama
├── ollama-models/     # Downloaded LLM models (~5 GB for llama3.1:8b)
└── README.md
```

## Configuration

Config is loaded in priority order (first found wins):

1. `$ZK_DIGEST_CONFIG` environment variable
2. `~/.config/zk-digest/config.toml`
3. `.zk/zk-digest.toml` (per-notebook, recommended)
4. `./zk-digest.toml` (current directory)

Environment variable overrides: `ZK_NOTEBOOK_DIR`, `OLLAMA_MODEL`, `OLLAMA_URL`.

## Assumptions about your notes

- **One note per day** with a filename starting with `YYYY-MM-DD`
- Notes may have **YAML front matter** (title, tags, etc.) or plain markdown headers
- Your notebook is configured for `zk` (has a `.zk/` directory)

If your naming convention is different, the tool will still work — it relies on `zk list --created-after/--created-before` for discovery, not filename parsing.

## Scheduling with cron

Daily digest at 6 PM every weekday:
```cron
0 18 * * 1-5  export OLLAMA_MODELS=/path/to/zk-install/ollama-models && /path/to/zk-install/ollama-local/bin/ollama serve & sleep 5 && cd /path/to/notebook && python3 /path/to/zk-install/zk-digest daily
```

Weekly digest every Friday at 7 PM:
```cron
0 19 * * 5    export OLLAMA_MODELS=/path/to/zk-install/ollama-models && /path/to/zk-install/ollama-local/bin/ollama serve & sleep 5 && cd /path/to/notebook && python3 /path/to/zk-install/zk-digest weekly
```

## Troubleshooting

**"No notes found"**: Make sure you're running from your notebook directory, or use `-W /path/to/notebook`. Check that `zk list --created-after YYYY-MM-DD --created-before YYYY-MM-DD` returns results.

**Ollama connection error**: Make sure `ollama serve` is running. Check with `curl http://localhost:11434/api/version`.

**Digest quality is poor**: Try a bigger model, increase `num_ctx` if your notes are long, or adjust `temperature` (lower = more focused).

**Python version**: Requires 3.11+ for `tomllib`. On 3.10, install `tomli` (`pip install tomli`) and change the import to `import tomli as tomllib`.
