# [TTYd](終端機網頁伺服器)

用來存取終端機介面的網頁伺服器

## 環境需求

- [Podman](https://podman.io/) >= 4.8.0
- [Podman Compose](https://github.com/containers/podman-compose) >= 1.2.0

## Getting Started

```sh
# 下載所需的容器映像檔
podman-compose pull

# 在背景啟動並執行完整應用
podman-compose up -d

# 開啟終端機網頁介面
npx open-cli http://localhost:7681
```

## [啟用 TLS 加密連線](https://github.com/tsl0922/ttyd/wiki/SSL-Usage)

建立本機開發用的 TLS 憑證

可透過 [mkcert](https://github.com/FiloSottile/mkcert) 建立本機開發用的 TLS 憑證（完整說明與 macOS 免 `sudo` 信任方式見 [本機 TLS 憑證指南](../docs/mkcert.md)）

以網域名稱 `tty.dev.localhost` 為例

```sh
# 安裝本機開發用的憑證簽發證書
mkcert -install

# 產生 TLS 憑證
mkcert -cert-file ./cert.pem -key-file ./key.pem '*.dev.localhost' localhost

# 產生 Podman secrets
podman secret create --replace dev.localhost.key ./key.pem
podman secret create --replace dev.localhost.crt ./cert.pem

# 啟用 TLS 加密連線
podman-compose -f compose.yml -f compose.tls.yml up -d

# 確認已正確啟用
curl -v 'https://tty.dev.localhost:7681'
```
