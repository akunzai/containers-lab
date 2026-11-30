# 本機 TLS 憑證指南（mkcert）

本專案各啟用 TLS 的情境皆使用 [mkcert](https://github.com/FiloSottile/mkcert) 簽發 `*.dev.localhost` 憑證。

## 為什麼使用 `*.dev.localhost`

- 依 [RFC 6761](https://datatracker.ietf.org/doc/html/rfc6761#section-6.3)，`.localhost` 子網域會由 macOS、Windows 與現代瀏覽器原生解析至 `127.0.0.1` / `::1`，**不需要編輯 `/etc/hosts` 或管理員權限**。
- 保留兩層結構（`*.dev.localhost`）而非單層 `*.localhost`，可確保 `mkcert` 簽發的萬用憑證通過 Chrome 與 Safari 的憑證驗證。

## 安裝 `mkcert`

在專案根目錄使用 [mise](https://mise.jdx.dev/) 安裝（會一併安裝 `mise.toml` 定義的工具）：

```sh
mise install
```

或改用系統套件管理工具安裝（例如 macOS 的 `brew install mkcert`）。

## 產生憑證與 Podman secrets

直接簽發憑證即可；若本機尚未建立 CA，`mkcert` 會自動在 `$(mkcert -CAROOT)` 產生 `rootCA.pem` 與 `rootCA-key.pem`，**此步驟不需要 `sudo`**：

```sh
# 產生萬用憑證
mkcert -cert-file ./cert.pem -key-file ./key.pem '*.dev.localhost' localhost

# 寫入 Podman secrets（供各情境的 compose.tls.yml 掛載）
podman secret create --replace dev.localhost.key ./key.pem
podman secret create --replace dev.localhost.crt ./cert.pem
```

## 信任本機根憑證（全機只需執行一次）

### 一般環境（有管理員／`sudo` 權限）

```sh
mkcert -install
```

### macOS 無 `sudo` 權限（例如受 MDM 控管的公司筆電）

`mkcert -install` 會嘗試以 `sudo` 寫入系統鑰匙圈（`/Library/Keychains/System.keychain`）而失敗。請先執行上方「產生憑證」步驟建立 `rootCA.pem`，再改匯入個人「登入（login）」鑰匙圈：

```sh
# 不加 -d 即寫入使用者信任域（kSecTrustSettingsDomainUser），不需 sudo
# 系統只會要求本人登入密碼或 Touch ID；Chrome 與 Safari 皆會信任
security add-trusted-cert -r trustRoot -k ~/Library/Keychains/login.keychain-db "$(mkcert -CAROOT)/rootCA.pem"
```

> 若 Chrome 或 Safari 在執行前已開啟，請完整關閉（`Cmd + Q`）後重新開啟以套用新的信任設定。

### 不修改系統／鑰匙圈的臨時驗證（`curl`）

若不想或無法匯入鑰匙圈，測試端點時可直接將 `rootCA.pem` 傳給 `curl`：

```sh
curl --cacert "$(mkcert -CAROOT)/rootCA.pem" 'https://www.dev.localhost:8443'
```
