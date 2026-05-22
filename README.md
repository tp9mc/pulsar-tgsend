# pulsar-tgsend

Personal CLI for uploading large media files to my own Telegram account from macOS,
via the MTProto user API (Telethon).

## Why

The Telegram **Bot** API caps uploads at 50 MB, which is too small for typical
1080p+ video files. Using the **user** API lifts that to 2 GB (4 GB with Premium),
sufficient for everything the local video pipeline produces.

## Stack

- **Telethon** (Python MTProto client) — talks to Telegram Core
- Isolated `venv` at `~/.tgsend` (no system-Python pollution)
- Thin `bash` wrapper installed to `/usr/local/bin/tgsend`
- Session file stored locally with `chmod 600`

## Usage (planned)

```bash
tgsend /path/to/video.mp4              # send to Saved Messages
tgsend /path/to/file.zip "caption"     # with caption
```

Also wired into a personal Telegram bot pipeline that downloads HQ video to the
Mac and offers a "send to Telegram" button on results larger than 50 MB.

## Security

- `api_hash` and the Telethon session file are local to `~/.tgsend`, mode `600`.
- One-time interactive auth (phone + login code) on first run.
- Compromise mitigation: revoke the session from
  Telegram → Settings → Devices.

## Status

Personal tool, not packaged for distribution.
