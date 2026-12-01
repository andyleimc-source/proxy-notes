# 自建独享代理（VPN）完整指南：TMHHost / AWS Lightsail + 软路由或客户端直连二选一

这份指南面向个人独立部署：自己买一台海外 VPS，用 `sing-box` 搭建一套独享出口，不跟陌生人共用 IP，月费大约 ¥35–50。搭好后端后，你可以**二选一**接入方式（也可以家里用软路由、出门用手机客户端，共用同一台服务器）。

多台电脑和云服务器要互相进终端、断线不丢现场，和代理是两件事，见文末「五、多台电脑和云服务器互相登录」。手机上的 Moshi、Redock、Termux 见「六、手机也进同一套」。

## 协议与接入方案怎么选

### 1. 服务端协议栈（统一由 `sing-box` 单进程托管）

| 协议 | 端口 | 特点与定位 | 是否需要域名 |
| --- | --- | --- | --- |
| **VLESS-Reality（主力 / 保底）** | `TCP 443` | 伪装成正常 HTTPS 访问大型站点，抗探测能力强，几乎所有客户端与路由器都能直接跑 | 不需要 |
| **Hysteria2（可选提速）** | `UDP 443` | 基于 QUIC，高延迟或轻微丢包环境下吞吐和首包响应通常更快；使用自签证书加客户端 SHA-256 指纹固定，与 TCP 443 同机共存互不干扰 | 不需要 |

> 建议先跑通 **VLESS-Reality（TCP 443）**；如果晚高峰或大文件下载速度不理想，再按第 2.3 节追加 **Hysteria2（UDP 443）**。两套协议共用一个端口数字（一个 TCP，一个 UDP），互不冲突。

### 2. 接入方式二选一

| 方案 | 适合谁 | 优点 | 需要准备什么 |
| --- | --- | --- | --- |
| **方案 A：客户端直接配节点** | 个人电脑 / 手机使用，经常外出切换网络 | 零额外硬件，10 分钟上手，出门用 5G 或外地 Wi-Fi 也能连 | 手机或电脑安装客户端（Clash Verge Rev / FlClash / v2rayN / Shadowrocket / v2rayNG） |
| **方案 B：软路由 / 科学路由器全屋代理** | 家里或办公室固定使用，设备多（电视、游戏机、多台电脑手机） | 连上 Wi-Fi 即可直出，全屋设备免装软件，也避免本机长期开 TUN 耗电或与终端工具打架 | 一台支持 OpenWrt / iStoreOS 的软路由，或刷好改版梅林固件的华硕路由器 |

---

## 一、购买并初始化服务器（TMHHost 或 AWS Lightsail 二选一）

### 1. 选购建议

