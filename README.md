# emdash-claudecode-coderouter-pstack-dockersandboxes

[EmDash](https://github.com/emdash-cms) CMS を、**Claude Code + CodeRouter + pstack + Docker Sandboxes(sbx)** の構成で、隔離環境の中でインストール・起動するための記録と設定です。

Claude Code に EmDash のインストールを任せ、安全に自走させることを目的にしています。インストール後は、CodeRouter や Claude Code を使わず、EmDash だけを起動することもできます。

## 構成

```mermaid
flowchart LR
  subgraph Host["Windows ホスト"]
    CR["CodeRouter<br/>:8088"]
    Browser["ブラウザ<br/>127.0.0.1:4321"]
  end
  subgraph SBX["sbx サンドボックス (microVM)"]
    CC["Claude Code + pstack"]
    ED["EmDash 開発サーバー<br/>:4321"]
  end
  LLM["各 LLM プロバイダー<br/>NIM / さくら / OpenRouter ほか"]
  CC -- "host.docker.internal:8088" --> CR
  CR --> LLM
  Browser -- "ポート公開 4321" --> ED
```

- **Docker Sandboxes (sbx)**: microVM でカーネルごと隔離。通信はデフォルト拒否で、必要な接続先だけ許可します。
- **CodeRouter**: 複数の LLM プロバイダーを束ねるルーター。API キーはホスト側に残り、サンドボックスからは見えません。
- **pstack**: Cursor 公式の Claude Code 向けスキル集。`/pstack:poteto-mode` に目標と完了条件だけを渡して自走させます。
- **EmDash**: Astro ベースの CMS(starter テンプレート、Node プラットフォーム)。

## 前提

- Windows(PowerShell 7)
- [Docker Sandboxes (sbx)](https://docs.docker.com/ai/sandboxes/) とその有効化(ハイパーバイザー プラットフォーム)
- CodeRouter と、接続先プロバイダーの API キー(`NVIDIA_NIM_API_KEY` など)
- Docker アカウント

## EmDash だけを起動する(CodeRouter・Claude Code 不要)

サンドボックスが作成済みで、`node_modules` がフォルダに入っていれば、次の1コマンドで起動できます。LLM を使わないため、CodeRouter の起動も Claude Code の起動も不要です。サンドボックスが停止していても、`sbx exec` が自動で起動します。

```powershell
sbx exec -w <サンドボックス内のリポジトリのパス> claude-cr node ./node_modules/astro/bin/astro.mjs dev --host 0.0.0.0 --port 4321 --foreground
```

この画面は開いたままにします。停止は `Ctrl+C` です。

`<サンドボックス内のリポジトリのパス>` は、`/c/Users/<ユーザー名>/…/<このリポジトリのフォルダ名>` の形式です。リポジトリのフォルダで次を実行すると確認できます。

```powershell
sbx exec claude-cr pwd
```

起動後、ブラウザで開きます。

| 用途 | URL |
|---|---|
| サイト | http://127.0.0.1:4321 |
| 管理画面 | http://127.0.0.1:4321/_emdash/admin |

> `localhost` は IPv6(`::1`)に解決されると接続がリセットされます。`127.0.0.1` を使ってください。

## 初回セットアップ

### 1. sbx の準備

```powershell
winget install -h Docker.sbx
sbx login
sbx policy allow network localhost:8088
```

ネットワークポリシーは `Balanced` を選択します。

### 2. サンドボックスの作成

> **注意 1**: 必ずこのリポジトリのフォルダに移動してから作成してください。別のフォルダ(ホームなど)で作成すると、そのフォルダ全体がサンドボックスと共有されます。作成後に `sbx ls` で WORKSPACE を確認してください。
>
> **注意 2**: サンドボックスは作成時のフォルダのパスに紐づきます。**フォルダ名を変更すると起動できなくなります**(`workspace directory ... no longer exists`)。変更した場合は、下の「フォルダ名を変更した場合」を参照してください。

```powershell
cd <このリポジトリのフォルダ>
sbx create --name claude-cr -e ANTHROPIC_BASE_URL=http://host.docker.internal:8088 claude .
sbx exec claude-cr bash -c "echo 'export ANTHROPIC_AUTH_TOKEN=dummy' >> /etc/sandbox-persistent.sh"
```

`ANTHROPIC_AUTH_TOKEN` はダミー値です。実際の認証は CodeRouter 側のプロバイダー設定で行います。

### 3. Node.js のインストール

新しいサンドボックスには Node.js が入っていません。作成したら、次を実行します。

```powershell
sbx exec claude-cr bash -c "sudo apt-get update && sudo apt-get install -y nodejs-24 npm"
```

> サンドボックスを作り直すたびに必要です。Claude Code に EmDash のインストールを任せる場合は、Claude Code が必要に応じて自分で入れるため、この手順は不要です。

### 4. ポートを公開

```powershell
sbx port publish claude-cr 4321:4321/tcp
```

公開状況は `sbx port ls claude-cr` で確認できます。

### 5. CodeRouter を起動

```powershell
coderouter serve --port 8088 --mode sakura-first
```

`--mode` は、速度重視なら `sakura-first`、性能重視なら `nim-first` です(プロファイルは自分の `providers.yaml` に合わせてください)。

### 6. pstack を導入

```powershell
sbx run claude-cr
```

Claude Code 内で入力します。

```
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
/pstack:setup-pstack
```

### 7. EmDash のインストールを依頼

```
/pstack:poteto-mode

## 目標
このフォルダに EmDash をインストールして、動く状態にする

## 完成の条件
- 起動コマンドを実行して、起動に成功したことを出力で示す
- 起動後の画面かレスポンスなど、動いている証拠を残す
- インストール手順と起動コマンドを README.md か INSTALL.md にまとめる

## 守ること
- 作業はこのフォルダの中だけで行う
- 鍵やトークンを書かない
- git push はしない
- 通信がブロックされた場合は、回避せずにホスト名を報告して止まる

## 最後の報告
実行したコマンドと出力、人が判断すべき点を書く
```

## Claude Code で作業する(2回目以降)

CodeRouter を起動した状態で、リポジトリのフォルダからサンドボックスの Claude Code を起動します。

```powershell
cd <このリポジトリのフォルダ>
sbx run claude-cr
```

## フォルダ名を変更した場合

サンドボックスは作成時のパスに紐づいているため、削除して作り直します。プロジェクトのファイル(`node_modules` や `data.db`)はフォルダ側に残ります。サンドボックス内に入れたもの(Node.js、pstack の設定)は消えるので、入れ直します。

```powershell
sbx rm claude-cr
```

そのあと、初回セットアップの 2〜4 を実行します。Claude Code を使う場合は、6 の pstack の導入もやり直します。

## このリポジトリでの変更点

EmDash の starter テンプレートに対して、サンドボックス内で動かすために次の変更を入れています。

- `.npmrc`: `bin-links=false`。サンドボックスの共有フォルダ(virtiofs)が symlink を拒否するため。
- `package.json`: スクリプトを `astro` の直接呼び出しから `node ./node_modules/astro/bin/astro.mjs` 経由に変更(`.bin` が作られないため)。`dev` は `--host 0.0.0.0 --port 4321` 付き。`dev:stop` / `dev:status` / `dev:logs` を追加。
- `data.db`(SQLite)と `.env`(自動生成キー)はローカル生成物で、`.gitignore` に含まれています。

## トラブルシューティング

| 症状 | 原因と対処 |
|---|---|
| `sbx: 用語 'sbx' は認識されません` | sbx が未インストール。`winget install -h Docker.sbx` を実行 |
| `executable file 'node' not found in $PATH` | サンドボックスに Node.js がない。初回セットアップの 3 を実行 |
| `workspace directory ... no longer exists on the host`(422) | フォルダ名やパスを変更した。「フォルダ名を変更した場合」を参照 |
| CodeRouter への疎通確認が `502` | CodeRouter が未起動、またはポートが違う。`--port 8088` で起動し直す |
| ブラウザが `ERR_CONNECTION_RESET` | `localhost` ではなく `127.0.0.1` を使う |
| `curl` が `000` を返す | サンドボックスの再起動で開発サーバーが終了している。起動手順をやり直す |
| Claude Code の hook が `node: not found` | Windows の `node.exe` パスが Linux 側から見えないだけ。動作には影響しない |
| 自動モードがコマンドを弾く(classifier error) | CodeRouter 経由だと判定リクエストが通らないことがある。ホストの PowerShell から `sbx exec` で直接実行する |
| ビルド時に `fonts.google.com` が 403 | 警告のみ。解消するなら `sbx policy approval ls` で承認する |
| ホームフォルダで作成してしまった | `sbx rm claude-cr` で削除し、リポジトリのフォルダから作り直す |

## セキュリティ上の注意

- Claude Code は承認なしで自走する設定(bypass permissions)で起動します。サンドボックスの共有フォルダは読み書き可能で、変更はそのまま反映されます。重要なデータがあるフォルダでは使わないでください。
- dev-bypass の管理者(`dev@emdash.local`、パスワードなし)は開発モード限定です。本番利用時は通常のセットアップウィザードでパスキーを登録してください。
- API キーやトークンはリポジトリに含めないでください。

## 参考

- [Claude Code を安全に「自走」させるなら Docker Sandboxes 一択でよくない？と思った話](https://note.com/yamac_/n/n198bdc344c64)
- [寝てる間に自動で動くAIエージェントを誰でも作れる：10分でわかる pstack 実践ガイド](https://zenn.dev/canly/articles/ca6875cd79539f)
