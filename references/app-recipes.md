# App Recipes

## Codex Remote Control

Symptom: phone ChatGPT/Codex can control desktop Codex with Clash TUN enabled, but shows offline with only system proxy enabled.

Diagnosis:

- `scutil --proxy` shows macOS system proxy points to Clash.
- `curl -x http://127.0.0.1:<clash-port> https://chatgpt.com` works through Clash.
- The Codex app-server daemon has direct public-IP `SYN_SENT` connections and no proxy environment variables.

Fix:

1. Ensure remote control daemon is bootstrapped:

```bash
"/Applications/Codex.app/Contents/Resources/codex" app-server daemon bootstrap --remote-control
```

2. If the managed standalone path is missing, link the app-bundled binary to the path Codex expects:

```bash
mkdir -p "$HOME/.codex/packages/standalone/current"
ln -sf "/Applications/Codex.app/Contents/Resources/codex" "$HOME/.codex/packages/standalone/current/codex"
```

3. Restart only the Codex daemon with process-scoped proxy environment variables:

```bash
PROXY_URL="http://127.0.0.1:<clash-port>"

"/Applications/Codex.app/Contents/Resources/codex" app-server daemon stop
env HTTP_PROXY="$PROXY_URL" \
    HTTPS_PROXY="$PROXY_URL" \
    ALL_PROXY="$PROXY_URL" \
    WS_PROXY="$PROXY_URL" \
    WSS_PROXY="$PROXY_URL" \
    http_proxy="$PROXY_URL" \
    https_proxy="$PROXY_URL" \
    all_proxy="$PROXY_URL" \
    ws_proxy="$PROXY_URL" \
    wss_proxy="$PROXY_URL" \
    NO_PROXY=localhost,127.0.0.1,::1 \
    no_proxy=localhost,127.0.0.1,::1 \
    "/Applications/Codex.app/Contents/Resources/codex" app-server daemon start
```

4. Persist with a scoped LaunchAgent if needed. It should set environment variables only for Codex, restart the daemon only when the current daemon lacks `WSS_PROXY=<proxy-url>`, and leave global proxy settings untouched.

Verify:

```bash
"/Applications/Codex.app/Contents/Resources/codex" app-server daemon version
pid="$(pgrep -f '.codex/packages/standalone/current/codex --enable remote_control app-server --listen unix://' | head -n 1)"
ps eww -p "$pid" | tr ' ' '\n' | rg -i 'HTTP_PROXY|HTTPS_PROXY|ALL_PROXY|WS_PROXY|WSS_PROXY|NO_PROXY'
lsof -nP -a -p "$pid" -iTCP
```

Expected: Codex has an established TCP connection to `127.0.0.1:<clash-port>`.

## Telegram For macOS

Symptom: Telegram works in Clash TUN mode but cannot connect with only system proxy.

Diagnosis:

- Telegram has direct `SYN_SENT` connections to Telegram IP ranges, such as `149.154.160.0/20` or `91.108.56.0/22`.
- Clash may already have Telegram rules, but they do not matter until Telegram traffic enters Clash.

Fix:

Use Telegram's built-in SOCKS5 proxy support:

```bash
open 'tg://socks?server=127.0.0.1&port=<clash-port>'
```

Accept/apply the proxy inside Telegram, then restart Telegram to remove stale direct attempts:

```bash
osascript -e 'quit app "Telegram"'
open -a Telegram
```

Verify:

```bash
lsof -nP -a -c Telegram -iTCP
```

Expected: Telegram has established TCP connections to `127.0.0.1:<clash-port>`, and Clash `/connections` shows Telegram hosts/IPs matching the Telegram rule group.

## Claude And Other Apps

Claude and most browser-based apps often already honor system proxy because traffic comes from the browser. If a standalone app bypasses system proxy:

1. Look for an in-app HTTP/SOCKS proxy setting first.
2. If it is a CLI or daemon, inspect supported proxy environment variables through official docs or local binary strings:

```bash
strings /path/to/binary | rg -i 'HTTP_PROXY|HTTPS_PROXY|ALL_PROXY|WS_PROXY|WSS_PROXY|NO_PROXY'
```

3. Add Clash domain/IP rules only after the process is confirmed to connect to Clash.
