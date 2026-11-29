# nodaroo-box

A single Python file that turns a free PaaS container into a working node: it downloads the core, generates credentials, writes the config, and supervises the process.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)

## Features

- One file, standard library only. No build step, no dependencies to install.
- Generates the UUID, Reality keypair and passwords on first start, then reuses them from `state.json`.
- Restarts the core with exponential backoff; shuts it down cleanly on SIGTERM, SIGINT or SIGHUP.
- Writes share links and a base64 subscription file beside the script.
- Configured through `node.env` or panel environment variables.

## Quick start

1. Create a server on the panel using the **Python generic** egg.
2. Put `app.py` and `node.env` in the server root (`/home/container`).
3. Edit two values in `node.env`: `NODE_HOST` (hostname the panel gives you) and `SERVER_PORT` (port it allocated).
4. Set the start command to `python app.py`, then start the server.

Links are printed to the console and written to `out/links.txt`. Nothing else needs editing; the first start generates every credential the node needs.

## Configuration

`node.env` is looked up next to the script first, then in the working directory. Values are layered in this order, later wins:

1. built-in defaults
2. panel environment variables
3. non-empty entries in `node.env`

An empty entry in `node.env` never clears a value the panel exported, so a key can stay blank while an environment variable supplies it. All values are read at startup; restart the server after editing them.

### Required

| Key | Default | Description |
| --- | --- | --- |
| `NODE_HOST` | *(empty)* | Public hostname from the panel, not the container IP. When empty, links carry the literal `<set NODE_HOST>`. |
| `SERVER_PORT` | *(empty)* | Port allocated by the panel. `PORT` is accepted as a fallback. With neither set the process exits with `no port found`. |

### Common

| Key | Default | Description |
| --- | --- | --- |
| `ENABLE` | `vless,hy2` | Entry points to run, comma separated: `vless`, `hy2`, `ss`. Unknown tags are ignored. An empty result exits with `ENABLE lists nothing to run`. |
| `NODE_NAME` | `NODE_HOST` | Prefix for link labels, e.g. `my-node-vless`. Falls back to `node`. |
| `CORE` | `mihomo` | `mihomo` or `singbox`. An already installed core is reused even when `CORE` changes; delete the `core` file to switch. |
| `REALITY_SNI` | `www.microsoft.com` | TLS 1.3 site used for the Reality handshake. Must answer on TCP 443 and must not sit behind Cloudflare. |
| `WATCHDOG` | `1` | `1` restarts the core when it exits. `0` returns the core's status instead, which is what you want while debugging. |
| `LOG_LEVEL` | `warn` | Core log level written to `core.log`. |

<details>
<summary>Advanced</summary>

| Key | Default | Description |
| --- | --- | --- |
| `PORT` | *(empty)* | Alternate port variable, consulted only when `SERVER_PORT` is unset or not numeric. |
| `REALITY_HANDSHAKE` | *(empty)* | Overrides the handshake server, leaving `REALITY_SNI` to supply the SNI only. |
| `REALITY_SHORT_ID` | *(generated)* | Fixed short ID. Empty keeps the generated one in `state.json`. Setting it rewrites `short_id` there, so existing clients must re-import the link. |
| `REALITY_PRIVATE_KEY` / `REALITY_PUBLIC_KEY` | *(empty)* | Pins a keypair; both must be set. Ignored once `state.json` holds a pair, so delete `state.json` to apply a pinned one. |
| `HY2_SNI` | `www.microsoft.com` | SNI written into the Hysteria2 link and the common name of the self-signed certificate. Not `NODE_HOST`, despite the comment in `node.env`. |
| `HY2_OBFS` | *(empty)* | `salamander` enables obfuscation. The password is generated on the next start and stored in `state.json`; existing clients need the new link. |
| `HY2_OBFS_PASSWORD` | *(generated)* | Obfuscation password. Generated only when `HY2_OBFS=salamander` and no value is pinned. |
| `HY2_UP_MBPS` / `HY2_DOWN_MBPS` | *(empty)* | Bandwidth hints for Brutal congestion control. |
| `SS_METHOD` | `2022-blake3-aes-128-gcm` | Shadowsocks cipher. The stored key length follows the method, so changing it after first start requires deleting `ss_password` from `state.json`. |
| `SS_PORT` | *(see Ports)* | Shadowsocks port. A numeric value is used as is. |
| `SS_UDP` | `0` | `1` also opens Shadowsocks on UDP. Valid only when it is the sole UDP listener on that port. |
| `INSECURE_CERT` | `1` | Emits `insecure=1` in the Hysteria2 link, accepting the self-signed certificate. Set `0` only when `HY2_SNI` matches a certificate clients can verify. |
| `PRINT_CONFIG` | `0` | `1` prints the generated core config before starting. The output contains credentials. |
| `MIRROR` | *(empty)* | Mirror prefix for the core archive, e.g. `https://ghfast.top`. Needed where GitHub is unreachable. |

