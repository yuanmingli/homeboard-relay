# Homeboard Relay 2.0.0

居境家庭面板的 HTTPS 中转服务。适用于 Linux x86_64 和 systemd，[下载 v2.0.0 源码安装包](https://github.com/yuanmingli/homeboard-relay/releases/download/v2.0.0/homeboard-relay-2.0.0-source.tar.gz)。请选带有 source 字样的附件，包含 Go 源码、编译脚本、服务单元和安装脚本。无需 Docker。

## 安装

服务器需有公网 IPv4，允许 TCP 80 和 8443 入站，已安装 Python 3、OpenSSL、iproute2 和系统 CA 证书。安装时需要访问 Go 官方下载站和 Go 模块代理，脚本使用专用用户编译，不会更换系统的 Go 版本。家庭面板需要预先配置同一服务器地址，并能主动连接 8443。

先核对 SHA256SUMS 及可信渠道提供的校验值。准备好服务器 IPv4 和家庭面板的公钥 SHA-256 指纹。以下命令中的 PUBLIC_IPV4 和 CLIENT_PIN 需要替换。请先阅读 [Let's Encrypt 订户协议](https://letsencrypt.org/repository/)，仅在同意后使用 --agree-tos。证书透明度日志会记录公网 IP。

```sh
sha256sum -c SHA256SUMS
tar xzf homeboard-relay-2.0.0-source.tar.gz
sudo sh setup.sh PUBLIC_IPV4 CLIENT_PIN --agree-tos
```

安装后使用 HTTPS 访问公网 IPv4 的 8443 端口。首次访问需用家庭面板生成的一次性配对码授权。80 端口用于证书挑战，443 端口保持不变。中转端终止 TLS，请仅在可信服务器部署。

## 维护

服务以 homeboard-relay 专用用户运行。配置位于 /etc/homeboard-relay.conf，证书和密钥保存在 /var/lib/homeboard-relay。服务每小时检查证书，剩余有效期不足 48 小时会尝试续签。请勿将主机配置或密钥提交到仓库。

```sh
systemctl status homeboard-relay
journalctl -u homeboard-relay -n 30
```
