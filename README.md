
# Skills README

このディレクトリは、Codex エージェント向けの運用スキル（`*/SKILL.md`）を集約したものです。  
他リポジトリへ展開する際に、用途と適用タイミングを統一し、作業品質を安定させることを目的とします。

## 1. 目的

- 実装・レビュー・検証・ドキュメント作成の手順を標準化する
- 担当者やセッションが変わっても、判断基準と出力品質をそろえる
- 重要作業（DB操作、実API検証、仕様更新など）の抜け漏れを防ぐ

## 2. 展開時の基本方針

- 各スキルは `skills/<skill-name>/SKILL.md` の構成で配置する
- スキル本文には少なくとも以下を含める
  - 使うタイミング（トリガー）
  - 最小実行フロー（手順）
  - 参照先（README / references / docs/tasks など）
  - 完了チェック（Done条件）
- 破壊的操作や外部接続を伴う作業は、事前確認ルールを明記する
- 1つのスキルで責務を広げすぎず、用途ごとに分割する

## 3. 運用ルール（品質維持）

- 依頼内容がスキル説明に一致した場合は、該当スキルを優先適用する
- 複数候補がある場合は、最小セットでカバーする
- 実施ログには「どのスキルを使ったか」を残す
- スキル更新時は、影響する参照先（README / docs/tasks / テンプレート）も同時更新する
- スキルを新規追加した場合は、この一覧にも追記する

## 4. スキルカテゴリ一覧

### 4-1. バックエンド実装・品質

| Skill | 主用途 | 典型トリガー |
| --- | --- | --- |
| `hono-backend` | Hono API の設計/実装/ルーティング/ミドルウェア整理 | APIエンドポイント追加・修正 |
| `zod-backend` | 入力バリデーション、型安全な parse 設計 | query/body/path の検証追加 |
| `drizzle-backend` | Drizzle スキーマ・マイグレーション運用 | DB構造変更、seed更新 |
| `backend-testing` | バックエンドのテスト設計/実装（Vitest など） | 正常系/異常系テスト追加 |
| `backend-review` | バックエンド差分レビューの観点統一 | PRレビュー、変更リスク確認 |

### 4-2. フロントエンド実装・改善

| Skill | 主用途 | 典型トリガー |
| --- | --- | --- |
| `frontend-guidelines` | apps/service・apps/management の実装規約適用 | 画面実装、既存UI修正 |
| `refactor-frontend-feature` | 大規模 feature の責務分離と挙動維持リファクタ | 巨大コンポーネントの整理 |
| `react-best-practices` | React/Next.js の性能・再レンダ最適化観点適用 | パフォーマンス改善、設計見直し |

### 4-3. API/仕様/設計ドキュメント

| Skill | 主用途 | 典型トリガー |
| --- | --- | --- |
| `api-specs-docs` | API詳細仕様（docs/specs/apis）作成・更新 | API仕様書の更新依頼 |
| `openapi-generation` | OpenAPI更新と型生成の反映 | OpenAPI修正後の型同期 |
| `implementation-design-alignment` | 実装と設計書の差分整理・反映 | 実装準拠で設計書更新 |
| `mockoon-openapi-refresh` | OpenAPI example 修正と Mockoon 反映 | モック応答更新 |
| `docs-pdf-export` | docs 配下の PDF 出力標準化 | 設計書のPDF納品 |
| `message-catalog-error-messages` | UIエラーメッセージの共通カタログ運用 | 文言追加・差し替え |

### 4-4. テスト設計（ドキュメント系）

| Skill | 主用途 | 典型トリガー |
| --- | --- | --- |
| `integration-test-cases` | 結合テスト項目の作成（TSV/CSV） | 画面/機能単位の試験項目作成 |
| `scenario-test-cases` | 横断シナリオテスト項目の作成 | 管理画面〜API〜バッチ連携試験 |

### 4-5. 実行環境・運用検証

| Skill | 主用途 | 典型トリガー |
| --- | --- | --- |
| `runtime-api-verification` | 実HTTP/SSEを叩いた再現・検証 | 「実際にAPIを叩いて確認」依頼 |
| `deeplab-auth-bootstrap` | 検証前の認証セッション確立 | 管理画面ログイン、token準備 |
| `dev-db-ops` | 開発環境DBの安全操作手順 | truncate/seed/件数確認 |
| `docker-backend` | Dockerfile/Compose による実行整備 | コンテナ起動、イメージ設計確認 |
| `quality-check-on-demand` | format/lint/typecheck の実行フロー統一 | 品質チェック依頼 |
| `mastra-usage` | Mastra エージェント/ワークフロー運用判断 | Agent/Workflow 実装時 |
| `openai-api-usage` | OpenAI API の安全・安定運用 | API利用設計、レート制御検討 |

### 4-6. タスク管理・PR運用

| Skill | 主用途 | 典型トリガー |
| --- | --- | --- |
| `backlog-task-intake` | Backlog課題の取り込み・タスク化 | 新規課題の着手 |
| `backlog-child-task` | Backlog子タスクの起票 | 作業分割が必要 |
| `backlog-deploy-issue` | デプロイ不具合チケット作成/更新 | デプロイ障害の整理 |
| `bugfix-spec-alignment` | 不具合修正の最終整合チェック | 修正完了直前の確認 |
| `github-pr-creator` | PR本文整形と作成手順の統一 | PR作成依頼 |
| `gh-pr-review-reply` | PRレビューコメント対応 | 指摘対応・返信 |
| `gh-pr-review-reply-reviewer` | レビュアー側コメント品質の統一 | レビュー実施時 |

### 4-7. 画面設計キャプチャ

| Skill | 主用途 | 典型トリガー |
| --- | --- | --- |
| `service-design-screen-capture` | サービス画面のSPキャプチャと drawio 差し替え | 画面設計書の図版更新 |

## 5. 推奨導入手順（他リポジトリ向け）

1. 既存開発フローを棚卸しし、必要カテゴリを選ぶ（最初は 3〜6 個程度）。
2. 各スキルの `SKILL.md` から、プロダクト固有の用語・パス・コマンドを置換する。
3. `references/` に一次情報（README、運用手順、環境情報）を揃える。
4. 試験導入期間を設け、実案件で適用しながら手順を短く修正する。
5. 月次で未使用スキルを整理し、重複・肥大化を解消する。

## 6. メンテナンス指針

- 変更が多い領域（認証、DB、デプロイ、API仕様）は優先的に更新する
- スキル本文は「読み切れる長さ」を維持し、詳細は `references/` へ分離する
- 実績のないルールは残さず、運用で使われたチェック項目を優先する

---

最終更新: 2026-06-01
