<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# IDEONQ Clinic — クリニック受付・待合キュー・予約スケジュール管理 UI デモ (Clinic Management UI Showcase)

クリニックの受付・待合キュー、予約・診察室スケジュール、サンプルカルテ、スタッフ向け運用チェックリストの流れを示す**オフラインの静的 Web デモ**です。すべての操作をブラウザのメモリ内に留め、合成データだけを使う、依存関係のない vanilla JavaScript の**クリニック管理 UI プロトタイプ**です。

<p>
  <a href="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml"><img src="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml/badge.svg" alt="Verify public showcase"></a>
  <a href="https://ideonq-clinic.vercel.app"><img src="https://img.shields.io/badge/demo-Vercel-000000?logo=vercel&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white" alt="Node.js 20 or newer">
  <img src="https://img.shields.io/badge/JavaScript-vanilla%20ES%20modules-F7DF1E?logo=javascript&logoColor=black" alt="Vanilla JavaScript ES modules">
  <img src="https://img.shields.io/badge/dependencies-none-blue" alt="No external dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a>
</p>

![ideonq-clinic demo](docs/demo.gif)

[**▶ インタラクティブな Web デモを開く**](https://ideonq-clinic.vercel.app)

> **Public demonstration only.** Every person, record, schedule, clinic, and event shown here is invented. This repository contains **no production backend, real health records, authentication system, database schema, credentials, or deployment configuration.**

IDEONQ Clinic Public Showcase は、IDEONQ Clinic の製品方針と画面フローを紹介する独立した静的 Web デモです。実際の医療機関の運用システムを公開したり、実在の患者情報を使ったりするプロジェクトではありません。

**[インタラクティブな Web デモを開く](https://ideonq-clinic.vercel.app)** — 4 ステップのガイド付きワークフロー、レスポンシブレイアウト、合成カルテのドロワーを含みます。

- API 呼び出し、サインイン、Cookie、分析、ブラウザストレージ、外部依存関係はありません。
- サンプルの患者、予約、クリニック名はすべて明示的に架空です。
- 変更はメモリ内に留まり、再読み込みでリセットされます。
- ロール切り替えはデモ UI だけを変更し、認可は実装していません。
- 非公開の臨床バックエンド、ソース履歴、データベースマイグレーション、認証情報、運用設定は**含まれていません**。

### Features

- **ダッシュボード** — 受付、待機、診察中、完了の件数と、診察室 1・2・3 の状況
- **受付 · 待合キュー** — 待機中 / 診察中 / 完了のボード。患者名、受付コード、診察室で検索し、呼び出しと完了処理を行う
- **状態遷移** — `대기 중`（待機中）→ `호출`（呼び出し）→ `완료`（完了）。完了した受付は、このデモ操作では再開できない
- **仮想受付の追加** — `DEMO-P-` コードの仮想患者を待合キューに追加する
- **予約 · 診察室スケジュール** — 読み取り専用のタイムライン。到着・予約の状態と診察室の割り当てを表示する。実際の予約は作成しない
- **サンプルカルテ** — 来院一覧から読み取り専用のサンプルカルテ詳細パネルを開く。個人情報、診断、処方、実際の診療記録はない
- **運用チェックリスト** — 仮想の運用項目 4 件を切り替えると進捗が更新される
- **4 ステップのガイドデモ** — 仮想受付の登録 → 診察室への呼び出し → サンプルカルテを開く → 完了処理
- **ロール切り替え（UI シミュレーション）** — 管理者、医師、受付スタッフ。表示されるメニューだけが変わり、権限チェックではない
- **レスポンシブレイアウト** — 画面サイズに合わせたレイアウト、モバイルメニュー、詳細パネル

| ロール | 表示される画面 |
| --- | --- |
| 管理者 | ダッシュボード、受付 · 待機、予約 · スケジュール、診療作業、運用チェック |
| 医師 | ダッシュボード、予約 · スケジュール、診療作業 |
| 受付スタッフ | ダッシュボード、受付 · 待機、予約 · スケジュール、運用チェック |

すべての操作はブラウザのメモリ内だけで行われ、再読み込みすると初期化されます。デモのソースにはサーバーリクエスト、Cookie、ローカルストレージはなく、公開範囲のテストが `fetch`、`XMLHttpRequest`、`WebSocket`、外部 URL、`localStorage`、`sessionStorage` を遮断します。ロール切り替えは**セキュリティ権限の実装ではなく、UI シミュレーション**です。

### Workflow

```mermaid
flowchart LR
    A[仮想受付を登録] --> B[待機中]
    B --> C[呼び出し]
    C --> D[サンプルカルテを確認]
    D --> E[完了]
```

```mermaid
flowchart TD
    A[Browser demo] --> B[UI views]
    B --> C[In-memory model]
    C --> D[Synthetic fixtures]
```

ガイドデモは、上記の受付フローをブラウザ内だけで進めます。下の構成図はこの公開ショーケースだけを説明しており、デプロイ構成や非公開バックエンドではありません。

### Quickstart

Node.js 20 以上。外部パッケージはインストールしません。

```bash
npm run serve
```

ブラウザで `http://127.0.0.1:4173` にアクセスします。`tools/serve.mjs` は `demo/` だけを提供し、`127.0.0.1:4173` にバインドします。デモファイルだけを確認する場合は、`demo/index.html` を静的 Web サーバーで提供しても構いません。

```bash
npm test
```

`node --test tests/*.test.mjs` で、合成データ、状態遷移、検索、ロール別メニュー、公開範囲の境界を確認します。GitHub Actions の `Verify public showcase` は、push と pull request で Node.js 22 を使って `npm test` を実行します。

### Tech Stack

| 領域 | 使用技術 |
| --- | --- |
| UI | HTML, CSS, vanilla JavaScript ES modules |
| 状態 | ブラウザメモリ上の合成データ (`demo/model.mjs`, `demo/sample-data.mjs`) |
| アイコン | リポジトリに含まれる Lucide SVG (`demo/icons.mjs`) |
| ローカルサーバー | Node.js `http` (`tools/serve.mjs`)、外部パッケージなし |
| テスト | Node.js 組み込みテストランナー |
| CI | GitHub Actions, Node.js 22 |
| 公開デモ | [ideonq-clinic.vercel.app](https://ideonq-clinic.vercel.app) |

### Repository Structure

```text
.
├── .github/workflows/verify.yml   # push と pull request で npm test
├── demo/
│   ├── index.html                 # ドキュメントシェル
│   ├── app.mjs                    # 描画と操作
│   ├── model.mjs                  # メモリ内の状態、フィルター、状態変更
│   ├── sample-data.mjs            # 架空のフィクスチャ
│   ├── icons.mjs                  # 自己完結した Lucide SVG アイコン
│   └── styles.css                 # レスポンシブレイアウト
├── docs/
│   ├── ARCHITECTURE.md
│   └── PUBLIC-SCOPE.md
├── tests/
│   ├── model.test.mjs
│   └── public-scope.test.mjs
├── tools/serve.mjs                # 127.0.0.1:4173 で demo/ を配信する静的サーバー
├── package.json
├── LICENSE
├── SECURITY.md
└── THIRD_PARTY.md
```

### プロジェクト範囲

| 含む | 含まない |
| --- | --- |
| 独立した HTML/CSS/JavaScript UI | 元の非公開 Flutter アプリの全ソース |
| 合成データとローカル操作 | 認証・認可、医療情報の暗号化の実装 |
| 画面フローと技術文書 | API サーバー、PostgreSQL、マイグレーション |
| 自動テスト、静的ファイル | バックアップ・復旧、運用インフラ、秘密情報 |

このデモは、製品の**業務フローとインターフェースを説明するための短縮版**です。実際の診療記録の作成、個人情報の処理、医療機関の運用、セキュリティ水準の証明、本番サービスのデプロイに使ってはいけません。

公開/非公開の分離原則は[公開範囲](docs/PUBLIC-SCOPE.md)、簡略化した構造は[アーキテクチャ](docs/ARCHITECTURE.md)を参照してください。
アイコンのライセンス表示は [THIRD_PARTY.md](THIRD_PARTY.md) にあります。セキュリティとプライバシーの案内は [SECURITY.md](SECURITY.md) にあります。

`npm run serve` を実行し、`http://127.0.0.1:4173` を開き、ローカルのテストスイートとして `npm test` を実行します（Node.js 20+）。

**医療機器、電子カルテシステム、本番利用可能なクリニックソリューションではありません。** 患者データや臨床判断には使用しないでください。

### License

**このショーケースリポジトリのコードのみ**が [MIT License](LICENSE) の下で利用できます。IDEONQ の名称および識別標章は商標として許諾されません。このライセンスは、別個の非公開 IDEONQ リポジトリや第三者のコードには適用されません。
