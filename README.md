# Route App Through System Proxy

## 中文说明

这是一个 Codex skill，用来处理 macOS 上这类网络问题：

> 某个 App 只有在 Clash Verge / Mihomo 开启 TUN 模式时才能联网；关闭 TUN、只开系统代理时就连不上。

核心判断是：

- TUN 会在更底层接管流量，所以很多“不理系统代理”的 App 也能通。
- 系统代理只对愿意使用 macOS 代理设置、应用内代理设置或进程环境变量的 App 生效。
- Clash 规则只会处理已经进入 Clash 的流量；如果 App 根本没有把流量送进 Clash，单独加规则通常没用。

这个 skill 会引导 Codex 先诊断，再选择最小改动路径：

1. 确认 Clash 本地 HTTP / SOCKS / mixed 端口。
2. 用 `lsof` 判断目标 App 是否在直连外部 IP。
3. 优先使用 App 官方内置代理设置。
4. 对后台 daemon / CLI 使用进程级代理环境变量。
5. 只有需要持久化时才创建 scoped LaunchAgent。
6. 最后再检查 Clash 规则和连接链路。

### 适用例子

- Telegram for macOS：使用 Telegram 官方 SOCKS5 代理入口。
- Codex remote control：让 Codex 后台 daemon 通过 Clash 本地代理连接。
- 其他不吃系统代理的桌面 App、后台进程或 CLI。

### 安装

把这个仓库克隆到 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/<your-github-user>/route-app-through-system-proxy.git \
  ~/.codex/skills/route-app-through-system-proxy
```

然后在 Codex 里说：

```text
用 route-app-through-system-proxy 帮我把某个 App 从 TUN 才能连，改成系统代理也能连
```

### 隐私

这个仓库不包含真实账号、token、Clash secret、IP 地址或个人路径。示例中的 `<clash-port>`、`<clash-api-secret>` 都是占位符。

## English

This is a Codex skill for macOS networking cases like:

> An app only connects when Clash Verge / Mihomo TUN mode is enabled, but fails when TUN is disabled and only system proxy is enabled.

The key model:

- TUN captures traffic below the application.
- System proxy only affects apps that honor macOS proxy settings, in-app proxy settings, or process-level proxy environment variables.
- Clash rules only apply after traffic has entered Clash. If the app bypasses Clash completely, adding rules alone usually will not help.

This skill guides Codex to diagnose first, then choose the smallest fix:

1. Discover the active Clash local HTTP / SOCKS / mixed port.
2. Use `lsof` to see whether the target app is connecting directly to public IPs.
3. Prefer official in-app proxy settings.
4. Use process-scoped proxy environment variables for daemons and CLIs.
5. Create a scoped LaunchAgent only when persistence is needed.
6. Verify the final Clash connection and rule chain.

### Example Targets

- Telegram for macOS via Telegram's built-in SOCKS5 proxy.
- Codex remote control daemon via process-level proxy environment variables.
- Other desktop apps, background processes, or CLIs that ignore macOS system proxy.

### Installation

Clone this repository into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/<your-github-user>/route-app-through-system-proxy.git \
  ~/.codex/skills/route-app-through-system-proxy
```

Then ask Codex:

```text
Use route-app-through-system-proxy to make this app work with system proxy instead of requiring TUN.
```

### Privacy

This repository does not include real account IDs, tokens, Clash secrets, IP addresses, or personal paths. Values like `<clash-port>` and `<clash-api-secret>` are placeholders.
