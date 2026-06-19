# 在启智 H100 上跑 Claude Code(流量经本地 Mac 出网)

本文教你用 NetoKeep 把启智平台的 H100 容器(无外网)接出来:既能从 Mac 用 SSH 进容器,
又能让容器里的 Claude Code **借你 Mac 的网络**访问 Anthropic API。

> 一句话原理:启智容器只能通过公司给的一条 HTTP 链接被外部访问。NetoKeep 在这条链接上
> 架一条 WebSocket 隧道(yamux 多路复用),把两股流量打通:
> - **SSH**:Mac → 隧道 → 容器内 sshd(你拿到容器 shell)
> - **代理**:容器内进程设 `HTTP(S)_PROXY=127.0.0.1:7890` → 隧道 → **Mac 出网**(容器拿到外网)

角色一定要记清(和直觉相反):

| 程序 | 跑在哪 | 干什么 |
|------|--------|--------|
| `nks`(server) | **H100 容器里**(无外网) | 监听公司给的 HTTP 链接端口(默认 7222),容器内开 sshd + 7890 代理口 |
| `nk`(client) | **你的 Mac**(有外网) | 连上那条 HTTP 链接,负责真正出网 |

---

## 第 0 步:构建二进制(需要 Go)

NetoKeep 用 Go 写,需要 Go ≥ 1.26。Mac 上若没装:

```bash
brew install go
go version   # 确认 >= 1.26
```

在仓库根目录交叉编译所有平台(会生成各平台的 installer):

```bash
cd /Users/leiyu/Desktop/netokeep
make            # 产物在 ./release/
ls release/
```

你需要的两个产物:

- **容器(H100,通常是 linux/amd64)**:`release/netokeep-linux-amd64-installer`
- **你的 Mac(Apple Silicon)**:`release/netokeep-darwin-arm64-installer`(Intel Mac 用 `darwin-amd64`)

> 只想本地快速测试、不想打包,可以直接 `make nk <args>` / `make nks <args>` 用 `go run` 跑。

---

## 第 1 步:在 H100 容器里部署服务端 `nks`

通过启智的网页终端 / Jupyter 终端进入容器,把 `netokeep-linux-amd64-installer` 传进去
(或在容器里 `wget` 你放到对象存储/内网的地址),然后:

```bash
chmod +x netokeep-linux-amd64-installer
./netokeep-linux-amd64-installer      # 安装出 nk / nks
rm -f netokeep-linux-amd64-installer
```

安装 SSH 依赖,并把**你 Mac 的公钥**加进容器(这样 Mac 才能免密 ssh 进来):

```bash
# 把下面这行换成你 Mac 上 ~/.ssh/id_ed25519.pub 的内容
read -r -p "Input SSH public key (Enter to skip): " K
[ -n "$K" ] && install -d -m 700 ~/.ssh && touch ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
[ -n "$K" ] && (grep -qxF "$K" ~/.ssh/authorized_keys 2>/dev/null || echo "$K" >> ~/.ssh/authorized_keys)

apt update -y && apt install -y sudo openssh-server
ssh-keygen -A
```

> Mac 上还没有密钥就先在 **Mac** 上生成:`ssh-keygen -t ed25519`,
> 然后 `cat ~/.ssh/id_ed25519.pub` 把内容贴到上面的提问里。

启动服务端:

```bash
nks start
# 默认:-i 7890(容器内 HTTP 代理口) -o 7222(对外转发口)
```

然后到**启智平台控制台**,为容器的 **7222 端口**开一个外部 HTTP 访问链接,记下它,
下文称 `<HTTP_LINK>`(形如 `http://xxx.qizhi.xxx/...`)。

可选:容器侧放行域名在 `~/.config/netokeep/nks_settings.json`,默认已放行
`*.anthropic.com` / `*.claude.ai` / `*.claude.com` 等,Claude Code 够用。

---

## 第 2 步:在 Mac 上启动客户端 `nk`(注意必须加 `-f`)

```bash
chmod +x release/netokeep-darwin-arm64-installer
./release/netokeep-darwin-arm64-installer

# 关键:-f 表示"本机愿意做容器出网的出口"。不加 -f 只能 SSH,容器拿不到外网!
nk start -r <HTTP_LINK> -f
```

