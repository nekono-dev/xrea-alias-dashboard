# アーキテクチャ

アプリの構成と、そうしている理由、コードを変えるときに守る決まりをまとめた文書です。機能の一覧と環境変数は [README](../README.md)、配備先ごとの構成図と手順は [クラウドへの配備](cloud-deploy.md)、配備後の作業は [クラウドの運用](cloud-operations.md) を参照してください。

## 1. 全体の構成

```mermaid
flowchart LR
  browser["ブラウザ（PWA）"]
  subgraph app["app"]
    api["画面の配信・HTTP API<br/>src/app"]
    cred["認証情報の暗号化と保持<br/>src/credentials"]
    gw["ゲートウェイ<br/>src/gateway"]
    client["XREA API のクライアント<br/>src/xrea"]
  end
  reader["proton-reader（任意）<br/>src/reader"]
  xrea["XREA API"]
  proton["Proton Pass"]

  browser --> api
  api --> cred
  api --> gw --> client --> xrea
  api -.-> reader -.->|pass-cli| proton
```

点線は、Proton Pass 連携を使うときだけの経路です。

`app` は、Cloudflare Workers と Node.js のコンテナの両方で動く同じコードです。違いは次の部分だけです。

| 項目 | Cloudflare Workers | Node.js（Docker） |
| --- | --- | --- |
| 入口 | `src/app/worker.ts` | `src/app/node.ts` |
| ゲートウェイの動く場所 | アカウントごとの Durable Object（同じ名前の要求が必ず1つの実体に届く仕組み） | `app` と同じプロセス |
| 画面ファイルの配信 | Workers の静的ファイル配信（`ASSETS`） | `src/app/static.ts` |
| ドメインの確認に使う DNS | DNS over HTTPS（`dohResolver.ts`） | OS の名前解決（`nodeResolver.ts`） |
| 認証情報の保持方式 | cookie のみ | cookie または SQLite |

## 2. 要求の流れ

### 一覧の取得

1. `app` が cookie から利用者の認証情報を取り出します。
2. ゲートウェイの XREA の一覧と、`proton-reader` の対応表（アドレス → エントリ名）を同時に取得します。
3. 2つを合わせて画面に返します。`proton-reader` に失敗しても一覧は返し、照合の状態だけをエラーにします。

### 発行・転送先の変更・削除

ゲートウェイがアカウントごとに1件ずつ順番に処理します。XREA の一覧を取り直してから操作し、成功したら一覧のキャッシュを捨てます。アプリ独自のデータは持たず、一覧も発行ドメイン・転送先の候補も、XREA の一覧から毎回導きます。

## 3. 設計上の決定と理由

### 認証情報をサーバに保存しない

標準の cookie 方式では、認証情報を AES-256-GCM で暗号化して cookie に入れ、サーバには何も残しません。どの Workers の実体でも同じ cookie を復号できます。代わりに、cookie を個別に無効にすることはできません（[クラウドの運用](cloud-operations.md)の1章）。

SQLite 方式は、cookie にセッション ID だけを入れ、暗号化した認証情報をサーバに置きます。ファイルが要るため、Workers では起動時に拒否します。

### XREA への要求をアカウントごとに直列化する

XREA は、同じ操作への要求が1秒に1回を超えるとエラーを返します。そのため、次の2段階で守ります。

- `src/xrea/queue.ts`: 操作の種類ごとに、前回の完了から1.1秒あけて送る。
- `src/gateway/mutex.ts`: 発行・変更・削除を、アカウントごとに到着順で1件ずつ実行する。

どちらの状態もメモリにあるため、同じアカウントの要求は1か所に集まる必要があります。Workers ではアカウントごとの Durable Object がこれを保証し、Docker では `app` を1インスタンスに固定します。

一覧は30秒間キャッシュします。Durable Object でもメモリだけを使い、永続ストレージには何も書きません。

### proton-reader を分け、最大1インスタンスにする

公式 CLI（`pass-cli`）の実行にはコンテナが要り、Workers では動きません。そこで、連携を使わない人が配備せずに済むよう、任意の別サービスにしています。

