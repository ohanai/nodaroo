# nodaroo-box

> **Personal test project.** This is a one-off experiment I wrote for myself,
> targeting the [nodaroo.com](https://nodaroo.com) platform and its "Python
> generic" container egg. It exists to see whether a single file can bootstrap a
> working node on a free PaaS container. It is not a product, not a tool I
> maintain for others, and not affiliated with or endorsed by Nodaroo or any
> other hosting provider. Use it at your own risk; expect it to break.

A single Python file, standard library only. Give it a container with one
allocated port and a public hostname, and it turns that into a running node:
it downloads the core once, generates credentials once, writes the config, and
supervises the process.

Everything is configured through `node.env` in the same directory, or through
the process environment (`node.env` wins). No credential is ever baked into
the source.

## Why this exists

Free PaaS panels hand you a container, a port, and a hostname — and nothing
else. Wiring those three things into something usable usually means a pile of
shell scripts and manual steps that have to be redone after every restart.
This file does it in one place, and keeps its state so a restart does not
invalidate your client config.

## Usage

1. Create a server on the panel using the **Python generic** egg.
2. Put `app.py` and `node.env` in the server root (`/home/container`) — either
   import this repo through the panel's Git option, or upload the two files.
3. Set the start command to `python app.py`, press Start.
4. Copy the share links printed in the console.

`node.env` ships with `NODE_HOST` and `SERVER_PORT` already filled in. Normally
both have to be set by hand, because the panel decides the hostname and the
port. Change them to match your own server. Nothing else needs editing — the
first start generates the keypair, UUID and passwords, and keeps them in
`state.json`.

## Configuration

`node.env` is read from the script directory. Environment variables set in the
panel also work and override the file.

| Key | Default | Notes |
| --- | --- | --- |
| `NODE_HOST` | `se2.nodaroo.fun` | Public hostname from the panel. Set this. |
| `SERVER_PORT` | `2467` | Port the panel allocated. Usually has to be set explicitly. |
| `ENABLE` | `vless,hy2` | Which entry points to start. Add `ss` only if you have a second port. |
| `NODE_NAME` | hostname | Label prefix used in link names. |
| `REALITY_SNI` | `www.microsoft.com` | TLS 1.3 site used for the handshake. Must answer on TCP 443 and not sit behind Cloudflare. |
| `REALITY_PRIVATE_KEY` / `REALITY_PUBLIC_KEY` | generated | Leave empty. Set both only to pin a keypair you already have. |
| `HY2_SNI` | `NODE_HOST` | SNI used in the link. |
| `HY2_OBFS` | — | `salamander` turns on obfuscation. |
| `HY2_OBFS_PASSWORD` | generated | Obfuscation password. |
| `HY2_UP_MBPS` / `HY2_DOWN_MBPS` | — | Bandwidth hints for Brutal CC. |
| `SS_METHOD` | `2022-blake3-aes-128-gcm` | Cipher. |
| `SS_PORT` | `SERVER_PORT + 1` | Only relevant when `ss` is enabled. |
| `CORE` | `mihomo` | `mihomo` or `singbox`. |
| `WATCHDOG` | `1` | Restart the core if it exits. |
| `LOG_LEVEL` | `warn` | Core log level. |
| `MIRROR` | — | GitHub mirror prefix, e.g. `https://ghfast.top`. |

The keypair is produced by the installed core itself
(`mihomo generate reality-keypair`, same output as sing-box) and written to
`state.json` on first start.

## Ports

Panels usually give you a single port, shared between TCP and UDP:

```
2467/tcp  vless
2467/udp  hy2
```

`ss` is off in the shipped `node.env` for exactly that reason — the core cannot
bind the same TCP port twice. Enable it with `ENABLE=vless,hy2,ss` only if the
panel gives you a second port, and set `SS_PORT`.

## Output

Links go to the console and are written next to the script:

- `out/links.txt` — one link per line
- `out/subscription.txt` — the same links, base64, usable as a subscription file
- `out/node.json` — node parameters
- `state.json` — generated credentials, reused on every later start
- `launcher.log` — one line per lifecycle event, rotated at 1 MB
- `core.log` — the core's own output, rotated at 1 MB

Tested against sing-box, mihomo, Clash Meta, Shadowrocket, NekoBox and v2rayN.

## Lifecycle

```
start -> read node.env -> core present? install -> credentials (state.json)
      -> write config.json -> validate -> print links -> run core
      -> core exits? restart with backoff 3s..60s (reset after 120s uptime)
      -> SIGTERM/SIGINT/SIGHUP -> stop core (SIGTERM, then SIGKILL)
       -> remove config.json -> exit
```

Second and later starts reuse `state.json`: same UUID, same keypair, same
passwords, so existing clients keep working. Delete that file to rotate
everything at once.

`config.json` is regenerated on every start and removed on shutdown, so a crash
never leaves a stale config behind.

## Notes

- `NODE_HOST` must be the public hostname, not the container IP.
- If the console says `nothing is listening on port N`, the panel's port range
  does not include it. Reduce `ENABLE`.
- If a download fails, set `MIRROR`.
- `state.json` holds live credentials and stays out of git.
- `WATCHDOG=0` stops after the first core exit — useful when debugging.
- Logs (`launcher.log`, `core.log`) rotate at 1 MB and stay out of git.

## License

MIT.
