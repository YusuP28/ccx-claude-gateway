# ccx — Claude Code wrapper for custom gateway (9router, CCR, LiteLLM, dll.)

Wrapper kecil agar Claude Code (Termux) bisa pakai gateway Anthropic-compatible apa pun tanpa edit `settings.json` manual.

## Quick Start

```bash
git clone <repo-ini>
cd <repo-ini>
cp ccx-config.json.example ccx-config.json
# Edit ccx-config.json — isi baseUrl, apiKey, model
./ccx -p "Balas persis: SIAP"
# Atau interactive:
./ccx
```

## Config (`ccx-config.json`)

```json
{
  "gateway": {
    "baseUrl": "http://localhost:20128/v1",
    "apiKey": "sk-xxxxxxxxxxxxx",
    "model": "9COMBO",
    "maxContextTokens": 128000
  }
}
```

| Field | Contoh | Keterangan |
|-------|--------|------------|
| `baseUrl` | `http://localhost:20128/v1` | Endpoint gateway (harus format Anthropic Messages API `/v1/messages`) |
| `apiKey` | `sk-ac3ec99c...` | Key gateway (bukan key provider upstream) |
| `model` | `9COMBO` | Nama model yang dikirim ke gateway (sesuai daftar `/v1/models` gateway) |
| `maxContextTokens` | `128000` | Context window untuk auto-compact |

## Gateway yang sudah diuji

| Gateway | Base URL | Catatan |
|---------|----------|---------|
| **9router** | `http://localhost:20128/v1` | Sudah jalan di HP ini, combo `9COMBO` ctx=128k |
| **CCR (Claude Code Router)** | `http://localhost:3456` | Perlu config provider di UI CCR |
| **LiteLLM** | `http://localhost:4000/v1` | Set `model_list` dengan format Anthropic |

## Requirements

- Termux + `claude` (launcher Termux official)
- `jq` (sudah built-in Termux)
- Gateway sudah jalan & reachable dari HP

## Catatan

- `ccx-config.json` **jangan di-commit** (sudah di `.gitignore`) — berisi API key.
- Wrapper ini hanya set env & exec `claude`; semua fitur Claude Code (TUI, tools, compact) jalan normal.
- Kalau gateway butuh header tambahan, edit `ccx` tambahkan `export ANTHROPIC_...` sebelum `exec`.