# 前置 VPS 中转 + Google Cloud (GCP) 俄勒冈永久免费（$0/月）纯净 AI 落地机搭建教程

> **适用场景**：手里已经有一台普通海外 VPS（如美国洛杉矶 / 日本 / 新加坡等，IP 容易被 Google / Gemini 拒登或弹验证），想配合 **Google Cloud Always Free（永久免费套餐）** 零成本搭一台**谷歌自家北美原生 IP 落地机**，专门用于访问 Google / Gemini / AI Studio 等服务。
>
> **安全提示**：本文所有 IP、UUID、密钥均已替换为 `<占位符>`，请按你的实际环境填写，切勿将自己的真实凭据公开外传。

---

## 一、核心架构与 3 条“保命防扣费红线”

### 架构路径
- **Google / Gemini / AI 服务**：`本机 → 前置中转 VPS (<RELAY_IP>) → GCP 俄勒冈落地机 (<GCP_IP>) → Google`
- **其余海外流量（GitHub / YouTube / 网页等）**：`本机 → 前置中转 VPS (<RELAY_IP>) → 目标网站`（不消耗 GCP 200GB 免费流量）
- **国内流量 / 局域网**：`DIRECT` 直连

### 建机前必看 3 条防扣费红线（踩错任意一条都会扣美元）
1. **地区只能三选一**：`us-west1`（俄勒冈，推荐，离美西最近）、`us-central1`（爱荷华）、`us-east1`（南卡）。选日本/新加坡/台湾等地区直接收费。
2. **硬盘和网络绝对不能用默认项**：
   - 机型必须为 **`e2-micro`**（每个结算账号每月仅免费 1 台）；
   - 系统盘必须 **≤ 30 GB** 且类型显式选 **`pd-standard`（标准永久性磁盘，不能选默认 SSD）**；
   - 网络层级必须显式选 **`STANDARD`（标准层）**，每月送 **200 GiB** 免费出站流量（默认高级层只送 1 GB）；
   - 使用临时动态外部 IPv4，**不要保留静态 IP**。
3. **绝对不要从中国大陆宽带直连 GCP！**
   - GCP 200 GiB 免费出站池**不包含发往中国大陆的流量**（直连中国大陆会按高价单独计费）。
   - 必须通过海外前置机链式转发，且在 GCP 防火墙里**锁死只允许前置机 IP 连入代理端口**。

---

## 二、第 1 步：开通 GCP 结算并设置 $1 美元预算告警