| 云厂商 | 适合人群 | 推荐配置与线路 | 必看注意事项 |
| --- | --- | --- | --- |
| **TMHHost**（[官网](https://www.tmhhost.com/)） | 需要支付宝/国内方式付款，希望三网回程相对友好 | 美国洛杉矶 **US 4837** 系列，1 核 / 1 GB 内存 / Ubuntu 22.04 或 24.04 LTS（约 ¥38/月起） | 拿到机器后第一时间修改初始 root 密码并配置 SSH 公钥登录；仅做代理时 1 GB 内存足够 |
| **AWS Lightsail**（[官网](https://lightsail.aws.amazon.com/)） | 有外币信用卡，看重大厂稳定性与大流量包 | 1 GB 内存 / 2 vCPU 套餐（含 2 TB/月流量，约 $5–$7/月），选 **OS Only → Ubuntu 24.04 LTS**，地区按宽带实测选美西俄勒冈（`us-west-2`）、东京或新加坡 | **必做**：Lightsail 自带云防火墙，创建完实例后必须到控制台 **Networking → IPv4 Firewall** 手动放行 `TCP 443`（若启用 Hysteria2 再加放行 `UDP 443`） |

### 2. 登录服务器并做基础初始化

先用你的终端（macOS 终端 / Windows PowerShell）通过 SSH 登录刚买好的服务器，把下面命令中的 `<VPS_IP>` 换成你的真实公网 IP：

```bash
ssh root@<VPS_IP>
# 如果是 AWS Lightsail Ubuntu 镜像，默认用户通常是 ubuntu：
# ssh -i /path/to/LightsailKey.pem ubuntu@<VPS_IP>
```

登录后执行系统更新、检查时钟并开启 TCP BBR 拥塞控制（以下默认以 root 或 `sudo` 执行）：

```bash
# 1. 更新系统并安装基础工具
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl openssl ca-certificates

# 2. 检查系统时间与 NTP 同步（重要：Reality 要求客户端与服务器时间差不超过 90 秒）
timedatectl status

# 3. 开启 TCP BBR（显著改善跨境长链路传输效率）
cat << 'EOF' | sudo tee /etc/sysctl.d/90-bbr.conf
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
EOF
sudo sysctl --system
sysctl net.ipv4.tcp_congestion_control
```

最后一行输出 `net.ipv4.tcp_congestion_control = bbr` 即表示开启成功。

> 安全建议：拿到 VPS 后尽快设置强密码或配置 SSH 公钥认证；如果暂不关密码登录，也请确保密码足够复杂，不要沿用商家邮件里的初始密码。

---

## 二、服务器端部署 sing-box

### 2.1 安装官方 sing-box

使用 SagerNet 官方 APT 仓库安装（自动包含 `systemd` 服务管理）：

```bash
sudo mkdir -p /etc/apt/keyrings
sudo curl -fsSL https://sing-box.app/gpg.key -o /etc/apt/keyrings/sagernet.asc
sudo chmod a+r /etc/apt/keyrings/sagernet.asc
echo "Types: deb
URIs: https://deb.sagernet.org/
Suites: *
Components: *
Enabled: yes
Signed-By: /etc/apt/keyrings/sagernet.asc" | sudo tee /etc/apt/sources.list.d/sagernet.sources
sudo apt update && sudo apt install -y sing-box
sing-box version
```

确认输出版本在 `1.11.0` 及以上（下文配置使用 `sing-box` 1.11+ 的新路由动作语法）。

### 2.2 生成你自己的独立凭据

不要抄网上的示例 UUID 或密钥，自己在服务器上现场生成：

```bash
# 1. 生成 VLESS 用户 UUID
sing-box generate uuid

# 2. 生成 Reality 公私钥对
# 注意区分：PrivateKey 只留在服务器 config.json；PublicKey 填到客户端/路由器
sing-box generate reality-keypair

# 3. 生成 Short ID（8 字节十六进制）
sing-box generate rand --hex 8
```

如果你还需要开启 **可选的 Hysteria2（UDP 443 提速协议）**，继续执行下面命令生成独立密码与自签 ECDSA 证书：

```bash
# 4. 生成 Hysteria2 随机密码
openssl rand -base64 32

# 5. 生成自签 ECDSA 证书（有效期 10 年，无域名需求，CN 填通用占位名即可）
sudo mkdir -p /etc/sing-box
sudo openssl req -x509 -nodes -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
  -keyout /etc/sing-box/hy2.key -out /etc/sing-box/hy2.crt \
  -subj "/CN=proxy.local" -addext "subjectAltName=DNS:proxy.local" -days 3650
sudo chmod 600 /etc/sing-box/hy2.key

# 6. 提取证书 SHA-256 指纹（全小写无冒号），供客户端/路由器校验证书，无需开 allowInsecure
openssl x509 -in /etc/sing-box/hy2.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d ':' | tr '[:upper:]' '[:lower:]'
```

把上面输出的几个值先记在自己的密码管理器或本地备忘里：
- `<YOUR_UUID>`
- `<YOUR_PRIVATE_KEY>`（仅服务器用）
- `<YOUR_PUBLIC_KEY>`（客户端/路由器用）
- `<YOUR_SHORT_ID>`
- 若启用 Hysteria2：`<YOUR_HY2_PASSWORD>` 与 `<YOUR_CERT_SHA256>`

### 2.3 写入服务端配置 `/etc/sing-box/config.json`

#### 基础版（仅 VLESS-Reality TCP 443，推荐先用这版跑通）

执行前把 `<YOUR_UUID>`、`<YOUR_PRIVATE_KEY>`、`<YOUR_SHORT_ID>` 替换成第 2.2 节生成的值：

```json
{
  "log": {
    "level": "warn",
    "timestamp": true
  },
  "inbounds": [
    {
      "type": "vless",
      "tag": "vless-in",
      "listen": "::",
      "listen_port": 443,
      "users": [
        {
          "uuid": "<YOUR_UUID>",
          "flow": "xtls-rprx-vision"
        }
      ],
      "tls": {
        "enabled": true,
        "server_name": "aws.amazon.com",
        "reality": {
          "enabled": true,
          "handshake": {
            "server": "aws.amazon.com",
            "server_port": 443
          },
          "private_key": "<YOUR_PRIVATE_KEY>",
          "short_id": [
            "<YOUR_SHORT_ID>"
          ]
        }
      }
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "rules": [
      {
        "ip_is_private": true,
        "action": "reject"
      }
    ],
    "final": "direct"
  }
}
```

> 说明：`route.rules` 中配置了 `ip_is_private: true -> action: reject`，可以防止代理被用来探测服务器所在内网或回环端口；这里使用的是 `sing-box` 1.11+ 的 `action` 语法，不需要再写旧版的 `block` 出站。

#### 可选提速增量配置（加装 Hysteria2 UDP 443）

如果想在同一台机器同时开启 Hysteria2，只需要把下面这段对象追加进上面 `inbounds` 数组中（与 `vless-in` 并列，用英文逗号隔开）：

```json
{
  "type": "hysteria2",
  "tag": "hy2-in",
  "listen": "::",
  "listen_port": 443,
  "users": [
    {
      "password": "<YOUR_HY2_PASSWORD>"
    }
  ],
  "tls": {
    "enabled": true,
    "certificate_path": "/etc/sing-box/hy2.crt",
    "key_path": "/etc/sing-box/hy2.key"
  }
}
```

### 2.4 校验配置、放行防火墙并启动服务

```bash
# 1. 收紧配置权限并检查语法（必须返回无报错）
sudo chmod 600 /etc/sing-box/config.json
sudo sing-box check -c /etc/sing-box/config.json

# 2. 如果服务器启用了系统防火墙 ufw，先确保 SSH 22 放行，再放行 443 端口
# （AWS Lightsail 还需在网页控制台 Networking -> IPv4 Firewall 同步放行）
if sudo ufw status | grep -q "Status: active"; then
  sudo ufw allow 22/tcp
  sudo ufw allow 443/tcp
  # 若启用了 Hysteria2，补一行：
  # sudo ufw allow 443/udp
fi

# 3. 启动并设为开机自启
sudo systemctl enable --now sing-box
sudo systemctl status sing-box --no-pager

# 4. 确认 443 端口已开始监听
sudo ss -tulnp | grep sing-box
```

看到 `active (running)` 且 `ss` 输出里有 `*:443`，服务端就部署完成了。

### 2.5 整理给客户端 / 路由器用的地址与配置

把下面模板里的占位符替换成你自己的参数（下文 `203.0.113.10` 或 `<YOUR_VPS_IP>` 换成你的 VPS 公网 IP）。

#### 方式 1：通用分享链接（给 v2rayN / v2rayNG / Shadowrocket / OpenWrt PassWall 等导入）

VLESS-Reality 链接（整行复制，不要换行）：

```text
vless://<YOUR_UUID>@<YOUR_VPS_IP>:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=aws.amazon.com&fp=chrome&pbk=<YOUR_PUBLIC_KEY>&sid=<YOUR_SHORT_ID>&type=tcp#My-VPS-Reality
```

如果同时启用了 Hysteria2，对应链接格式为：

```text
hysteria2://<YOUR_HY2_PASSWORD>@<YOUR_VPS_IP>:443/?sni=proxy.local&pinSHA256=<YOUR_CERT_SHA256>#My-VPS-HY2
```

#### 方式 2：纯 ASCII 的 Clash / Mihomo YAML 配置（给 Clash Verge Rev / FlClash / OpenClash 导入）

> 注意：节点名称、策略组名称故意使用纯英文/ASCII 字符，因为部分客户端（如 FlClash）对非 ASCII 字符解析不兼容。

```yaml
mixed-port: 7897
allow-lan: false
mode: rule
log-level: info

proxies:
  - name: "My-VPS-Reality"
    type: vless
    server: 203.0.113.10
    port: 443
    uuid: "<YOUR_UUID>"
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: aws.amazon.com
    reality-opts:
      public-key: "<YOUR_PUBLIC_KEY>"
      short-id: "<YOUR_SHORT_ID>"
    client-fingerprint: chrome

  # 若服务端同时启用了 Hysteria2，可取消以下注释并在下方 Proxy 组里加上 "My-VPS-HY2"
  # - name: "My-VPS-HY2"
  #   type: hysteria2
  #   server: 203.0.113.10
  #   port: 443
  #   password: "<YOUR_HY2_PASSWORD>"
  #   sni: proxy.local
  #   fingerprint: "<YOUR_CERT_SHA256>"
  #   skip-cert-verify: false

proxy-groups:
  - name: "Proxy"
    type: select
    proxies:
      - "My-VPS-Reality"
      # - "My-VPS-HY2"

rules:
  - GEOIP,LAN,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
```

---

## 三、接入方式二选一（按自己的设备选一条走）

> 如果你只想在自己的手机和电脑上用，走 **方案 A**；如果你想让家里或办公室连上 Wi-Fi 的所有设备免客户端直接上网，走 **方案 B**。

### 方案 A：直接配置到手机 / 电脑客户端（零硬件，最快上手）

#### A1. 电脑端（macOS / Windows）

1. **Clash Verge Rev 或 FlClash（推荐，支持全平台）**：
   - 本地新建一个文本文件（例如 `my-vps.yaml`），把第 2.5 节的 Clash YAML 粘贴进去并填好你自己的 IP、UUID、`public-key` 和 `short-id`。
   - 打开 Clash Verge Rev →「订阅 / Profiles」→「新建（本地文件）」或直接拖入该 YAML 文件，**点击选中它使之生效**。
   - 在主界面开启 **系统代理**（日常浏览器够用）；如果要让命令行终端、部分桌面软件也走代理，再按需开启 **TUN 模式**。
   - 进阶参考：如何避免国内/系统更新流量偷跑代理流量，见 [Clash Verge 白名单改造](../clash-verge-whitelist/)；TUN 与系统代理差异见 [Clash Verge TUN vs 系统代理](../clash-verge-tun-vs-system-proxy.md)。
2. **v2rayN（Windows 用户可选）**：
   - 复制第 2.5 节的 `vless://...`（或 `hysteria2://...`）整行链接。
   - 打开 v2rayN，按 `Ctrl + V` 直接导入节点，选中后按 `Enter` 设为活动服务器。
   - 底部路由选「绕过大陆」，开启系统代理（或 TUN）即可。

#### A2. 手机端（iOS / Android）

- **iOS**：
  - **Shadowrocket（小火箭）**：把 `vless://`（或 `hysteria2://`）链接复制到剪贴板，打开小火箭会自动弹窗提示导入，全局路由选「配置」，打开顶部开关。
  - **Stash**：直接导入第 2.5 节的 Clash YAML 文件或私密订阅地址。
- **Android**：
  - **v2rayNG**：复制 `vless://` 链接 → 右上角 `+` →「从剪贴板导入」→ 选中节点 → 设置里的预定义规则选「绕过局域网及中国大陆地址」，点右下角连接。
  - **FlClash / Clash Meta for Android**：直接导入纯 ASCII 的 Clash YAML 文件并启用。

> 多设备同步小贴士：如果不想每次修改都在每台设备重新导文件，可以把填好凭据的 YAML 上传到带随机私密路径的对象存储或私有静态地址当订阅 URL；但**绝对不要**把包含真实 IP 和密钥的配置文件传到公开 GitHub 仓库。

---

### 方案 B：软路由 / 科学路由器全屋透明代理（连 Wi-Fi 即直出）

#### B1. 通用软路由（OpenWrt / iStoreOS，适用 x86 小主机、NanoPi R2S/R4S/R5S 等）

**先确定物理接法（二选一）：**
- **主路由模式**（有至少 2 个网口）：光猫改桥接或 DHCP → 接软路由 `WAN` 口 → 软路由 `LAN` 口接交换机或无线 AP（原无线路由器改为 AP 模式），所有连网设备自动经过软路由。
- **旁路由模式**（不想拆现有 Wi-Fi 网络）：软路由只需接一根网线到现有主路由器的 `LAN` 口，把软路由 LAN IP 设为同网段空闲地址（如主路由 `192.168.1.1`，旁路由 `192.168.1.2`），**关闭旁路由的 DHCP 服务**；然后把需要直出的手机/电脑网关和 DNS 手动设为 `192.168.1.2`（或在主路由 DHCP 设置里统一下发）。

**导入节点（插件任选其一）：**
- **PassWall / PassWall 2 / HomeProxy（轻量推荐）**：
  1. 进入插件的「节点列表」→「添加 / 通过链接导入」，粘贴第 2.5 节的 `vless://`（或 `hysteria2://`）链接。
  2. 在主设置页选中该节点作为 TCP/UDP 主节点，代理模式选「大陆白名单 / 绕过中国大陆」，开启 DNS 防污染（ChinaDNS-NG / 远程 DNS 转发）。
  3. 勾选「启用」并「保存并应用」。
- **OpenClash**：
  1. 进入 OpenClash →「配置文件管理」→ 上传第 2.5 节的 Clash YAML（或填入你的私密订阅地址）。
  2. 运行模式选 `Fake-IP` 或 `Redir-Host`，规则保留国内直连、国外代理，点击启动。

#### B2. 华硕梅林改版固件路由器（如 RT-AC86U 等）

如果你使用的是支持软件中心的 **Koolshare / Koolcenter 改版梅林固件**（原厂固件不支持安装第三方科学上网插件）：

1. 在后台「系统管理 → 系统设置」开启 `LAN only` SSH，安装轻量插件 **FancySS Lite**（对 512MB 内存机型最友好，内置 `xray-core + chinadns-ng`，原生支持 VLESS-Reality 和 Hysteria2）。
2. 把第 2.5 节生成的 `vless://` 链接做 Base64 编码后通过 FancySS 离线批量导入（或直接在插件节点管理页手动填入参数）。
3. 启用插件，模式选 **大陆白名单模式**（国内直连、海外走代理），并开启 **DNS 劫持**，防止局域网设备写死公共 DNS 绕过分流。
4. 完整命令行安装与导入脚本见同仓库文档：[RT-AC86U 从零配置 FancySS Lite + VLESS-Reality](../asus-fancyss-router/ac86u-vless-reality-setup.md)。

**华硕梅林路由器实战避坑要点：**
- **Hysteria2 内核与架构**：若在路由器上开启 Hysteria2，建议使用新版官方 `xray-core`，避免部分旧版本在路由器 `1055` 端口出现 HY2 UDP DNS 查询超时；64 位 ARM 机型（如 `aarch64`）尽量使用原生 `linux/arm64` 核心，可显著降低 CPU 占用并提升吞吐。
- **FancySS 填 Hysteria2 速率别留空**：部分版本的 FancySS 校验表单要求速率字段必须是数字；使用 BBR 拥塞控制时显式填 `0`，使用 Brutal 时填实际带宽上限（例如上行 `20`、下行 `100`），避免校验失败导致插件退出。
- **主备建议**：建议把 VLESS-Reality（TCP 443）保留为备用节点；万一所在宽带或运营商临时限速/阻断 UDP 443，可随时无缝切回 TCP。

#### B3. 切到软路由后，电脑 / 手机端必查的 3 件事

很多时候路由器已经通了，但电脑还是打不开外网或速度异常，多半是设备本机遗留了旧代理配置：

1. **彻底关掉本机代理软件和 TUN 模式**：注意在 Clash Verge 等软件里，关闭「系统代理」并不代表关闭了 **TUN 虚拟网卡**。切到软路由后要把 TUN 和系统代理一并关闭并保存。
2. **检查 Wi-Fi DNS 是否被写死**：部分代理软件退出后会在网卡上残留 `114.114.114.114` 等国内 DNS，导致海外域名被污染。
   - macOS 检查：`networksetup -getdnsservers "Wi-Fi"`
   - 恢复由路由器自动分配：`networksetup -setdnsservers "Wi-Fi" Empty`
3. **检查命令行终端代理环境变量**：如果浏览器正常但终端报 `Connection refused`（连不上 `127.0.0.1:7897`），清理 shell 配置里写死的 `http_proxy` / `https_proxy` / `all_proxy`，或改成先探测本地端口监听再导出；当前窗口可执行 `unset http_proxy https_proxy all_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY`。

---

## 四、验收清单与排障速查

### 1. 4 步验收清单

- [ ] **出口 IP 验证**：在连上代理的设备访问 `https://api.ipify.org`，返回的必须是你自己的 VPS 公网 IP。
- [ ] **海外连通性验证**：访问 Google、GitHub，或用终端执行 `curl -i https://www.google.com/generate_204` 返回 `HTTP/2 204`。
- [ ] **国内直连验证**：访问百度或国内网站测速，延迟和下载速度应与本地宽带直连一致（不应绕道美国再回国）。
- [ ] **下载与协议对比**：若日常开启的 VLESS-Reality 在晚高峰偏慢，再尝试启用 Hysteria2（UDP 443）做同源对比，择优为主、另一条作备用。

### 2. 常见故障排查表

| 现象 | 常见原因 | 处理方法 |
| --- | --- | --- |
| 完全连不上 `443` 端口 | AWS Lightsail 控制台防火墙没放行，或服务器 `ufw` 没放行，或 `443` 被 nginx/apache 占用 | 到云厂商防火墙面板放行 `TCP 443`（HY2 再放 `UDP 443`）；在服务器跑 `ss -tulnp \| grep :443` 确认监听者是 `sing-box` |
| Reality 握手失败 / 超时 | 客户端填了 `PrivateKey`（填反了）、`short_id` 或 `sni` 不匹配，或服务器时间不准 | 核对客户端填的是 `PublicKey`；检查 `timedatectl status`，确保时间误差在 90 秒内 |
| 浏览器能上外网，终端报错连不上 `127.0.0.1:7897` | 终端残留了旧的本地代理环境变量 | `unset` 掉代理环境变量，或打开新的终端窗口，参考第 3 节清理 shell 配置 |
| 路由器显示已连接，但设备打不开外网 | 设备本机仍开着 Clash TUN，或系统 Wi-Fi DNS 写死了国内 DNS | 关闭本机 TUN 与系统代理，把 Wi-Fi DNS 改回 DHCP 自动获取 |
| Hysteria2 偶尔断流或某处 Wi-Fi 连不上 | 部分企业网/运营商对 UDP 443 限速或阻断（QoS） | 切回 **VLESS-Reality（TCP 443）** 即可稳定兜底 |

### 3. 安全与日常维护提醒

- **绝不公开凭据**：不要把带真实 IP、UUID、密码或 `PublicKey` 的 `vless://` 链接和 YAML 文件上传到公开 GitHub 仓库或公开图床。
- **妥善保管私钥**：Reality `PrivateKey` 和 `/etc/sing-box/hy2.key` 永远只留在服务器本机，权限保持 `600`。
- **定期更新**：每隔几周登录服务器运行一次 `sudo apt update && sudo apt upgrade -y`，保持系统安全补丁与 `sing-box` 为较新版本。

---

## 五、多台电脑和云服务器互相登录（断线不丢现场）

上面几节解决的是「流量从哪出去」。这一节解决的是「人在手机、家里、公司、云服务器之间，怎么进同一套终端」。命令名可以自己起，下面用 `gom`、`home`、`work` 举例。

三条路，按你人在哪选：

| 你在哪 | 怎么进 | 断网会怎样 |
| --- | --- | --- |
| 电脑已经在 Tailscale 内网里 | 直接 `ssh` 对方的 Tailscale 地址 | 普通 SSH，断了就掉 |
| 手机在国内，Tailscale 中继连不上 | 先到一台国内跳板机，再由跳板进其他机器 | 用普通 SSH 会掉；用下面的 `gom` 不掉 |
| 网很抖（地铁、公司无线） | `gom`：mosh 进跳板，并挂上同一个 tmux | 网络回来后，现场还在 |

`gom` 并不在机器之间跳。它只做一件事：用 mosh 进跳板机，接上名为 `main` 的 tmux；没有就新建。真正进家里或公司那台电脑，是进了跳板之后再敲短命令。

### 1. 每台机器做一次

1. 所有要互访的电脑、跳板、海外 VPS 装 [Tailscale](https://tailscale.com/)，登同一个账号。跳板也要进这张网，否则它到不了只开内网的电脑。
2. 每台生成自己的钥匙，只把公钥互相写进 `~/.ssh/authorized_keys`。私钥不要拷来拷去。Mac 要打开「系统设置 → 通用 → 共享 → 远程登录」。
3. 公钥登录试通之后，再关密码登录。云厂商控制台留着，防止钥匙配错把自己锁在外面。
4. 装 `mosh` 和 `tmux`。Mac 用 Homebrew 时，给 mosh 写死服务端路径，否则远程登录时找不到：

```bash
mosh <用户>@<地址> --server=/opt/homebrew/bin/mosh-server
```

5. 海外机器的 SSH 不要对公网开放。防火墙默认拒绝入站，只放行两处的 `TCP 22`：Tailscale 网卡，以及跳板机的公网 IP。跳板机自己还要放行 mosh 的 UDP（默认 `60000:61000`），因为 `gom` 是从公网进来的。

```bash
# 海外机器上
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw allow from <跳板公网IP> to any port 22 proto tcp
sudo ufw default deny incoming
sudo ufw enable

# 只在跳板机上，给 gom 用
sudo ufw allow 22/tcp
sudo ufw allow 60000:61000/udp
```

### 2. 在自己常用的电脑上写短命令

把下面放进 `~/.zshrc`（Windows 的 Git Bash、安卓 Termux 的 `~/.bashrc` 同样能用）。尖括号里换成你自己的用户名和地址：

```bash
JUMP=<跳板用户>@<跳板公网IP>
HOME_MAC=<家里用户>@<家里的 Tailscale IP>
WORK_MAC=<另一台用户>@<另一台的 Tailscale IP>

alias jump="ssh $JUMP"
alias home="ssh $HOME_MAC"
alias work="ssh $WORK_MAC"

# 网不稳时进跳板，回到同一个 tmux。没有 main 就新建。
gom() {
  mosh "$JUMP" -- sh -c 'tmux attach -t main 2>/dev/null || tmux new-session -s main'
}
```

本机自己管 tmux，可以用这几个短命令：

```bash
alias t=tmux
ta() { tmux attach ${1:+-t "$1"} || tmux new-session ${1:+-s "$1"}; }
tn() { tmux new-session -s "${1:?要给会话起个名字}"; }
tl() { tmux list-sessions; }
tk() { tmux kill-session -t "${1:?要指定会话名}"; }
```

手机 SSH 客户端连不上 Tailscale 时，用跳板转一次。`~/.ssh/config`：

```
Host jump
  HostName <跳板公网IP>
  User <跳板用户>

Host home
  HostName <家里的 Tailscale IP>
  User <家里用户>
  ProxyJump jump
```

电脑自己已经在 Tailscale 里时，把 `ProxyJump` 那行拿掉，直接连，少绕一跳。

### 3. 在跳板机上写「进某一台」的命令

跳板机的 `~/.bashrc` 里，每台机器抄一组。下面以家里那台为例，前缀用 `h`。另一台把 `h` 换成 `w`，地址换成那一台。

```bash
HOME_MAC=<家里用户>@<家里的 Tailscale IP>
MOSH_SERVER=/opt/homebrew/bin/mosh-server   # Linux 上改成 mosh-server 的实际路径

home()  { ssh -t "$HOME_MAC"; }
mhome() { mosh "$HOME_MAC" --server="$MOSH_SERVER"; }
ht()    { ssh -t "$HOME_MAC" "tmux new-session -s ${1:-main}"; }
hta()   { ssh -t "$HOME_MAC" "tmux attach -t '${1:-main}' || tmux new-session -s '${1:-main}'"; }
htn()   { ssh -t "$HOME_MAC" "tmux new-session -s '${1:?要给会话起个名字}'"; }
htl()   { ssh "$HOME_MAC" "tmux list-sessions"; }
htk()   { ssh "$HOME_MAC" "tmux kill-session -t '${1:?要指定会话名}'"; }
```

常用顺序：手机或任何一台电脑敲 `gom`，进跳板的 `main`。然后在跳板里敲 `hta` 接回家里那台已有的 tmux，或 `htn 名字` 新开一个。人换到另一台电脑，再敲一次 `gom`，进的是同一个跳板现场。

目录跳转不必做进这套命令。对方装了 [zoxide](https://github.com/ajeetdsouza/zoxide) 的话，在跳板里 `ssh` 过去执行 `z 关键词` 即可。

### 4. 验收

在每一台发起方上各做一遍，不要用一台成功代表全部成功：

- [ ] `ssh` 对方 Tailscale 地址，能执行 `hostname`
- [ ] 跳板机上敲 `home`、`hta`，能进对方的 tmux
- [ ] 拔掉 Wi-Fi 再连上，`gom` 里的输入还在；普通 `ssh` 对照一下，确认掉线的是 SSH 不是 mosh
- [ ] `tmux list-sessions` 能看到 `main`

### 5. 踩过的坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `tailscale ping` 通，SSH 一直卡住 | ping 是 Tailscale 自己在答，不代表 22 端口通 | 用 `nc -vz <Tailscale IP> 22` 或直接 SSH 测。一台机器不要同时跑两个 Tailscale（例如图形版再加一个命令行版），会有两个地址，写死的那个可能是死的 |
| `gom` 报 `No route to host` | mosh 第一步仍要连跳板的 `TCP 22`，这一步就失败了 | 先查本机到跳板的网络，不要去改 tmux |
| mosh 连上马上断，或一直等 UDP | 跳板没放行 UDP `60000:61000`，或当前 Wi-Fi 禁了 UDP | 放行端口；公司网禁 UDP 时退回 `ssh` 进跳板，能进但断网会掉 |
| 远程敲 `tmux` 说找不到命令 | 非交互 SSH 没有 Homebrew 的路径 | 命令里写全路径，例如 `/opt/homebrew/bin/tmux` |
| `tmux` 报 `server exited unexpectedly` | 服务已经死了，套接字还留着 | 确认没有要留的现场后，再结束那个 tmux 进程并删掉套接字。这一步会清掉这台机器上所有 tmux 会话 |
| 每次 mosh 都自动进 tmux，手机经常被挤掉 | 不需要 | 只有 `gom` 这种明确要保住现场的入口才挂 tmux，普通 mosh 别绑 |

不要把真实 IP、私钥、Tailscale 登录链接写进这个公开仓库。地址只留在各自机器的 shell 配置里。

---

## 六、手机也进同一套（Moshi、Redock、Termux）

第五节的 `gom` 写在电脑的 shell 里。手机没有那份配置，要单独做一次，做完进的是跳板机上同一个 tmux 会话 `main`。

三款工具分工不同：

| 工具 | 装在哪 | 在这套里怎么用 |
| --- | --- | --- |
| [Moshi](https://apps.apple.com/app/moshi-ssh-mosh-terminal/id6757859949) | iPhone、iPad | App 里建主机，用自己生成的公钥，协议选 Mosh，再进会话 `main` |
| [Redock](https://redock.dev/zh) | iPhone、iPad、安卓 | 先用 SSH 钥匙跑通，再把连接方式改成 Mosh，用它自带的 tmux 入口回到 `main` |
| [Termux](https://termux.dev/) | 安卓 | 手机上就是一个 shell，装好 `mosh` 后可以像电脑一样敲 `gom` |

每台手机单独一把钥匙，备注里写设备名，例如 `moshi-iphone`、`redock-pixel`、`termux-phone`。手机丢了，只从跳板的 `authorized_keys` 删掉那一行。私钥不要导出，也不要几台共用一把。

跳板已经按第五节放行 `TCP 22` 和 UDP `60000:61000`，并装了 `mosh`、`tmux`。手机只连跳板的公网地址，不必在手机上再开 Tailscale。安卓通常同时只能跑一个 VPN，手机已经有代理 VPN 时，不要再装官方 Tailscale App 去抢这个名额。

### 1. 公钥怎么加到跳板

在已经能登录跳板的电脑上执行。尖括号换成你的用户和地址。把手机给的整行公钥贴进去，然后按一次回车，再按 `Ctrl-D`：

```bash
ssh <跳板用户>@<跳板公网IP> 'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'
```

公钥必须是单独一行，以 `ssh-ed25519` 开头。第一次连接时，手机上看到的主机指纹要和跳板上这一行一致，对上再信任：

```bash
ssh <跳板用户>@<跳板公网IP> 'ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub'
```

### 2. Moshi（iPhone / iPad）

1. 打开 Moshi，添加跳板：地址填公网 IP，端口 `22`，用户名填跳板登录名。
2. 在 Moshi 里新建一把 Ed25519 钥匙，备注写这台设备的名字，复制它显示的公钥。私钥留在手机里。
3. 按上一小节把公钥追加到跳板，把这台主机的登录方式从密码改成这把钥匙。
4. 连接协议选 Mosh。先用钥匙连上一次，再切 Mosh。公司网或蜂窝网把 UDP 拦掉时，Mosh 会失败，这时留在 SSH，能进，但切网会掉。
5. 连上后在 Moshi 的 tmux 列表里选 `main`。没有就新建一个叫 `main` 的会话。之后电脑敲 `gom`、这台手机再打开，进的是同一个现场。

每台 iPhone、iPad 各做一遍。钥匙备注分开，例如 `moshi-iphone`、`moshi-ipad`。

### 3. Redock（iPhone / iPad / 安卓）

官方步骤见 [SSH 认证](https://redock.dev/zh/guide/ssh-keys)、[Mosh](https://redock.dev/zh/guide/mosh)、[tmux](https://redock.dev/zh/guide/tmux)。融进这套时只改这几处：

1. 新建 Host。地址、端口 `22`、用户名与跳板一致。认证选 SSH Key，点 Generate Key，复制公钥，按第 1 小节追加到跳板。
2. 先用 SSH 连一次，确认不是密码、也不是钥匙口令的问题。
3. 编辑这个 Host，Connection Mode 改为 Mosh，再连一次。若提示 Mosh fallback，就是 UDP 没通，先看跳板防火墙，不要改钥匙。
4. 用 Redock 自带的 tmux 入口进入或新建名为 `main` 的会话。长任务放在这个会话里，手机锁屏后回来还在。
5. 想少打字，做一条 Action 或 Snippet，内容就是：

```bash
tmux attach -t main 2>/dev/null || tmux new-session -s main
```

这和电脑上的 `gom` 是同一件事。Redock 没有名为 `gom` 的命令，点这条动作即可。

### 4. Termux（安卓，可以真的敲 gom）

Termux 建议从 [F-Droid](https://f-droid.org/packages/com.termux/) 或 Google Play 装，两处签名不同，不要混装，也不要为了换来源卸掉已有数据。

在 Termux 里：

```bash
pkg update
pkg install -y openssh mosh
ssh-keygen -t ed25519 -C termux-phone
cat ~/.ssh/id_ed25519.pub
```

把打出来的那一行按第 1 小节加到跳板。然后写入 `~/.bashrc`（地址换成你的）：

```bash
JUMP=<跳板用户>@<跳板公网IP>

gom() {
  termux-wake-lock 2>/dev/null
  mosh "$JUMP" -- sh -c 'tmux attach -t main 2>/dev/null || tmux new-session -s main'
}
```

关掉这个 Termux 会话再开一个，敲 `gom`。应进入跳板的 tmux，`tmux display-message -p '#S'` 显示 `main`。

`termux-wake-lock` 用来在锁屏时尽量保住这条 mosh。它来自单独的 Termux:API 插件，没装时这行会被忽略，`gom` 仍然能连，只是锁屏后系统可能把 Termux 冻住。装了插件再执行一次 `pkg install -y termux-api`。

Termux 里也可以照第五节写 `home`、`work`。那些命令是在跳板的 shell 里敲的，不是在 Termux 本地敲的。本地只需要 `gom`。

### 5. 验收

- [ ] 三台设备各自用自己的公钥登录，密码登录已经关掉之后仍然能进
- [ ] Moshi、Redock 进的会话名是 `main`
- [ ] Termux 里敲 `gom` 进同一个 `main`
- [ ] 手机切一次 Wi-Fi 和蜂窝，Mosh 的画面还在；SSH 对照会掉
- [ ] 从 `authorized_keys` 删掉其中一行后，只有那一台手机进不去

| 现象 | 处理 |
| --- | --- |
| 公钥登录被拒绝 | 看那一行有没有被折断，`~/.ssh` 是不是 `700`，`authorized_keys` 是不是 `600`，用户名是不是跳板系统用户 |
| App 里 Mosh 失败、SSH 成功 | 跳板 UDP `60000:61000` 或云厂商安全组没放行，或当前网络禁 UDP |
| Termux 敲 `gom` 没反应 | 新开一个会话再敲。`command -v mosh` 没有输出就是没装上 |
| 两台手机抢同一个画面 | 正常。都挂在 `main` 上时，后连上的会看到同一块屏幕。要各看各的，就另开一个会话名 |
