# [Redis](https://redis.io/) 鍵值資料庫

## 環境需求

- [Podman](https://podman.io/) >= 4.8.0
- [Podman Compose](https://github.com/containers/podman-compose) >= 1.2.0

## Getting Started

```sh
# 在背景啟動並執行完整應用
podman-compose up -d

# 顯示 Redis 伺服器資訊
podman-compose exec redis redis-cli info
```

## 複寫資料庫

```sh
# 啟動另一個配置好的 redis2 容器以複寫原有容器的資料庫
podman-compose up -d redis2

# 複寫 redis 容器的資料庫
podman-compose exec redis2 redis-cli replicaof redis 6379

# 等複寫完成後取消資料庫複寫
podman-compose exec redis2 redis-cli replicaof no one

# 最後再將 redis2 更名為 redis 即可
```

## [啟用 TLS 加密連線](https://redis.io/topics/encryption)

### 建立本機開發用的 TLS 憑證

可透過 [mkcert](https://github.com/FiloSottile/mkcert) 建立本機開發用的 TLS 憑證（完整說明與 macOS 免 `sudo` 信任方式見 [本機 TLS 憑證指南](../docs/mkcert.md)）

以網域名稱 `*.dev.localhost` 為例

```sh
# 安裝本機開發用的憑證簽發證書
mkcert -install

# 產生 TLS 憑證
mkcert -cert-file ./cert.pem -key-file ./key.pem '*.dev.localhost' localhost

# 產生 Podman secrets
podman secret create --replace server.key ./key.pem
podman secret create --replace server.crt ./cert.pem

# 啟用 TLS 加密連線
podman-compose -f compose.yml -f compose.tls.yml up -d

# 確認已正確啟用
podman run --rm \
  --network redis_default \
  -v "$(mkcert -CAROOT)/rootCA.pem:/tmp/ca.crt:ro" \
  docker.io/library/redis \
  redis-cli -h redis -p 6380 --tls --cacert /tmp/ca.crt ping
```