1. 登录 [Google Cloud Console](https://console.cloud.google.com/)，绑定一张 **Visa / Mastercard 外币信用卡**开通结算账号（Billing Account）。
   - *注*：新账号送的 $300 赠金到期后清零，但只要机器严格符合 Always Free 规格，赠金过期后依然是 **$0/月**，不会被回收。
2. **先加一道兜底保险**：在左侧菜单进入 **结算（Billing）→ 预算和提醒（Budgets & alerts）→ 创建预算**：
   - 名称：`always-free-1usd-alert`
   - 范围：整个结算账号 / 所有服务
   - 目标金额：指定金额 **`1`** 美元（`$1.00`）
   - 阈值：默认 `50%` / `90%` / `100%`（实际支出），勾选向结算管理员发送邮件提醒 → 完成。

---

## 三、第 2 步：在 Cloud Shell 一键建机并锁死防火墙

点击 GCP 控制台右上角的 **`>_`（激活 Cloud Shell）**，等底部命令行就绪后依次执行以下命令。

> 执行前请先替换两个占位符：
> - `<YOUR_SSH_PUBKEY>`：你的 SSH 公钥（例如 `ssh-ed25519 AAAA... user@host`）
> - `<RELAY_IP>`：你的前置中转 VPS 的公网 IPv4 地址

### 1. 开启 Compute Engine API
```bash
gcloud services enable compute.googleapis.com
```

### 2. 创建严格锁死 Always Free ($0/月) 的俄勒冈虚拟机
```bash
gcloud compute instances create ai-landing-usw1 \
  --zone=us-west1-b \
  --machine-type=e2-micro \
  --image-family=ubuntu-2404-lts-amd64 \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size=30GB \
  --boot-disk-type=pd-standard \
  --network-tier=STANDARD \
  --tags=ai-landing \
  --metadata=ssh-keys="ubuntu:<YOUR_SSH_PUBKEY>"
```

### 3. 创建防火墙规则（仅放行前置机 IP 访问落地端口 `2053`）
```bash
gcloud compute firewall-rules create allow-relay-landing \
  --direction=INGRESS \
  --priority=1000 \
  --network=default \
  --action=ALLOW \
  --rules=tcp:2053 \
  --source-ranges=<RELAY_IP>/32 \
  --target-tags=ai-landing
```
> 这样即使配置写错或端口被扫，也**绝不会**有中国大陆直连流量进入 `2053` 端口。

### 4. 二次核验规格并记下公网 IP（`<GCP_IP>`）
```bash
gcloud compute instances describe ai-landing-usw1 --zone=us-west1-b \
  --format="table(name,zone.basename(),machineType.basename(),disks[0].diskSizeGb,networkInterfaces[0].accessConfigs[0].natIP,networkInterfaces[0].accessConfigs[0].networkTier)"
```
核对输出必须为：`us-west1-b` / `e2-micro` / `30` / `STANDARD`，并记下输出的 `NAT_IP`（下文记为 `<GCP_IP>`）。

---

## 四、第 3 步：通过前置机跳板登录 GCP，部署 `sing-box`（VLESS+Reality）

为了避免产生中国大陆方向出站流量，**建议始终通过前置机跳板 SSH 登录 GCP**：
```bash
ssh -i <你的私钥路径> -J root@<RELAY_IP> ubuntu@<GCP_IP>
```

登录后，一次性粘贴执行以下部署脚本（完成：**BBR+FQ 加速 + 1GB Swap + 官方 `sing-box` + 自动生成 VLESS+Reality 凭据 + systemd 自启**）：

```bash
set -euo pipefail

echo "=== 1. 开启 BBR + FQ 与 1GB Swap ==="
sudo modprobe tcp_bbr
echo "tcp_bbr" | sudo tee /etc/modules-load.d/bbr.conf >/dev/null
sudo tee /etc/sysctl.d/99-gcp-landing.conf >/dev/null << 'EOF'
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_slow_start_after_idle = 0
net.ipv4.tcp_mtu_probing = 1
net.ipv4.tcp_fastopen = 3
net.core.rmem_max = 8388608
net.core.wmem_max = 8388608
net.ipv4.tcp_rmem = 4096 131072 8388608
net.ipv4.tcp_wmem = 4096 65536 8388608
vm.swappiness = 10
EOF
sudo sysctl --system >/dev/null

if [ ! -f /swapfile ]; then
    sudo dd if=/dev/zero of=/swapfile bs=1M count=1024 status=none
    sudo chmod 600 /swapfile
    sudo mkswap /swapfile >/dev/null
    sudo swapon /swapfile
    grep -q '/swapfile' /etc/fstab || echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab >/dev/null
fi

echo "=== 2. 安装官方 sing-box ==="
SB_VER="1.11.4"
curl -fsSL "https://github.com/SagerNet/sing-box/releases/download/v${SB_VER}/sing-box-${SB_VER}-linux-amd64.tar.gz" -o /tmp/sb.tar.gz
tar -xzf /tmp/sb.tar.gz -C /tmp
sudo install -m 755 "/tmp/sing-box-${SB_VER}-linux-amd64/sing-box" /usr/local/bin/sing-box
rm -rf /tmp/sb.tar.gz "/tmp/sing-box-${SB_VER}-linux-amd64"

echo "=== 3. 生成 VLESS + Reality 配置 (TCP 2053) ==="
sudo mkdir -p /etc/sing-box
UUID=$(cat /proc/sys/kernel/random/uuid)
KP=$(/usr/local/bin/sing-box generate reality-keypair)
PRIV_KEY=$(echo "$KP" | awk '/PrivateKey:/ {print $2}')
PUB_KEY=$(echo "$KP" | awk '/PublicKey:/ {print $2}')
SHORT_ID=$(openssl rand -hex 4)

sudo tee /etc/sing-box/config.json >/dev/null << EOF
{
  "log": {
    "level": "warn",
    "timestamp": true
  },
  "inbounds": [
    {
      "type": "vless",
      "tag": "vless-reality-2053",
      "listen": "::",
      "listen_port": 2053,
      "users": [
        {
          "uuid": "${UUID}",
          "flow": "xtls-rprx-vision"
        }
      ],
      "tls": {
        "enabled": true,
        "server_name": "learn.microsoft.com",
        "reality": {
          "enabled": true,
          "handshake": {
            "server": "learn.microsoft.com",
            "server_port": 443
          },
          "private_key": "${PRIV_KEY}",
          "short_id": [
            "${SHORT_ID}"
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
  ]
}
EOF

sudo /usr/local/bin/sing-box check -c /etc/sing-box/config.json

sudo tee /etc/systemd/system/sing-box.service >/dev/null << 'EOF'
[Unit]
Description=sing-box service
Documentation=https://sing-box.sagernet.org
After=network.target nss-lookup.target

[Service]
User=root
ExecStart=/usr/local/bin/sing-box run -c /etc/sing-box/config.json
Restart=on-failure
RestartSec=5s
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now sing-box

echo "=========================================="
echo "请保存以下节点信息（填入客户端配置）："
echo "GCP_UUID      = ${UUID}"
echo "GCP_PUB_KEY   = ${PUB_KEY}"
echo "GCP_SHORT_ID  = ${SHORT_ID}"
echo "=========================================="
```

---

## 五、第 4 步：部署 180 GiB 月度出站流量自动熔断脚本

每 5 分钟在本地读一次网卡出站字节计数器（**不发网络包，零流量消耗**）；当 UTC 自然月累计出站达到 **180 GiB**（离 200 GiB 免费上限留 20 GiB 安全缓冲）时自动停止 `sing-box` 防止扣费，次月 1 号 UTC 00:00 自动清零并恢复服务。

在 GCP 终端继续粘贴执行：

```bash
sudo tee /usr/local/bin/egress-guard.sh >/dev/null << 'EOF'
#!/usr/bin/env bash
set -euo pipefail

STATE_FILE="/var/lib/egress-guard.state"
LOG_FILE="/var/log/egress-guard.log"
LIMIT_BYTES=$((180 * 1024 * 1024 * 1024)) # 180 GiB

IFACE=$(ip route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="dev") {print $(i+1); exit}}')
[ -z "${IFACE:-}" ] && exit 0
CUR_TX=$(cat "/sys/class/net/${IFACE}/statistics/tx_bytes")
CUR_MONTH=$(date -u +%Y-%m)
NOW=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

if [ ! -f "$STATE_FILE" ]; then
    cat > "$STATE_FILE" << STATE
MONTH=${CUR_MONTH}
TOTAL_BYTES=0
LAST_TX=${CUR_TX}
TRIPPED=0
STATE
    exit 0
fi

# shellcheck disable=SC1090
source "$STATE_FILE"

if [ "${MONTH}" != "${CUR_MONTH}" ]; then
    MONTH="${CUR_MONTH}"
    TOTAL_BYTES=0
    LAST_TX="${CUR_TX}"
    if [ "${TRIPPED}" -eq 1 ]; then
        systemctl start sing-box || true
        echo "${NOW} [RESET] New UTC month ${CUR_MONTH}, resumed sing-box." >> "$LOG_FILE"
    fi
    TRIPPED=0
else
    if [ "$CUR_TX" -ge "$LAST_TX" ]; then
        DELTA=$((CUR_TX - LAST_TX))
    else
        DELTA="$CUR_TX"
    fi
    TOTAL_BYTES=$((TOTAL_BYTES + DELTA))
    LAST_TX="$CUR_TX"
fi

if [ "$TOTAL_BYTES" -ge "$LIMIT_BYTES" ] && [ "$TRIPPED" -eq 0 ]; then
    systemctl stop sing-box || true
    TRIPPED=1
    echo "${NOW} [TRIPPED] Egress reached ${TOTAL_BYTES} bytes (>= 180 GiB). Stopped sing-box!" >> "$LOG_FILE"
fi

cat > "$STATE_FILE" << STATE
MONTH=${MONTH}
TOTAL_BYTES=${TOTAL_BYTES}
LAST_TX=${LAST_TX}
TRIPPED=${TRIPPED}
STATE
EOF

sudo chmod +x /usr/local/bin/egress-guard.sh

sudo tee /etc/systemd/system/egress-guard.service >/dev/null << 'EOF'
[Unit]
Description=GCP Always Free 180 GiB Monthly Egress Guard

[Service]
Type=oneshot
ExecStart=/usr/local/bin/egress-guard.sh
EOF

sudo tee /etc/systemd/system/egress-guard.timer >/dev/null << 'EOF'
[Unit]
Description=Run GCP Egress Guard every 5 minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min
Unit=egress-guard.service

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now egress-guard.timer
sudo /usr/local/bin/egress-guard.sh
cat /var/lib/egress-guard.state
```

---

## 六、第 5 步：Clash Verge / Mihomo 客户端链式配置模板

核心技巧是在 GCP 节点上加一行 **`dialer-proxy: "RELAY"`**，强制 Clash Verge 先连前置机，再由前置机连 GCP 俄勒冈，实现“链式落地”。

将下面模板中的 `<占位符>` 替换为你自己的节点信息，保存为 `.yaml` 后直接拖进 **Clash Verge** 即可：

```yaml
mixed-port: 10808
allow-lan: false
mode: rule
log-level: info
ipv6: false

dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  nameserver:
    - https://doh.pub/dns-query
    - https://dns.alidns.com/dns-query
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "+.msftconnecttest.com"
    - "+.msftncsi.com"

proxies:
  # 1. 前置中转机（替换为你自己的前置 VPS 节点配置，支持 VLESS/VMess/Hy2/SS 等）
  - name: "My-Relay-VPS"
    type: vless
    server: <RELAY_IP>
    port: <RELAY_PORT>
    uuid: <RELAY_UUID>
    network: tcp
    udp: true
    tls: true
    flow: xtls-rprx-vision
    servername: learn.microsoft.com
    client-fingerprint: chrome
    reality-opts:
      public-key: <RELAY_PUB_KEY>
      short-id: "<RELAY_SHORT_ID>"

  # 2. GCP 俄勒冈纯净落地机（关键：通过 dialer-proxy 强制经由 RELAY 转发，永不国内直连）
  - name: "GCP-US-Landing (AI专用)"
    type: vless
    server: <GCP_IP>
    port: 2053
    uuid: <GCP_UUID>
    network: tcp
    udp: true
    tls: true
    flow: xtls-rprx-vision
    servername: learn.microsoft.com
    client-fingerprint: chrome
    reality-opts:
      public-key: <GCP_PUB_KEY>
      short-id: "<GCP_SHORT_ID>"
    dialer-proxy: "RELAY"

proxy-groups:
  # Google / Gemini / AI 专用组（默认走 GCP 纯净美区落地）
  - name: AI-GOOGLE
    type: select
    proxies:
      - "GCP-US-Landing (AI专用)"
      - RELAY

  # 常规海外流量（默认走前置机直出，节省 GCP 200GB 免费额度）
  - name: PROXY
    type: select
    proxies:
      - RELAY
      - "GCP-US-Landing (AI专用)"
      - DIRECT

  # 前置中转组（务必只放防火墙白名单里的前置机 IP）
  - name: RELAY
    type: select
    proxies:
      - "My-Relay-VPS"

rules:
  # 1. 局域网与本机直连
  - GEOSITE,private,DIRECT
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR,100.64.0.0/10,DIRECT,no-resolve

  # 2. 国内直连
  - GEOSITE,cn,DIRECT
  - GEOIP,CN,DIRECT

  # 3. Google / Gemini / AI Studio 等走纯净美区落地
  - DOMAIN-SUFFIX,gemini.google.com,AI-GOOGLE
  - DOMAIN-SUFFIX,aistudio.google.com,AI-GOOGLE
  - DOMAIN-SUFFIX,makersuite.google.com,AI-GOOGLE
  - DOMAIN-SUFFIX,generativelanguage.googleapis.com,AI-GOOGLE
  - DOMAIN-SUFFIX,alkalimakersuite-pa.clients6.google.com,AI-GOOGLE
  - DOMAIN-SUFFIX,antigravity.google,AI-GOOGLE
  - DOMAIN-SUFFIX,deepmind.com,AI-GOOGLE
  - DOMAIN-SUFFIX,deepmind.google,AI-GOOGLE
  - DOMAIN-SUFFIX,labs.google,AI-GOOGLE
  - DOMAIN-SUFFIX,notebooklm.google.com,AI-GOOGLE
  - GEOSITE,google,AI-GOOGLE

  # 4. 其余海外流量走前置机直出
  - MATCH,PROXY
```

---

## 七、验证与日常运维速查

1. **验证前置机 → GCP 端口连通**（在前置机上执行）：
   ```bash
   nc -zv -w 3 <GCP_IP> 2053
   ```
   输出 `succeeded!` 即链路打通。
2. **验证最终出口是否为美国原生 IP**：
   在 Clash Verge 启用配置后，浏览器打开 `https://www.cloudflare.com/cdn-cgi/trace` 或访问 `gemini.google.com`，确认出口 IP 为 `<GCP_IP>`、地区为 `loc=US`。
3. **查看当月已用出站流量（在 GCP 上执行）**：
   ```bash
   cat /var/lib/egress-guard.state
   ```
   （`TOTAL_BYTES` 除以 `1073741824` 即为当月已用 GiB 数）
4. **查看 `sing-box` 服务与定时器状态**：
   ```bash
   sudo systemctl status sing-box
   systemctl list-timers egress-guard.timer
   ```
