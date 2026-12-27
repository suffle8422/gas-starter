# gas-starter

ASIDE + mise + pnpm + ESLint v10 flat config で構成された Google Apps Script 開発環境テンプレート。

## 技術スタック

| 役割 | 採用技術 |
|------|---------|
| ランタイム管理 | [mise](https://mise.jdx.dev/) (Node.js 26 / pnpm 12) |
| ビルド | rollup + rollup-plugin-typescript2 |
| デプロイ | [@google/clasp](https://github.com/google/clasp) |
| テスト | Jest + ts-jest |
| Lint / Format | ESLint v10 (flat config) + GTS + Prettier |

## 必要なツール

- [mise](https://mise.jdx.dev/) — Node.js / pnpm のバージョン管理

```sh
brew install mise
```

## セットアップ

### 1. Node.js・pnpm・依存パッケージをインストール

```sh
mise install
```

`pnpm install` は `mise install` 完了後に自動実行される。

### 2. clasp の認証

```sh
pnpm exec clasp login
```

ブラウザが開くので Google アカウントで認証する。

### 3. clasp 設定ファイルを作成

example ファイルをコピーして実際の ID を設定する。

```sh
cp .clasp-dev.json.example .clasp-dev.json
cp .clasp-prod.json.example .clasp-prod.json
```

#### scriptId の確認方法

[script.google.com](https://script.google.com) でプロジェクトを開き、  
「プロジェクトの設定」→「スクリプト ID」をコピーする。

新規プロジェクトの場合は `clasp create` で作成すると `.clasp.json` が自動生成されるので、その値を転記する。

```sh
mise exec -- clasp create --type standalone --title "プロジェクト名"
```

#### parentId について

スプレッドシートやドキュメントに**コンテナバインド**するスクリプトの場合のみ設定する。  
値はバインド先ファイルの URL から取得する。

| ファイル種別 | URL の例 |
|------------|---------|
| スプレッドシート | `https://docs.google.com/spreadsheets/d/**{parentId}**/edit` |
| ドキュメント | `https://docs.google.com/document/d/**{parentId}**/edit` |

**スタンドアロンスクリプト**の場合は `parentId` フィールドを削除してよい。

```json
{
  "scriptId": "YOUR_SCRIPT_ID",
  "rootDir": "dist"
}
```

## 開発ワークフロー

```sh
mise run build        # TypeScript をビルド
mise run test         # Jest でテスト実行
mise run lint         # ESLint でリント
mise run deploy       # dev 環境へデプロイ（lint → test → build → clasp push -f）
mise run deploy:prod  # prod 環境へデプロイ（lint → test → build → clasp push）
mise run logs         # Apps Script のログを tail
```
