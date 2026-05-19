---
name: route-app-through-system-proxy
description: Diagnose and fix macOS apps that only work when Clash Verge/Mihomo TUN mode is enabled but fail in system-proxy mode. Use when a user wants an app such as Codex, Telegram, Claude, ChatGPT, a browser helper, or another desktop app to connect without TUN by routing it through Clash's local HTTP/SOCKS/mixed port using official app proxy settings, standard proxy environment variables, or a scoped LaunchAgent while keeping Clash rules minimal.
---

# Route App Through System Proxy

## Principle

Treat "works with TUN, fails with system proxy" as a routing clue:

- TUN captures traffic below the application.
- System proxy only affects applications that honor macOS proxy settings, application-level proxy settings, or process-level proxy environment variables.
- Clash rules only apply after traffic has entered Clash.

Prefer the narrowest path that gets the target app's traffic into Clash:

1. Use the app's built-in proxy setting or URL scheme when available.
2. Use process-scoped proxy environment variables for CLIs and daemons that support them.
3. Use a user LaunchAgent only to persist process-scoped environment variables across login or restart.
4. Edit Clash rules only after proving the traffic already enters Clash.

Do not enable `allow-lan`, edit subscriptions, or turn on TUN as the fix unless the user explicitly chooses that tradeoff.

## Workflow

1. Discover the active Clash local proxy port:

```bash
scutil --proxy
```

Use the actual HTTP, SOCKS, or mixed port from Clash Verge settings, such as `127.0.0.1:<clash-port>`.

2. Confirm the proxy itself works:

```bash
curl --max-time 8 -x http://127.0.0.1:<clash-port> https://example.com -I
curl --max-time 8 -x socks5h://127.0.0.1:<clash-port> https://api.telegram.org/ -I
```

3. Check whether the app is bypassing system proxy:

```bash
pgrep -af 'AppName|process-name' || true
lsof -nP -a -c AppName -iTCP
```

If the app connects directly to public IPs and those connections remain `SYN_SENT`, it is probably bypassing system proxy. If it connects to `127.0.0.1:<clash-port>`, traffic is entering Clash and rules can apply.

4. Inspect Clash connection handling:

```bash
curl --silent --unix-socket /tmp/verge/verge-mihomo.sock \
  -H 'Authorization: Bearer <clash-api-secret>' \
  'http://localhost/connections'
```

Adapt the API endpoint and secret to the user's Clash Verge/Mihomo setup. Never commit a real secret.

5. Apply the narrowest fix:

- Built-in app proxy: configure SOCKS5/HTTP proxy inside the app to `127.0.0.1:<clash-port>`.
- URL scheme: use an official proxy URL where the app supports it.
- Daemon/CLI: restart only that process with `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`, `WS_PROXY`, and `WSS_PROXY` pointing at the Clash local proxy.
- Persistence: create a scoped user LaunchAgent only for that daemon.

6. Restart the app/process and verify:

```bash
lsof -nP -a -c AppName -iTCP
```

The desired proof is an established connection from the app to `127.0.0.1:<clash-port>`, plus a Clash connection entry matching the intended rule group.

## Clash Rules

Keep Clash changes small and native to Clash Verge:

- Add rules through the active profile's rule enhancement/prepend file when possible.
- Prefer domain suffix, domain keyword, IP CIDR, or existing rule sets over process rules.
- Validate generated YAML before reloading Mihomo.
- Hot reload through the Clash API when available.

Rules are not a substitute for routing the app into Clash. Rules cannot affect traffic that never reaches Clash.

## Persistence

Use LaunchAgent persistence only for background daemons that cannot be configured inside their own UI. Keep the LaunchAgent scoped to one process and avoid global `launchctl setenv`.

Before writing files:

- Inspect existing paths and running process names.
- Preserve unrelated user changes.
- Use `apply_patch` for file creation and edits.
- Verify with `plutil -lint`, `launchctl print`, and `lsof`.

## App Recipes

Use [references/app-recipes.md](references/app-recipes.md) for concrete patterns, including Codex remote control and Telegram for macOS.
