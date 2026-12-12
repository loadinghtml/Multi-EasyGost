# Multi-EasyGost 一键脚本

基于 [gost v2.11.2](https://github.com/ginuerzh/gost) 的多规则一键安装与管理脚本，使用 `systemd` 托管服务，支持多条转发/代理规则同时生效、国内镜像加速以及一键限制仅使用 IPv4 出口。

> 注：由于 gost `v2.11.2` 功能稳定，本脚本固定采用该版本。

## 快速开始

### 标准启动

```bash
wget --no-check-certificate -O gost.sh https://raw.githubusercontent.com/loadinghtml/Multi-EasyGost/v2/gost.sh && chmod +x gost.sh && ./gost.sh
```

### 国内加速启动（gh-proxy.org）

```bash
wget --no-check-certificate -O gost.sh https://gh-proxy.org/https://raw.githubusercontent.com/loadinghtml/Multi-EasyGost/v2/gost.sh && chmod +x gost.sh && ./gost.sh
```

后续再次运行脚本只需执行：

```bash
./gost.sh
```

## 功能特性

- **systemd 托管**：机器重启后规则自动生效，无需 `screen` 或 `tmux`。
- **多规则并存**：同一实例同时管理多条转发与代理规则。
- **丰富的传输类型**：
  - `tcp + udp` 不加密转发
  - `relay+tls` / `relay+ws` / `relay+wss` 加密中转与落地解密
  - 落地机一键创建 `shadowsocks` / `socks5` / `http` 代理
  - 多落地均衡负载（支持 `round` / `random` / `fifo`）
  - CDN 自选节点 IP 转发
- **自定义 TLS 证书**：支持落地机通过 ACME 一键申请证书或手动上传证书，中转机可开启证书校验。
- **仅使用 IPv4 出口**：安装时可选择禁用 `gost` 进程的 IPv6 网络，已安装后也可通过菜单随时开启或关闭。
- **国内加速下载**：安装时支持通过 `gh-proxy.org` 加速拉取二进制与配置文件。
- **运维辅助**：支持定时重启任务配置与脚本自动检查更新。

## 菜单说明

| 编号 | 功能 |
| :--- | :--- |
| `1` | 安装 gost（可选国内镜像加速与仅使用 IPv4 出口） |
| `2` | 更新 gost |
| `3` | 卸载 gost |
| `4` | 启动 gost |
| `5` | 停止 gost |
| `6` | 重启 gost |
| `7` | 新增 gost 转发/代理配置 |
| `8` | 查看现有 gost 配置 |
| `9` | 删除一则 gost 配置 |
| `10` | gost 定时重启配置 |
| `11` | 自定义 TLS 证书配置 |
| `12` | 配置仅使用 IPv4 出口（已安装可随时开启/关闭） |

## 验证仅使用 IPv4 出口

开启后会在 `/usr/lib/systemd/system/gost.service` 中写入 `RestrictAddressFamilies=AF_INET AF_UNIX` 并自动重载重启服务。可通过以下命令验证：

```bash
# 查看 systemd 限制是否已生效
systemctl show gost -p RestrictAddressFamilies
```

如果配置了 `socks5` 代理（以端口 `65531` 为例）：

```bash
# 测试双栈站点（应返回 IPv4 地址）
curl -x socks5h://用户名:密码@127.0.0.1:65531 https://api64.ipify.org

# 测试纯 IPv6 站点（应连接失败）
curl -x socks5h://用户名:密码@127.0.0.1:65531 https://ipv6.icanhazip.com
```

## 致谢

- [@ginuerzh](https://github.com/ginuerzh) 开发的 [gost](https://github.com/ginuerzh/gost)
- [@KANIKIG](https://github.com/KANIKIG) 维护的 [Multi-EasyGost](https://github.com/KANIKIG/Multi-EasyGost)
- [@风萧萧兮易水寒](https://www.fiisi.com/?p=125) 与 @STSDUST 提供的原始脚本
