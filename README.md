# tsubasa / yamabiko 自建节点一键部署

服务端安装脚本（基于 [AFK-in-RL/tsubasa](https://github.com/AFK-in-RL/tsubasa) v1.0.0-rc.2.5 改造），
配套客户端为 Go 版 yamabiko 重编包（见 [Releases](releases)）。

## 一行部署（Ubuntu/Debian 等，root）

```bash
curl -fsSL https://raw.githubusercontent.com/wwx0wwx/tsubasa/main/install.sh | sudo bash
```

带参数（域名 + TCP/TLS 回落 + 备注）：

```bash
curl -fsSL https://raw.githubusercontent.com/wwx0wwx/tsubasa/main/install.sh | sudo bash -s -- --domain vpn.example.com --name HK-01
```

或先下载再看一眼再跑：

```bash
wget -O install.sh https://raw.githubusercontent.com/wwx0wwx/tsubasa/main/install.sh
sudo bash install.sh
```

## 默认行为

- UDP :15300，端口跳跃段自动扫描本机 1000 个空闲端口（避开临时端口段/已占用端口，nftables 重定向）
- `-obfs -obfs-prefix quic`（QUIC 形态 5 字节前缀，零开销）+ `-fec` + `-multi` + `-streams` + `-gateway`
- 自动生成 32 位 PSK；装完打印 `tsubasa://...?obfs=quic&hop=...&transport=auto#...` 一键导入链接
- 可选 `--domain` 自动签发 Let's Encrypt 证书并开启 TCP/TLS 回落（链接自动带 `transport=auto`）

常用参数：`--port` / `--hop 起-止` / `--hop-size N` / `--obfs-prefix quic|tls|none` / `--psk` / `--reset-psk` / `--no-hop`
运维：`--status` / `--show-link` / `--upgrade` / `--uninstall`

## 客户端

Windows：Releases 里的 `YamabikoGo-rc2.5-p1-windows-amd64.zip`（Go 核心 + 官方面板 + 官方 wintun.dll，
改造点见包内 `README-CHANGES.md`）。导入安装完成时打印的 `tsubasa://` 链接即可。

## 安全说明

- 安装脚本与客户端均未做代码签名，请核对 SHA256SUMS；升级 tsubasa 版本用 `--ref <tag>`。
- 服务端防火墙需放行 UDP 跳跃段（脚本会自动处理已启用的 ufw/firewalld，云安全组自行放行）。
