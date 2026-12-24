---
title: "kintoneプラグイン開発の技術スタックと開発環境 2026"
emoji: "🧩"
type: "tech"
topics: ["kintone", "plugin", "typescript", "frontend", "mcp"]
published: true
---

:::message
この記事は、[kintone Advent Calendar 2026](https://qiita.com/advent-calendar/2026/kintone) の8日目の記事です。
- 7日目の記事はこちら→ [プロバスケチームの物販在庫をkintoneで管理する ― スマレジとの役割分担をどう決めたか](https://qiita.com/ryuji_i3/items/b9e3b543bf8ffa2a9380)
- 9日目の記事はこちら→ [5日で公開、32日で正式版。kintoneでOfficeを編集するサービスを作った“速い方”の開発記](https://qiita.com/cr_murai/items/1d3a48152e7933d2a1e4)
:::

こんにちは、[tasshi](https://twitter.com/tasshi_me) です。

昨年のアドベントカレンダーで、kintoneプラグイン開発で私が採用している技術スタック・開発環境を紹介しました。

https://zenn.dev/tasshi/articles/kintone-plugin-tech-stack-2025

この1年間で、kintoneプラグイン開発を取り巻く環境にも大きな変化がありました。

この記事では、前回からの差分を中心に、2026年時点の技術スタックを紹介します。

**プラグイン開発の技術選定について、皆さんの意見や経験をコメントで共有していただけると嬉しいです!**

:::message
本記事の内容は筆者個人の見解であり、所属企業の公式見解を代表するものではありません。
また、記載内容は2026年12月時点の情報に基づいています。
:::

## 2025年からの変化

この1年の大きな変化は次の3つです。

1. **JavaScript APIが大幅に拡充**され、情報の取得やUIの操作・構築などがJavaScript APIで実現できるようになった
2. 公式のプラグイン開発ツールが **cli-kintone** に統合された
3. AIを使った開発が広がり、kintoneでも公式の **MCPサーバー** が提供されている

これらを受けて、技術スタックも次のように変わりました。

| カテゴリ             | 2025                                         | 2026                                                  |
|------------------|----------------------------------------------|-------------------------------------------------------|
| 言語               | TypeScript                                   | TypeScript (変更なし)                                    |
| ビルドツール           | Rsbuild                                      | Rsbuild (v2へ更新、設定キーが変更)                              |
| Linter/Formatter | ESLint + Prettier + `@cybozu/eslint-config`  | ESLint + Prettier + `@cybozu/eslint-config` (v26へ更新) |
| パッケージングツール       | `@kintone/plugin-packer`                     | cli-kintone `plugin pack`                             |
| アップローダー          | `@kintone/plugin-uploader`                   | cli-kintone `plugin upload`                           |
| AIによる開発支援        | -                                            | kintone MCP Server、kintone Documentation MCP Server         |

前半ではこの3つの変化を紹介します。
後半では2025版と同じ形式で、カテゴリごとの技術スタックと開発環境を紹介します。

## 変化1: kintone JavaScript APIの大幅な拡充

2025年7月以降、kintoneのJavaScript APIが毎月のように追加されています。

https://cybozu.dev/ja/kintone/news/api-updates/

特に、アプリやフィールドの設定など、**これまでREST APIでしか取得できなかった情報を、JavaScript APIで取得できるようになった**ことは嬉しいですね。
以下は追加されたAPIの例です。

| 取得したい情報     | REST API                         | JavaScript API                                                                                            |
|-------------|----------------------------------|-----------------------------------------------------------------------------------------------------------|
| アプリの設定      | `/k/v1/app.json`、`/k/v1/app/settings.json` | [`kintone.app.get()`](https://cybozu.dev/ja/kintone/docs/js-api/app/get-app/)                              |
| フィールドの設定    | `/k/v1/app/form/fields.json`     | [`kintone.app.getFormFields()`](https://cybozu.dev/ja/kintone/docs/js-api/app/get-form-fields/)            |
| フォームのレイアウト  | `/k/v1/app/form/layout.json`     | [`kintone.app.getFormLayout()`](https://cybozu.dev/ja/kintone/docs/js-api/app/get-form-layout/)            |
| プロセス管理の設定   | `/k/v1/app/status.json`          | [`kintone.app.getStatus()`](https://cybozu.dev/ja/kintone/docs/js-api/app/get-status/)                     |
| ユーザーの所属組織   | User API (`/v1/user/organizations.json`) | [`kintone.user.getOrganizations()`](https://cybozu.dev/ja/kintone/docs/js-api/kintone/get-organizations/) |

これまでは、フィールド一覧を取得するだけでもREST APIを呼ぶ必要がありました。
JavaScript APIで取得できるようになったことで、コードがグッとシンプルになります。

```typescript
// REST APIで取得
const { properties } = await client.app.getFormFields({ app: kintone.app.getId()! });

// JavaScript APIで取得
const properties = await kintone.app.getFormFields();
```

`kintone.app.getFormFields()` や `kintone.app.getFormLayout()` は**プラグイン設定画面でも利用できる**ので、設定画面で対象のフィールドを選ばせる処理などもJavaScript APIだけで書けるようになりました。

### 画面のUIを操作するAPI

また、**kintoneの画面のUIを操作するAPI**も数多く追加されました。
以下は追加されたAPIの例です。

| できること                | API                                                                 | 追加時期                                                                    |
|----------------------|---------------------------------------------------------------------|-------------------------------------------------------------------------|
| 画面の部品の表示・非表示         | `kintone.app.showAddRecordButton()`、`kintone.app.record.showSideBar()` など | [2025年8月](https://cybozu.dev/ja/kintone/news/api-updates/2025-08/)     |
| 通知・確認ダイアログ・ローディングの表示 | `kintone.showNotification()`、`kintone.showConfirmDialog()`、`kintone.showLoading()` | [2025年9月](https://cybozu.dev/ja/kintone/news/api-updates/2025-09/)     |
| 任意の内容のダイアログの表示       | `kintone.createDialog()`                                            | [2025年10月](https://cybozu.dev/ja/kintone/news/api-updates/2025-10/)    |
| フィールドのスタイルの変更        | `kintone.app.record.setFieldStyle()`                                | [2026年2月](https://cybozu.dev/ja/kintone/news/api-updates/2026-02/)     |
| レコード一覧のスタイルの変更       | `kintone.app.setRecordListStyle()`                                  | [2026年4月](https://cybozu.dev/ja/kintone/news/api-updates/2026-04/)     |

これらのAPIを使うことで、kintoneの画面と統一感のあるUIを実現することが以前より簡単になりました。
DOM構造への依存を減らしたり、自前でUIを開発するコストを減らせそうです。

:::message
これらの新しいAPIの型定義は、まだ公式には提供されていません。
これについては後半の「開発言語: TypeScript」で触れます。
:::

## 変化2: 開発ツールのcli-kintoneへの統合

2026年2月に、プラグイン・カスタマイズ開発向けの公式ツールが **cli-kintone** に統合されました。

https://cybozu.dev/ja/kintone/news/api-updates/2026-02-cli-kintone/

これまで幾つかのツールに分かれていたプラグイン・カスタマイズ開発のための操作が、cli-kintoneひとつで完結できるようになりました。

| コマンド                | できること                       | 置き換え前のツール                    |
|---------------------|-----------------------------|------------------------------|
| `plugin init`       | プラグインプロジェクトの雛形を作成する         | `@kintone/create-plugin`     |
| `plugin keygen`     | プラグインの秘密鍵を生成する              | -                            |
| `plugin pack`       | プラグインをパッケージングする             | `@kintone/plugin-packer`     |
| `plugin upload`     | プラグインをkintoneにアップロードする       | `@kintone/plugin-uploader`   |
| `plugin info`       | プラグインのzipファイルの情報を表示する       | -                            |
| `customize init`    | カスタマイズ用のマニフェストファイルを作成する     | -                            |
| `customize apply`   | JavaScript/CSSカスタマイズをアプリに適用する | `@kintone/customize-uploader` |
| `customize export`  | アプリのJavaScript/CSSカスタマイズ設定をエクスポートする | -                            |

これに伴い、次のツールは2026年8月でメンテナンスが終了しました。

- `@kintone/plugin-packer` (Web版のplugin-packerも終了)
- `@kintone/plugin-uploader`
- `@kintone/create-plugin`
- `@kintone/customize-uploader`

これらを使っている場合は、cli-kintoneへの移行が必要です。
移行ガイドも用意されています。

https://cli.kintone.dev/guide/migration/migration-from-js-sdk/

### 旧ツールからの改善点

統合に際して以前のツールよりも機能が便利になった点もあります。

#### マニフェストファイルを指定してパッケージングできる

`plugin-packer` では、プラグインのディレクトリを指定してパッケージングしていました。
一方、cli-kintoneの `plugin pack` では、**マニフェストファイルのパス**を指定します。

そのため、同じディレクトリに**開発用と本番用のマニフェストファイルを置いて使い分ける**ような運用も可能となりました。
たとえば、開発用のマニフェストではプラグイン名に「(開発版)」と付けたり、デバッグ用のスクリプトを追加で読み込んだりできます。

```text
public/
├── manifest.json      # 本番用
├── manifest.dev.json  # 開発用
├── html/
└── ...
```

プラグイン名を分けておくと、kintoneのプラグイン一覧でも区別しやすくなります。

![kintoneのプラグイン一覧に、リリース版と開発版のプラグインが並んでいる様子](/images/kintone-plugin-tech-stack-2026/plugin-list-dev-release.png)

#### 公式のAPIでアップロードする

`plugin-uploader` は、[Puppeteer](https://pptr.dev/) でブラウザを自動操作し、kintoneの画面からプラグインをアップロードする仕組みでした。
そのため、kintoneの画面の変更の影響を受けることもありました[^uploader-issues]。

[^uploader-issues]: [kintone/js-sdk#2752](https://github.com/kintone/js-sdk/issues/2752)、[kintone/js-sdk#3433](https://github.com/kintone/js-sdk/issues/3433)

一方、cli-kintoneの `plugin upload` は、公式のREST API ([プラグインを読み込む](https://cybozu.dev/ja/kintone/docs/rest-api/plugins/add-plugin/)、[プラグインを更新する](https://cybozu.dev/ja/kintone/docs/rest-api/plugins/update-plugin/)) を使ってアップロードします。
画面の操作に依存しないため、より安定した動作が期待できます。

具体的な使い方は、後半の「パッケージングツール」「アップローダー」で紹介します。

## 変化3: AIを前提とした開発と公式MCPサーバー

この1年で、Claude Codeなどのコーディングエージェントを使った開発がかなり一般的になった印象です。

そうした中で、サイボウズからもkintone開発向けの **MCPサーバー** が2つ提供されています。
2025版では紹介していなかったので、今回あわせて紹介します。

https://cybozu.dev/ja/kintone/ai/

### kintone MCP Server: テスト用アプリとデモデータを作る

kintone MCP Serverは、AIエージェントからkintoneのアプリやレコードを操作できる公式のローカルMCPサーバーです。
2025年8月にv1.0.0が公開されました。

https://github.com/kintone/mcp-server

普段の業務でAIからkintoneを操作するのに使えるのはもちろん、プラグイン開発でも活用できます。

プラグインの動作確認には、フィールドを一通り揃えたアプリと、ある程度の件数のレコードが必要です。
これを手作業で用意するのは手間です。

kintone MCP Serverには、アプリの作成、フィールドの追加、レイアウトの設定、レコードの追加といったツールが揃っています。
そのため、次のように頼むだけで、テスト環境を用意できます。

> 文字列、数値、日付、ドロップダウン、テーブルを含む案件管理アプリを作って、ダミーのレコードを30件登録して

2026年も機能追加が続いています。
プラグイン開発に関係しそうなものを挙げます。

- アプリに設定されたJavaScript/CSSの取得 (`kintone-get-customization`、v1.11.0)
- フォームのレイアウトの部分的な変更 (`kintone-patch-form-layout`、v1.13.0)
- レコードのコメントの取得・追加 (v1.5.0)
- スペースの取得・作成・更新・削除 (v1.6.0〜v1.9.0)
- kintone全体の横断検索 (`kintone-search`、v1.4.0)

https://github.com/kintone/mcp-server/blob/main/CHANGELOG.md

### kintone Documentation MCP Server: AIに正しいAPI仕様を参照させる

kintone Documentation MCP Serverは、cybozu.devのドキュメントをAIエージェントから検索できる公式のリモートMCPサーバーです。
2026年6月にベータ版が公開され、7月に正式版になりました。

https://cybozu.dev/ja/kintone/ai/kintone-documentation-mcp-overview/

AIエージェントがコードを書くときに、最新の公式ドキュメントやAPIの更新情報、ベストプラクティスを参照できるようになります。
ドキュメントの検索だけでなく、kintoneのクエリ文字列を検証する `check_query` といったツールも提供されています。

2つのMCPサーバーを組み合わせた使い方は、公式の記事でも紹介されています。

https://cybozu.dev/ja/kintone/ai/reliable-kintone-customization-with-mcp/

### REST APIのOpenAPI Specification (OAS)

2026年8月には、kintone REST APIの [OpenAPI Specification (OAS)](https://www.openapis.org/) が公開されました。
MCPサーバーとあわせて、AIにkintoneの仕様を伝える手段のひとつとして活用できます。

https://github.com/kintone/openapi-spec

OASは、REST APIの仕様を機械が読める形式で記述するための標準的なフォーマットです。
Postmanなどのツールで読み込めるのはもちろん、AIエージェントにREST APIを正しく呼ばせるためのコンテキストとしても使えます。

---

ここからは、2025版と同じ形式で、カテゴリごとの技術スタックと開発環境を見ていきます。

## 開発言語: TypeScript

**選択肢**: JavaScript、TypeScript、など

**採用**: TypeScript (変更なし)

TypeScriptを採用する理由は2025版と変わりません。
ただし、変化1で紹介したJavaScript APIを使う上では、型定義に注意が必要です。

### 型定義 (@kintone/dts-gen)

2025版で「最新のJavaScript APIへの型定義の追従はまだ行われていない」と書きました。
残念ながら、2026年12月時点でもこの状況は変わっていません。

`@kintone/dts-gen` に同梱されている `kintone.d.ts` は2024年1月から更新されておらず、変化1で紹介したAPIの型定義は含まれていません。
不足分を追加するPRは出ているので、マージされるのを待っている状態です。

https://github.com/kintone/js-sdk/pull/3882

当面は、型定義をプロジェクト内で追加して対応する必要があります。

```typescript
// 例: 必要なAPIの型定義を自前で追加する
declare namespace kintone.app {
  function getFormFields(): Promise<Record<string, unknown>>;
}
```

### APIクライアント (@kintone/rest-api-client)

`@kintone/rest-api-client` は引き続き利用しています。
2026年は横断検索API (`/k/v1/search.json`) に対応した `SearchClient` などが追加されました。

なお、v7でNode.jsの最低バージョンが22に上がっています。
cli-kintoneや `@kintone/dts-gen` も同様なので、開発環境のNode.jsのバージョンに注意してください。

## ビルドツール/バンドラー: Rsbuild

**選択肢**: Vite、Webpack、Rollup、Rsbuild、esbuildなど

**採用**: Rsbuild (変更なし)

kintoneプラグインでは、エントリーポイント (`desktop.js`、`mobile.js`、`config.js`など) ごとに、依存を全て1つのファイルにまとめる必要があります。
この制約の詳細は[2025版の記事](https://zenn.dev/tasshi/articles/kintone-plugin-tech-stack-2025#kintoneプラグインの制約)をご覧ください。

2026年もこの制約自体は変わっていないため、引き続きRsbuildを採用しています。

### Rsbuild 2での設定の変更

2026年4月にRsbuild 2.0がリリースされました。

https://rsbuild.rs/blog/v2-0

v2では、2025版で紹介した `performance.chunkSplit` が非推奨になりました。
代わりにトップレベルの `splitChunks` オプションを使います。

```js
{
  // Rsbuild 1.x
  // performance: { chunkSplit: { strategy: "all-in-one" } },

  // Rsbuild 2.x
  splitChunks: false,
}
```

旧オプションもまだ動作はしますが、新しい `splitChunks` に移行しておくと良さそうです。

:::message alert
`splitChunks: false` を指定しても、動的インポート (`import()`) を使っていると、別のチャンクファイルが出力されてしまいます。
動的インポートを使う場合は、Rspackの `output.asyncChunks` も無効化しておきましょう。

```js
{
  splitChunks: false,
  tools: {
    rspack: {
      output: { asyncChunks: false },
    },
  },
}
```
:::

::::details Vite 8 (Rolldown) について

2026年3月にリリースされたVite 8では、内部のバンドラーがRollupからRolldownに置き換わりました。

https://vite.dev/blog/announcing-vite8

ただ、Rolldownでも「複数のエントリーポイントを、それぞれ1ファイルにまとめる」ことは、1回のビルドではできません。
`output.codeSplitting: false` は単一エントリーの場合にしか使えず、複数エントリーで指定するとエラーになります。
この機能の要望はRolldownのissueにありますが、2026年12月時点ではロードマップに入っていないようです。

https://github.com/rolldown/rolldown/issues/10193

Vite 8のEnvironment APIを使って、エントリーごとに環境を定義すれば、1回の `vite build` コマンドで全エントリーをビルドすることはできます。
ただし、内部的にはエントリーの数だけビルドが走ります。
また、Environment API自体もまだRC段階です。

このため、kintoneプラグイン開発では、引き続きRsbuildのほうが素直に扱えると考えています。

:::message
cli-kintoneの `plugin init` で生成される公式のTypeScriptテンプレートは、webpackを採用しています。
また、esbuildは複数エントリーでもデフォルトでCode Splittingが無効なので、この制約を満たしやすいバンドラーです。
:::

::::

## Linter、Formatter: ESLint、Prettier

**選択肢**: ESLint + Prettier、Biome、oxlint + oxfmt

**採用**: ESLint + Prettier + `@cybozu/eslint-config` (変更なし)

Linter/Formatterについても引き続き ESLint + Prettier を採用しています。

### @cybozu/eslint-config v26

`@cybozu/eslint-config` は2026年7月にv26がリリースされ、ESLint 10に対応しました。

https://github.com/cybozu/eslint-config

v26ではESMへの移行やレガシー設定 (eslintrc) の廃止があり、プリセットのインポートパスも変わっています。

```js
// v25まで
import presetsReactTypescriptPrettier from "@cybozu/eslint-config/flat/presets/react-typescript-prettier";

// v26から
import presetsReactTypescriptPrettier from "@cybozu/eslint-config/presets/react-typescript-prettier";
```

### @cybozu/oxlint-config について

2025版では、Biomeを採用しない理由として「サイボウズから `@cybozu/eslint-config` 相当の設定プリセットが提供されていない」ことを挙げました。

2026年には、Rust製の高速なLinterである [oxlint](https://oxc.rs/) 向けのプリセットが、サイボウズから公開されました。

https://github.com/cybozu/oxlint-config

`@cybozu/eslint-config` のルールセットを移植したもので、kintoneカスタマイズ向けのプリセット (`kintone-customize`) も用意されています。
oxlint本体もv1系で安定しており、2026年7月には型情報を使ったLint (type-aware linting) も安定版になりました。

一方で、`@cybozu/oxlint-config` はまだ0.x系であるため、現時点では私はまだESLintを採用しています。

とはいえ、サイボウズ公式のプリセットがあるという点で、2025年とは状況が大きく変わりました。
Lintの速度に課題を感じている場合は、有力な選択肢になると思います。

## パッケージングツール: cli-kintone (plugin pack)

**選択肢**: cli-kintone (旧ツールの `@kintone/plugin-packer` はメンテナンス終了)

**採用**: cli-kintone の `plugin pack`

パッケージングはcli-kintoneの `plugin pack` コマンドで行います。

```bash
cli-kintone plugin pack \
  --input ./lib/manifest.json \
  --output ./dist/plugin.zip \
  --private-key ./private.ppk
```

変化2で紹介したとおり、`--input` にはディレクトリではなくマニフェストファイルのパスを指定します。
開発用のマニフェストでパッケージングしたいときは、`--input` を `./lib/manifest.dev.json` などに変えるだけです。

https://cli.kintone.dev/guide/commands/plugin-pack/

## アップローダー: cli-kintone (plugin upload)

**選択肢**: cli-kintone (旧ツールの `@kintone/plugin-uploader` はメンテナンス終了)

**採用**: cli-kintone の `plugin upload`

アップロードはcli-kintoneの `plugin upload` コマンドで行います。

```bash
cli-kintone plugin upload \
  --input ./dist/plugin.zip \
  --base-url https://example.cybozu.com \
  --username $KINTONE_USERNAME \
  --password $KINTONE_PASSWORD
```

https://cli.kintone.dev/guide/commands/plugin-upload/

## AIによる開発支援: kintoneの公式MCPサーバー

**選択肢**: kintone MCP Server、kintone Documentation MCP Server

**採用**: kintone MCP Server + kintone Documentation MCP Server

変化3で紹介した2つのMCPサーバーは、どちらもリポジトリの `.mcp.json` に設定して、チームで共有しています。

![Claude Codeで、プロジェクトの.mcp.jsonにあるkintone-docsとkintoneの2つのMCPサーバーを有効にするか確認する画面](/images/kintone-plugin-tech-stack-2026/claude-code-mcp-servers-found.png)

### kintone Documentation MCP Server

kintone Documentation MCP ServerはリモートMCPサーバーなので、ローカルで起動する必要はありません。
エンドポイントのURLを設定するだけで使えます。

```json:.mcp.json
{
  "mcpServers": {
    "kintone-docs": {
      "type": "http",
      "url": "https://mcp.cybozu.dev/mcp"
    }
  }
}
```

### kintone MCP Server

kintone MCP ServerはローカルMCPサーバーなので、開発環境で起動する必要があります。
提供形式はいくつかありますが、プラグイン開発ではnpmパッケージ (`@kintone/mcp-server`) を使うのが扱いやすいと思います。
プラグイン開発の環境にはすでにNode.jsがあるので、devDependenciesに追加するだけで使えます。
また、ほかの依存パッケージと同じように、バージョンをlockfileで固定・管理できます。

```bash
pnpm add -D @kintone/mcp-server
```

kintone MCP Serverには、kintoneの認証情報が必要です。
認証情報そのものはリポジトリにコミットせず、環境変数から渡すようにします。

```json:.mcp.json
{
  "mcpServers": {
    "kintone": {
      "type": "stdio",
      "command": "pnpm",
      "args": ["exec", "kintone-mcp-server"],
      "env": {
        "KINTONE_BASE_URL": "${KINTONE_BASE_URL}",
        "KINTONE_USERNAME": "${KINTONE_USERNAME}",
        "KINTONE_PASSWORD": "${KINTONE_PASSWORD}"
      }
    }
  }
}
```

提供形式ごとの設定方法は、クイックスタートをご覧ください。

https://cybozu.dev/ja/kintone/ai/kintone-mcp-quickstart/

## まとめ

改めて、2026年時点のkintoneプラグイン開発の技術スタックは次のとおりです。

| カテゴリ             | 採用                                                                                                                                  |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| 言語               | [TypeScript](https://www.typescriptlang.org/)                                                                                       |
| ビルドツール           | [Rsbuild](https://rsbuild.rs/)                                                                                                      |
| Linter/Formatter | [ESLint](https://eslint.org/) + [Prettier](https://prettier.io/) + [@cybozu/eslint-config](https://github.com/cybozu/eslint-config) |
| パッケージングツール       | [cli-kintone](https://cli.kintone.dev/) (`plugin pack`)                                                                             |
| アップローダー          | [cli-kintone](https://cli.kintone.dev/) (`plugin upload`)                                                                           |
| AIによる開発支援        | [kintone MCP Server](https://github.com/kintone/mcp-server)、[kintone Documentation MCP Server](https://cybozu.dev/ja/kintone/ai/kintone-documentation-mcp-overview/) |

技術スタックの骨格は2025年から大きくは変わっていません。
一方で、周辺の環境には様々な変化がありました。

- JavaScript APIが拡充され、情報の取得やUIの操作・構築などがJavaScript APIで実現できるようになった
- 開発ツールがcli-kintoneに統合され、旧ツールはメンテナンスが終了した
- AIを使った開発が広がり、kintoneでも公式のMCPサーバーが提供されている

型定義の追従や、バンドル時の制約など、引き続き改善を期待したい点もあります。
2027年にどうなっているかも楽しみです。

2025版で紹介したテンプレートも、2026年時点の技術スタックに更新しました。

https://github.com/tasshi-me/kintone-plugin-template

この記事が、kintoneプラグイン開発に取り組む方の参考になれば幸いです！
