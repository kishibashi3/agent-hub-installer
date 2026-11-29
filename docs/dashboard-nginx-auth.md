# Dashboard nginx 認証設定

agent-hub-dashboard を外部公開する場合、nginx リバースプロキシ経由で **Basic 認証**を設定することを強く推奨します。

## 前提

- dashboard は `docker-compose.yml` で **127.0.0.1:8080** に bind されている (installer v0.1.0+)
- nginx が同一ホスト上で動作し、外部からの HTTPS 接続を受け付ける

## nginx 設定例

```nginx
server {
    listen 443 ssl http2;
    server_name dashboard.example.com;

    # SSL 証明書 (Let's Encrypt 等)
    ssl_certificate /etc/letsencrypt/live/dashboard.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/dashboard.example.com/privkey.pem;

    # Basic 認証 (必須)
    auth_basic "agent-hub dashboard";
    auth_basic_user_file /etc/nginx/.htpasswd-dashboard;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## htpasswd ファイル生成

```bash
# htpasswd コマンドで認証ファイル生成 (apache2-utils パッケージに含まれる)
sudo apt-get install apache2-utils  # Debian/Ubuntu
# または
sudo yum install httpd-tools         # RHEL/CentOS

# ユーザー作成 (例: admin)
sudo htpasswd -c /etc/nginx/.htpasswd-dashboard admin
# パスワードを入力

# 追加ユーザー作成時は -c なし
sudo htpasswd /etc/nginx/.htpasswd-dashboard viewer
```

## 設定反映

```bash
# nginx 設定テスト
sudo nginx -t

# reload
sudo systemctl reload nginx
```

## セキュリティ注意事項

1. **127.0.0.1 bind は必須**: dashboard を `0.0.0.0:8080` で公開すると nginx をバイパスして直接アクセスされるリスクがあります。installer が生成する compose file は既に `127.0.0.1:8080:8080` に設定済みです。
2. **HTTPS 必須**: Basic 認証は平文で送信されるため、必ず HTTPS 経由で使用してください。
3. **強力なパスワード**: htpasswd で生成するパスワードは十分に強力なものを設定してください。
4. **multi-tenant 環境**: AGENT_HUB_TENANT でテナント分離されますが、Basic 認証を共有すると他のテナントのデータも閲覧可能です。テナントごとに異なる nginx vhost を立ててください。

## 参考

- nginx auth_basic: https://nginx.org/en/docs/http/ngx_http_auth_basic_module.html
- Let's Encrypt (無料 SSL): https://letsencrypt.org/
