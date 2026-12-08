# CarTunnel

面向 Android 车机的自建节点网络客户端。以 VMess AEAD + WebSocket 连接自建服务端，为车机提供可管理的网络出口与内网互通能力。适用于 Android 9 及以上 arm64 设备；已在 iCAR 03 上验证，其余车型与设备需自行测试。

## 设计背景

部分车机在流量套餐结束后会进入「受限网络」状态：仅允许访问运营商或厂商指定的一组域名（例如 `baidu.com`），其余流量被丢弃。这类环境常见于车厂定制的联网策略、企业访客网络、酒店与公共 Wi-Fi。

CarTunnel 面向这类受限网络环境提供客户端与服务端：

- **受限网络下的连通性**：客户端以 WebSocket 承载 VMess，并将 HTTP `Host` 头设置为该网络实际放行的域名，使连接在受限网络中可通过。`Host` 值由服务端部署时指定，也可在客户端手工修改。
- **服务端出口**：自建服务端（Xray-core）接收连接后按标准规则转发，可同时服务于多台车机与移动设备。
- **配置可移植**：节点配置以 JSON 或 `vmess://` URI 形式导出，便于在车机、手机、桌面端之间互换。

> 该客户端不修改任何计费、认证或运营商侧逻辑。它所做的只是在受限网络中为合法自建的服务端建立可达连接。使用前请确认你对该网络、该车辆账号与所经过的线路具有合法处置权。

## 已支持功能

- VMess AEAD + WebSocket、全局 IPv4 VPN，适用于 Android 9 及以上 arm64 设备。
- JSON / VMess URI 导入导出、手工配置、多节点选择与管理。
- 节点出口延迟测试、一键连接与断开。
- 开机连接、失败重试、网络切换重连、唤醒恢复及局域网直连排除。
- 本地凭据加密保存、脱敏诊断与复制。
- 横屏双栏、竖屏布局及系统浅色 / 深色主题。
- 首次使用展示 MIT 协议及免责声明，同意后进入应用。

## 安装和使用

1. 通过[adb助手](https://github.com/lander96/cartunnel-apk/releases/tag/adb%E5%8A%A9%E6%89%8B)安装 [CarTunnel.apk](https://github.com/lander96/cartunnel-apk/releases/)到车机。
2. 首次安装后，连接 ADB 并执行 VPN 授权命令：

   ```sh
   adb shell appops set com.cartunnel.client.debug ACTIVATE_VPN allow
   ```

   已进入 ADB shell 时执行：`appops set com.cartunnel.client.debug ACTIVATE_VPN allow`。
3. 打开应用，阅读并同意 MIT 协议及免责声明。
4. 点击 **导入配置**，选择服务端生成的 JSON 或 VMess URI 文件；也可通过 **配置** 手工新增或粘贴导入。
5. 选择节点后点击 **连接**；需要停止时点击 **断开**。设置和诊断入口位于 **设置**。

## 服务端部署

服务端只需要 [deploy/server/deploy.sh](deploy/server/deploy.sh)。准备 Ubuntu、Docker Engine 和 Docker Compose plugin，将脚本复制到服务器后执行：

```sh
sudo bash deploy.sh
```

脚本会交互式询问部署目录、公网 IPv4 或域名、映射到公网的 TCP 端口以及 WebSocket `Host` 值，然后生成 Xray 配置、`compose.yaml` 和客户端导入凭据并启动容器。

`Host` 值（`WS_HOST`）是 WebSocket 握手时携带的 HTTP `Host` 头，默认 `www.baidu.com`。在受限网络中，该值决定连接能否被放行：

- 不同的网络环境（车厂策略、运营商、企业访客网络）放行的域名集合不同，需要针对目标网络实测。
- 该值与服务端实际域名无关，只影响握手阶段的可达性判定。
- 部署时可输入任意符合 `[A-Za-z0-9.-]+` 的域名。

部署完成后，在云安全组和主机防火墙放行所输入的 TCP 端口。客户端 JSON 位于部署目录的 `client/cartunnel-profile.json`，可通过应用的 **导入配置** 直接导入；`client/cartunnel-vmess-uri.txt` 可用于粘贴导入。凭据文件仅 root 可读，请勿公开。

自动化部署可通过环境变量提供参数；非交互模式必须设置 `SERVER_ADDRESS`，可选设置 `DEPLOY_DIR`、`PUBLIC_PORT` 和 `WS_HOST`。脚本发现已有配置、同名容器或端口占用时会停止，不覆盖现有凭据。

### 自建国网的组合建议

CarTunnel 与 EasyTier、WireGuard、Tailscale 等组网工具可以并行使用，边界如下：

| 组合 | 做法 | 说明 |
| --- | --- | --- |
| CarTunnel + EasyTier | EasyTier 开 `no_tun`，只提供 socks5 出口 | Android 一次只允许一个 `VpnService` 生效；CarTunnel 持有 tun，EasyTier 作为旁路组网 |
| 多客户端共享出口 | 服务端 `outbounds` 中把 `freedom` 换成其他出站 | 需要自行编排 Xray 路由 |
| 仅做内网穿透 | 客户端只勾选需要的网段 | 见「设置 → 路由」 |

## 调试与故障排查

车机上无 root 时，调试入口受限于 adb shell 权限：

```sh
# 当前网络与代理状态
adb shell dumpsys connectivity | grep -E 'InterfaceName|TransportInfo'
# 应用日志
adb logcat -v time | grep -i cartunnel
# 检查是否被其他 VpnService 抢占
adb shell ps -A | grep -iE 'clash|vpn|tunnel'
```

## 开源协议与使用免责

本项目自主开发部分采用 [MIT License](LICENSE)，允许使用、复制、修改和分发，分发时须保留版权及许可声明。第三方组件遵循各自许可证，详见 [第三方声明](licenses/THIRD_PARTY_NOTICES.md)。

软件按原样提供，不提供任何明示或默示担保，包括适销性、特定用途适用性及不侵权担保。作者或版权持有人不对因软件或其使用产生的索赔、损害或其他责任负责。完整条款以 [MIT 协议原文](LICENSE) 为准。