`MIHOMO_VERSION` and `SINGBOX_VERSION` are read from the process environment only, at import time, before `node.env` is parsed. Set them in the panel, not in `node.env`. Pinned releases are sing-box `1.14.4` and mihomo `1.19.34`.

</details>

### Ports

Panels usually allocate one port, shared between TCP and UDP:

```
2467/tcp  vless
2467/udp  hy2
```

Shadowsocks is left out of the shipped `node.env` for that reason: the core cannot bind the same TCP port twice. Its port resolves in this order:

- `SS_PORT` holds a number: that port.
- `hy2` not enabled: the node port.
- `hy2` enabled without `vless`: the node port.
- `hy2` and `vless` both enabled: `SERVER_PORT + 1`.

If the panel opens only one port, Shadowsocks has nowhere to bind and is skipped.

## Runtime files

All paths are relative to the script directory.

| File | Written | Notes |
| --- | --- | --- |
| `state.json` | first start | UUID, Reality keypair, short ID, Hysteria2 and Shadowsocks passwords. Reused on every later start. |
| `config.json` | every start | Core configuration. Removed on shutdown. |
| `cert.pem` / `key.pem` | first start with `hy2` enabled | Self-signed certificate for the Hysteria2 SNI. Modes `0644` and `0600`. |
| `core` | first start | Downloaded core binary. |
| `out/links.txt` | every start | One share link per line. |
| `out/subscription.txt` | every start | The same links, base64 encoded, usable as a subscription file. |
| `out/node.json` | every start | Node parameters and links. Mode `0600`. |
| `launcher.log` | appended | One line per lifecycle event, date prefixed. Not rotated. |
| `core.log` | appended | Core output. Rotated to `core.log.1` at 1 MB. |

Deleting `state.json` rotates every credential; clients must be re-imported afterwards.

## Lifecycle

```
read node.env -> install core if missing -> load or create state.json
  -> write config.json -> validate -> print links -> run core
  -> core exits? restart after 3s, doubling to 60s (reset after 120s of uptime)
  -> SIGTERM/SIGINT/SIGHUP -> terminate, then SIGKILL after 10s
  -> remove config.json -> exit
```

The core runs in its own session, so a signal reaches the whole process group. Startup writes a fresh `config.json` every time, which keeps a crashed run from leaving a stale one behind.

## Troubleshooting

| Message | Cause | Fix |
| --- | --- | --- |
| `no port found` | Neither `SERVER_PORT` nor `PORT` is set | Set `SERVER_PORT` to the allocated port. |
| `warning: nothing is listening on port N` | The panel does not route that port to the container | Drop the entry from `ENABLE`, or request a wider port range. |
| `could not download core` | GitHub unreachable from the host | Set `MIRROR`. |
| `core keeps failing; check core.log and node.env` | The core exits before binding, repeatedly | Read `core.log`; the last five lines are echoed to the console. |
| `warning: TCP N looks busy` | Another process holds the port | Stop it, or change `SERVER_PORT`. |

Generated links work with sing-box, mihomo, Clash Meta, Shadowrocket, NekoBox and v2rayN.

## License

MIT. See [LICENSE](LICENSE).

Downloads and runs [sing-box](https://github.com/SagerNet/sing-box) or [mihomo](https://github.com/MetaCubeX/mihomo) at runtime; both keep their own licenses.

Not affiliated with Nodaroo or any other hosting provider. Provided as is.
