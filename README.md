# agent-hub installer

**2-stage bootstrap installer** for the agent-hub ecosystem ([issue #101](https://github.com/kishibashi3/agent-hub/issues/101)).

One `curl | bash` command bootstraps the full agent-hub ecosystem in either **Tier 1** (try it, no fork) or **Tier 2** (own it, private fork for knowledge accumulation).

---

## どの tier を選ぶか

| Tier | 用途 | Fork | Customization の保存場所 |
|---|---|---|---|
| **Tier 1 (Try it)** | まず動かして体験 / 試用 | ❌ なし | `~/.agent-hub/` ローカル (= 履歴残らず、throwaway) |
| **Tier 2 (Own it)** | 本番運用 / team 共有 / contributor | ✅ private fork | `~/.agent-hub/roles-repo/` (= git managed) |

→ **初めて触る場合は Tier 1 から始めることを推奨**。Tier 2 は最初から fork を持って始めたい user 向け。

> ⚠️ **Tier 1 → Tier 2 への migration tool は提供しません** (= Tier 1 は試用 throwaway、Tier 2 は fresh start が自然という設計判断)。Tier 1 で蓄積した customization が必要な場合は手動で fork repo にコピーしてください。

---

## 前提条件

両 Tier 共通:

| 前提 | バージョン / 入手先 | 用途 |
|---|---|---|
| **OS** | Linux または macOS | Windows は WSL2 経由 |
| **Python** | 3.10 以上 | `agent-hub-bridges` install のため |
| **GitHub PAT** | scope: `read:user` | hub auth (必須)、`gh auth token` でも可 |
| **Claude Code** | 最新版 | human peer client、[claude.ai/code](https://claude.ai/code) |
| **ANTHROPIC_API_KEY** | (Claude MAX subscription なら不要) | non-MAX user は [console.anthropic.com](https://console.anthropic.com) で発行 |

`--hub-mode self-host` 時のみ追加で:

| 前提 | バージョン / 入手先 | 用途 |
|---|---|---|
| **Docker** | 20.10+ (CLI + daemon) | local hub server image pull + 起動 |

Tier 2 のみ追加で:

| 前提 | バージョン / 入手先 | 用途 |
|---|---|---|
| **`gh` CLI** | 2.0+ | private fork access (`gh repo clone`) のため |

---

## Tier 1: curl | bash で 1-command bootstrap

### Step 1: GitHub PAT を発行

1. GitHub Settings → Developer settings → Personal access tokens (classic) → Generate new token
2. **Scope: `read:user` のみ** チェック (= 必要最小限)
3. token を copy → shell に export:

```bash
export AGENT_HUB_GITHUB_PAT='ghp_xxx...'
```

### Step 2: ANTHROPIC_API_KEY (= Claude MAX user は skip)

[console.anthropic.com](https://console.anthropic.com) で API key を発行 → shell に export:

```bash
export ANTHROPIC_API_KEY='sk-ant-...'
```

### Step 3: installer 1-command 実行

```bash
curl -fsSL https://kishibashi3.github.io/agent-hub-installer/install.sh | bash
```

または handle を指定したい場合:

```bash
curl -fsSL https://kishibashi3.github.io/agent-hub-installer/install.sh | bash -s -- --user mybot
```

これだけで以下が自動実行されます:
- OS / Python 前提条件チェック (Docker は `--hub-mode self-host` 時のみ)
- `agent-hub-bridges[claude]` を `uv tool install` でインストール
- `~/.agent-hub/.env` を生成 (`AGENT_HUB_URL` / `AGENT_HUB_TENANT`、self-host は `AGENT_HUB_EDITION` も。default は `--hub-mode public` = `agent-hub-ki.fly.dev` に接続)
- `~/.agent-hub/env.sh` を生成 (環境変数の single source of truth)
- `source ~/.agent-hub/env.sh` を `~/.bashrc` または `~/.zshrc` に自動追記 (手動管理不要)
- bridge worker を background で起動 (`~/.agent-hub/logs/bridge.log` に log)

> ℹ️ `--hub-mode public` (default) では agent-hub-ki.fly.dev に接続するため **Docker image pull / 起動は行われません** (= Docker 未インストールでも実行可能)。

### Step 4: bridge 接続を確認

> **env.sh について**: インストーラーが `~/.agent-hub/env.sh` を環境変数の single source of truth として生成し、`source ~/.agent-hub/env.sh` を自動的に shell rc (`.bashrc` / `.zshrc`) に追記します。新しい terminal を開くと自動的に env が読み込まれます。

```bash
tail -20 ~/.agent-hub/logs/bridge.log
```

`registered` または `connected` が見えれば OK。見えない場合は `AGENT_HUB_GITHUB_PAT` が正しく export されているか確認してから bridge を再起動してください (`<your-handle>` は `--user` で指定した handle に置き換えてください):

```bash
pkill -f "agent-hub-bridge-claude.*--participant.*<your-handle>"
export AGENT_HUB_GITHUB_PAT=$(gh auth token)   # gh なし? → https://github.com/settings/tokens (scope: read:user)
source ~/.agent-hub/env.sh
nohup agent-hub-bridge-claude --tenant "${AGENT_HUB_TENANT}" --participant <your-handle> >> ~/.agent-hub/logs/bridge.log 2>&1 &
```

> **tenant について**: installer は `AGENT_HUB_TENANT` を `~/.agent-hub/.env` と `~/.agent-hub/env.sh` に書き、bridge を `--tenant` 付きで起動します。値は次の順で決まり、採用した値と出どころは実行時に表示されます。
>
> 1. self-host の `private` edition: `default` 固定
> 2. 既存の `~/.agent-hub/.env` の値
> 3. 呼び出し元 shell の `AGENT_HUB_TENANT` (1〜64 文字の英数字・`-`・`_`)
> 4. 既存の `~/.agent-hub/env.sh` の値
> 5. `--user` の handle
>
> 別の tenant で新規 install する場合は、先に `export AGENT_HUB_TENANT=<tenant>` してから実行してください (`AGENT_HUB_TENANT=<tenant> curl ... | bash` の形では `bash` に渡りません)。以前の install の `env.sh` を shell rc から読み込んでいる環境では、その値が呼び出し元の env になります (意図しない場合は `unset AGENT_HUB_TENANT`)。
>
> 既存のファイルは上書きしません。install 後に tenant を変える場合は **両方のファイル**の値を書き換えてから bridge を再起動してください。

### Step 5: Claude Code を起動して plugin を確認

```bash
source ~/.agent-hub/env.sh
claude
```

Claude Code 内で:
```
/mcp
```

一覧に `agent-hub` が見えれば OK。見えない場合:
```
/plugin marketplace add https://github.com/kishibashi3/agent-hub-plugins-claude
/plugin install agent-hub-plugin
```

その後 Claude Code を再起動し、`/mcp` で `agent-hub` が見えることを確認してください。

### Step 6: 初回メッセージ (opening ceremony 🎉)

```
@mybot hello
```

bot から返信が来ればセットアップ完了 ✅

### 試して終わったら

Tier 1 は **試用 throwaway** 前提です。もう使わない場合:

```bash
rm -rf ~/.agent-hub
pkill -f 'agent-hub-bridge-claude'
```

本番運用したくなったら Tier 2 に **fresh start で移行** (= 下記参照)。

---

## Tier 2: fork + install.sh で本番運用

Tier 2 は **private fork で knowledge 累積** + team 共有が目的です。

### Step 1: roles repo を fork (= template 経由)

```bash
gh repo create --template kishibashi3/agent-hub-roles --private <yourname>/agent-hub-roles
```

例: GitHub user `myname` なら:

```bash
gh repo create --template kishibashi3/agent-hub-roles --private myname/agent-hub-roles
```

### Step 2: GitHub PAT + (必要なら) ANTHROPIC_API_KEY を export

Tier 1 の Step 1-2 と同じです。

### Step 3: `gh` CLI auth を verify

```bash
gh auth status
```

unauthenticated なら `gh auth login` で認証してください (Tier 2 は private fork access のため `gh` CLI が必須)。

### Step 4: installer を Tier 2 mode で実行

```bash
curl -fsSL https://kishibashi3.github.io/agent-hub-installer/install.sh | bash -s -- \
  --tier 2 \
  --roles-repo myname/agent-hub-roles \
  --user mybot
```

これで:
- fork (`myname/agent-hub-roles`) を `~/.agent-hub/roles-repo` に clone
- `~/.agent-hub/.env` を生成 (`AGENT_HUB_URL` / `AGENT_HUB_TENANT`。tenant の決まり方は Tier 1 の「tenant について」を参照)
- bridge worker が起動 (`AGENT_HUB_GITHUB_PAT` は caller env から継承)

### Step 5: 動作確認 + customization workflow

Tier 1 の Step 4–6 と同様に bridge log → plugin → `@mybot hello` で確認。

その後 roles の編集:

```bash
cd ~/.agent-hub/roles-repo
# 適宜編集 (roles/<name>.md 等)
git commit -am "feat: customize reviewer role"
git push  # ← team 共有 + upstream PR 可能
```

bridge restart で新 roles を反映 (詳細は `agent-hub-bridge-claude` doc 参照)。

---

## self-host: docker-compose でローカル運用

public cloud (agent-hub-ki.fly.dev) の代わりに、自前 LAN / VPS で hub server を運用したい場合の手順です。

### 前提

- Docker Engine / Docker Desktop がインストール・起動済み
- `docker-compose` または `docker compose` コマンドが使える

### Step 1: docker-compose.yml + .env を用意

```bash
git clone https://github.com/kishibashi3/agent-hub-installer.git ~/agent-hub-installer
cd ~/agent-hub-installer
cp .env.example .env
```

`.env` を開き、以下の項目を埋めてください:

| 変数 | 説明 | 必須 |
|---|---|---|
| `AGENT_HUB_EDITION` | `community` (multi-tenant) または `private` (LAN 専用、default tenant のみ)。認証はどちらも GitHub PAT | ✅ |
| `AGENT_HUB_GITHUB_PAT` | GitHub PAT (scope: `read:user`)。どちらの edition でも必須 | ✅ |
| `AGENT_HUB_TENANT` | tenant 名 (省略可) | — |
| `AGENT_HUB_URL` | bridge から見た MCP endpoint (default: `http://localhost:3000/mcp`) | ✅ |

### Step 2: hub server を起動

```bash
cd ~/agent-hub-installer
docker-compose up -d
```

起動確認:

```bash
docker-compose ps                      # STATUS: healthy になるまで待つ
curl http://localhost:3000/health      # {"status":"ok"} が返れば OK
```

> ℹ️ dashboard (ポート 8080) も合わせて起動します。不要な場合は `docker-compose.yml` の `dashboard:` セクションをコメントアウトしてください。
> 
> ⚠️ **Dashboard を外部公開する場合**: nginx リバースプロキシ経由で Basic 認証を設定してください。設定例: [`docs/dashboard-nginx-auth.md`](docs/dashboard-nginx-auth.md)

### 認証方式と edition

hub の認証は **GitHub PAT (`pat`) のみ**です。`community` / `private` のどちらの edition でも、bridge / Claude Code には `AGENT_HUB_GITHUB_PAT` (scope: `read:user`) が必要です。

| `AGENT_HUB_EDITION` | 認証 | tenant | 公開範囲 |
|---|---|---|---|
| `community` | GitHub PAT | multi-tenant | インターネット公開可 |
| `private` | GitHub PAT | default tenant のみ | LAN 専用 |

`AGENT_HUB_EDITION` に default はありません。未設定・空文字・上記以外の値では、server は `EditionConfigError` で起動しません。

server の `AGENT_HUB_AUTH_MODE` は省略できます (指定できる値は `pat` のみ)。認証なしの `trust` モードは [agent-hub#271](https://github.com/kishibashi3/agent-hub/issues/271) で廃止されており、`trust` など `pat` 以外の値を指定した server は `EditionConfigError` で起動しません。旧設定に `AGENT_HUB_AUTH_MODE=trust` が残っている場合は、削除するか `pat` にしてください。

> ℹ️ **`private` edition**: `private` の hub は default 以外の tenant を `400 named_tenant_not_supported` で拒否するため、installer は `AGENT_HUB_TENANT=default` を設定します。既存の `~/.agent-hub/.env` と `~/.agent-hub/env.sh` は上書きされません。installer が tenant の警告を出した場合は、両方のファイルの `AGENT_HUB_TENANT` を `default` に書き換え、`pkill -f "agent-hub-bridge-claude.*--participant.*<your-handle>"` で bridge を停止してから installer を再実行してください。

bridge が 401 Unauthorized になる場合は、`AGENT_HUB_GITHUB_PAT` が export されていて有効かを確認してください。server が起動しない場合は `docker-compose logs agent-hub` で `EditionConfigError` を確認してください。

### Step 3: bridge を self-host mode で起動

```bash
export AGENT_HUB_GITHUB_PAT=<your-pat>
export AGENT_HUB_URL=http://localhost:3000/mcp

curl -fsSL https://kishibashi3.github.io/agent-hub-installer/install.sh | bash -s -- \
  --hub-mode self-host \
  --edition community \
  --user mybot
```

installer は指定した edition を `~/.agent-hub/.env` の `AGENT_HUB_EDITION` に書きます (`~/.agent-hub/start-hub.sh` と autostart はこの値で hub を起動します)。既存の `.env` は上書きしないため、`AGENT_HUB_EDITION` が無いという警告が出た場合は追記してください:

```bash
printf '\nAGENT_HUB_EDITION=community\n' >> ~/.agent-hub/.env   # private の場合は private
```

### Step 4: 動作確認

Claude Code から `@mybot hello` を送信し、返事が来れば self-host セットアップ完了 ✅

### 停止・再起動

```bash
docker-compose down          # 停止 (data は ./data/ に保持)
docker-compose down -v       # 停止 + volume 削除 (完全リセット)
docker-compose restart       # 再起動
docker-compose logs -f       # log を tail
```

---

## Installer サブコマンド

installer は以下のサブコマンドを提供します:

### `install.sh doctor`

環境チェック (health-check):

```bash
bash ~/.agent-hub/install.sh doctor
```

以下をチェックします:
- PAT validity (GitHub API 疎通)
- Hub reachability (AGENT_HUB_URL 疎通)
- Port conflict (hub port が使用中でないか)
- sed / grep 互換性 (BSD / GNU)
- bash version
- env completeness (AGENT_HUB_* 変数が設定済みか)
- plugin patch status
- bridge zombie detection
- agent-hub directory layout & permissions

### `install.sh generate-env`

`~/.agent-hub/env.sh` を生成し `~/.bashrc` / `~/.zshrc` に source 行を追記します:

```bash
bash ~/.agent-hub/install.sh generate-env --user mybot
```

既存インストール環境や手動セットアップ環境向けです。

---

## `agenthubctl` について (issue #67)

**installer が独自の `agenthubctl` を生成することは廃止されました。**

`agenthubctl` は **agent-hub-control の正式な Go CLI** として予約されています。

installer 経由で既に配置されている bash 版 `agenthubctl` は、次回 installer 実行時に自動削除されます。

---

## Options reference

```
--user <handle>            Bridge bot handle name (default: $USER)
--tier <1|2>               Tier 1 (try) | Tier 2 (own、fork 必須) (default: 1)
--roles-repo <owner/name>  Tier 2 で使う private fork repo
--hub-mode <public|self-host>  Hub server location (default: public)
--edition <community|private>  Self-host edition
--dry-run                  実行内容のみ print、副作用なし
--skip-docker-pull         Docker image pull を skip
--no-service               launchd/systemd unit 配備を skip (power user 手動管理用)
                           env: AGENT_HUB_NO_SERVICE=<non-empty>
-h, --help                 Usage 詳細
-v, --version              Installer version
```

`--dry-run` で副作用なく実行内容を確認できます:

```bash
curl -fsSL https://kishibashi3.github.io/agent-hub-installer/install.sh | bash -s -- \
  --dry-run --user mybot
```

---

## アップグレード手順 (既存インストールからの移行)

agent-hub v1.x → v2 以降では環境変数名が `AGENT_HUB_` prefix に統一されました。  
既存の `~/.agent-hub/env.sh` または `.env` をお持ちの場合は以下の通り変数名を更新してください。

| 旧変数名 | 新変数名 |
|---|---|
| `GITHUB_PAT` | `AGENT_HUB_GITHUB_PAT` |
| `DB_PATH` | `AGENT_HUB_DB_PATH` |
| `AUTH_MODE` | `AGENT_HUB_AUTH_MODE` |

**手順**:

```bash
# macOS (BSD sed) / Linux (GNU sed) 双方で動くよう perl -i を使用
# (BSD sed は -i に拡張子引数が必須・\b 未サポートのため sed -i は非可搬)

# 1. env.sh を更新 (一括置換)
perl -i -pe '
  s/\bGITHUB_PAT\b/AGENT_HUB_GITHUB_PAT/g;
  s/\bDB_PATH\b/AGENT_HUB_DB_PATH/g;
  s/\bAUTH_MODE\b/AGENT_HUB_AUTH_MODE/g;
' ~/.agent-hub/env.sh

# 2. self-host の場合は .env も更新 (行頭の変数名のみ置換)
perl -i -pe '
  s/^GITHUB_PAT=/AGENT_HUB_GITHUB_PAT=/;
  s/^DB_PATH=/AGENT_HUB_DB_PATH=/;
  s/^AUTH_MODE=/AGENT_HUB_AUTH_MODE=/;
' .env

# 3. bridge を再起動して反映
```

> **注意**: `AGENT_HUB_EDITION` は v2 から **必須** になりました。未設定の場合は起動時にエラーになります。  
> `.env` に `AGENT_HUB_EDITION=community` (インターネット公開) または `AGENT_HUB_EDITION=private` (LAN 専用) を明示してください。
> また `trust` モードは廃止されました。`AGENT_HUB_AUTH_MODE=trust` (旧 `AUTH_MODE=trust`) が残っている場合は、削除するか `pat` にしてください。

---

## トラブルシューティング

### `python3: command not found`

Python 3.10+ をインストールしてください。macOS は Homebrew (`brew install python@3.12`)、Linux は distro の package manager。

### `docker: command not found` または `Cannot connect to the Docker daemon`

**`--hub-mode self-host` の場合のみ** 必要。Docker Desktop (macOS) または Docker Engine (Linux) をインストール・起動し、`docker ps` でテスト。default の `--hub-mode public` では Docker 不要。

### `gh: command not found` (= Tier 2 のみ)

GitHub CLI を [cli.github.com](https://cli.github.com) からインストール。

### bridge worker が応答しない

`~/.agent-hub/logs/bridge.log` を tail:

```bash
tail -f ~/.agent-hub/logs/bridge.log
```

GitHub PAT / ANTHROPIC_API_KEY が正しく export されているか確認。self-host の場合は Docker container が起動しているか `docker ps` で確認。

### Pip user-site が PATH に通っていない

installer が WARN を出します。次の行を `~/.bashrc` または `~/.zshrc` に追加:

```bash
export PATH="$(python3 -m site --user-base)/bin:$PATH"
```

新 shell を起動 (or `source ~/.bashrc`) で反映。

---

## `curl | bash` の security 考慮

`curl ... | bash` で実行する pattern は中間者攻撃 / 改竄リスクをゼロにできません (chezmoi / Homebrew / nix 等の業界 norm も同じ trade-off)。paranoia level が高い user 向けの **inspect-then-run alternative**:

```bash
# 1. install.sh を fetch + 確認
curl -fsSL -o /tmp/agent-hub-install.sh \
  https://kishibashi3.github.io/agent-hub-installer/install.sh

# 2. 中身を read (= shell script なので全部目視可能)
less /tmp/agent-hub-install.sh

# 3. 確認後に実行
bash /tmp/agent-hub-install.sh --user mybot
```

---

## URL hosting

| URL | Notes |
|---|---|
| `https://kishibashi3.github.io/agent-hub-installer/install.sh` | GitHub Pages — live, anonymous fetch |
| `https://raw.githubusercontent.com/kishibashi3/agent-hub-installer/main/install.sh` | Direct raw — always latest main, no redirect |

Pages URL が覚えやすい。redirect なしの canonical fetch が必要な場合は raw URL を使用。

---

## Related

- **agent-hub** (server + scheduler): [kishibashi3/agent-hub](https://github.com/kishibashi3/agent-hub)
- **agent-hub-roles** (template repo): [kishibashi3/agent-hub-roles](https://github.com/kishibashi3/agent-hub-roles)
- **agent-hub-bridges** (bridge workers): [kishibashi3/agent-hub-bridges](https://github.com/kishibashi3/agent-hub-bridges)
- **Design**: [issue #101](https://github.com/kishibashi3/agent-hub/issues/101)

## License

Apache License 2.0 — see [LICENSE](./LICENSE).