可选参数:
- `-s 2222`:本机监听的 SSH 端口(默认 2222)。
- `-p`:让 Mac 再把出网流量套一层本地代理(规则在 `~/.config/netokeep/nk_settings.json`,
  默认 socks5 `localhost:1080`)。**只有你 Mac 自己要走 Clash/VPN 才加**;Mac 直连外网就别加。

确认状态:

```bash
nk status
```

---

## 第 3 步:从 Mac SSH 进容器

```bash
# 如果之前连过、host key 变了,先清一下:
# ssh-keygen -R "[localhost]:2222"
ssh -p 2222 root@localhost
```

进去后你就站在 H100 容器里了。

---

## 第 4 步:在容器内挂代理并运行 Claude Code

**先挂代理**(让容器内一切外网请求走 Mac):

```bash
export ALL_PROXY=http://127.0.0.1:7890
export HTTP_PROXY=http://127.0.0.1:7890
export HTTPS_PROXY=http://127.0.0.1:7890

# 验证容器现在能出网了(这条请求实际是从你 Mac 发出去的):
curl -sS https://api.anthropic.com/ -o /dev/null -w "%{http_code}\n"
```

**安装 Claude Code**(Node 环境;下载也走代理):

```bash
# 容器若没有 node,先装(示例用 nvm,或用容器自带包管理器)
# curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash && . ~/.nvm/nvm.sh && nvm install 20

npm i -g @anthropic-ai/claude-code
```

**运行并登录**:

```bash
claude
```

- Claude Code 会打印一个登录 URL。把它复制到**你 Mac 的浏览器**打开、授权,
  再把回来的 code 粘回容器终端即可(整个 OAuth 流量也经 Mac 出网)。
- 或者直接用 API Key:`export ANTHROPIC_API_KEY=sk-ant-...` 再 `claude`。

> Claude Code 基于 Node,尊重 `HTTPS_PROXY`/`HTTP_PROXY`,所以上面的 export 就够了。
> 想让每次进容器自动挂代理,可把那三行 export 写进容器的 `~/.bashrc`(注意:这会让
> 容器内**所有**程序都走代理)。

搞定,开始在 H100 上用 Claude Code。

---

## 排错

- **`nk start` 连不上**:确认 `<HTTP_LINK>` 是 7222 那个口、容器里 `nks status` 在跑。
- **能 SSH 但容器没网**:99% 是 Mac 端 `nk` 忘了加 `-f`。重启:`nk stop && nk start -r <HTTP_LINK> -f`。
- **某域名连不上(curl 403/连接被拒)**:容器侧 `nks_settings.json` 没放行该域名,加进 `allow` 后 `nks stop && nks start`。
- **SSH 报 host key 变更**:`ssh-keygen -R "[localhost]:2222"` 后重连。
- **长时间挂着后断流/卡死**:见下一节(本次修复点)。

---

## 关于本次修复(v1.2.6 的断线 bug)

原问题:**长时间没有流量时,心跳与重连逻辑冲突,导致两端状态无法对齐**(隧道"连着"但全是
垃圾帧,表现为卡死)。根因是空闲时两端只靠各自不同步的 30s ping 探活,发现掉线的时刻可能相差
近 30s;而服务端只等 16s 就销毁会话,客户端晚到时落到一个全新的 seq=0 会话上,与旧会话永久错位。

修复(`pkg/transport/arwstream.go` 等):
1. **对称探活**:改用 ws ping/pong + 读超时(`pongWait`),两端在 ~25s 内几乎同时判定掉线。
2. **拉长服务端耐心**:16s → 150s,且大于客户端重连总预算,保证重连一定落在仍存活的旧会话上。
3. **兜底防错位**:重连带 `X-Resume` 头;若会话确已销毁,服务端返回 409 拒绝,把"静默错位卡死"
   变成"明确失败"而不是悄悄新建错位会话。

> 改完源码后,记得重新 `make` 并把新的 `nks` 重新部署进容器、`nk` 在 Mac 上重启。