- セッションはトークンごとのディレクトリに分けて保存します。複数のインスタンスが同時にログインしないよう、最大1インスタンスで動かします。
- 保存先が失われても、次の要求で自動的にログインし直します。
- 対応表の取得は裏で行い、要求にはその時点の状態と対応表をすぐ返します。画面は、取得中の間だけ状態を問い合わせ直します。
- Proton Pass への書き込みは行いません。`app` に返すのは、状態と、アドレスとエントリ名の対応表だけです。パスワードは応答にもログにも含めません。
- `app` との通信は、共有シークレット（`INTERNAL_TOKEN`）で認証します。

### ゲートウェイの異常を 4xx で返す

Workers 内の呼び出しでは、Cloudflare が 5xx の応答を本文ごと置き換えることがあります。エラーの種類を `app` へ届けるため、ゲートウェイは XREA や通信の異常を 424・429 で返します。

### 端末に API の応答を保存しない

Service Worker（ブラウザの裏で動き、通信を仲介する仕組み）が保存するのは画面ファイルだけです。アドレスの一覧などは端末に残しません。

## 4. コードの置き場所

`src` の各ディレクトリの役割は、[README の「構成」](../README.md#構成)にあります。変更の種類ごとの置き場所は次のとおりです。

| 変更の内容 | 置き場所 |
| --- | --- |
| 認証情報の保持方式を足す | `src/credentials/`。`app` 側は組み立てだけを変える |
| XREA の操作や検査を足す | `src/gateway/service.ts`（処理）と `src/gateway/app.ts`（ルート） |
| XREA API の仕様変更に追従する | `scripts/xrea-docs/` で `api/` と `src/xrea/generated/` を再生成する。生成物は手で直さない |
| 画面の部品を足す | `web/src/components/`。画面全体の状態は `web/src/store.ts` |
| 配備の手順を変える | `scripts/cloud/` と `docs/cloud-deploy.md` を合わせて直す |
| XREA のサーバ名を足す | `config/xrea-servers.json` |

## 5. 守る決まり

- **HTTP の処理と業務の処理を分ける。** 要求の読み取りと応答の組み立てはルート側、判断と操作は `service.ts` に書きます。
- **実行環境の違いを業務の処理に持ち込まない。** 違いは入口と、差し替えられる部品（ゲートウェイの呼び出し先、DNS、保存先）で吸収します。
- **Workers で動くコードから `node:` のモジュールを使わない。** ビルド結果に含まれないことをテストで確認しています（`tests/app/bundle.test.ts`）。
- **外部とのやり取りや時計は引数で渡す。** テストで差し替えられるようにするためです。
- **実行時の依存を増やさない。** Hono・`@hono/node-server`・Preact の3つに絞り、画面の部品と状態管理は自前で持ちます。
- **秘密値と認証情報をログやリポジトリに残さない。** 要求の処理中に起きた想定外の例外は、内容に認証情報が入りうるため、名前だけを記録します。

### ファイル名

| 種類 | 形 | 例 |
| --- | --- | --- |
| 画面の部品 | 大文字始まりの `.tsx` | `AliasList.tsx` |
| その他のモジュール | 小文字始まりの `.ts` | `gatewayClient.ts` |
| 実行環境ごとの実装 | 環境や方式の名前を付ける | `node.ts` / `worker.ts`、`nodeResolver.ts` / `dohResolver.ts` |

## 6. テストの構成

`tests/` は、おおむね `src/` の分け方に対応します。実行方法は [README の「開発」](../README.md#開発)にあります。

| 種類 | 使うもの | ファイル名 |
| --- | --- | --- |
| 単体・結合 | Vitest。画面は happy-dom、Workers と Durable Object は Miniflare（手元で Workers を再現する道具） | `*.test.ts(x)` |
| ブラウザ | Playwright。API は疑似の応答に差し替える | `tests/e2e/*.spec.ts` |
| 実機 | 実際の XREA API や Docker。変数を指定したときだけ動く | `*.live.test.ts`、`tests/e2e/live.spec.ts` |
