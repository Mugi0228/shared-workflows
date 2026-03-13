# shared-workflows

再利用可能な GitHub Actions ワークフロー集。

## check-docs — ドキュメント整合性チェック

ドキュメントの存在・APIルートの網羅性・DBテーブルの網羅性をチェックする再利用可能ワークフロー。

### 使い方

プロジェクトの CI ワークフローに以下を追加:

```yaml
jobs:
  docs-check:
    uses: Mugi0228/shared-workflows/.github/workflows/check-docs.yml@main
    with:
      required_docs: "docs/api.md,docs/db-schema.md,docs/setup.md"
      api_dir: "app/api"
      api_doc: "docs/api.md"
      db_doc: "docs/db-schema.md"
      tables: "profiles,skill_sheets,skills"
```

### inputs

| 名前 | 必須 | 説明 |
|------|------|------|
| `required_docs` | ✅ | 必須ドキュメント一覧（カンマ区切り） |
| `api_dir` | - | APIルートのディレクトリ（例: `app/api`） |
| `api_doc` | - | APIドキュメントのパス（例: `docs/api.md`） |
| `db_doc` | - | DB設計書のパス（例: `docs/db-schema.md`） |
| `tables` | - | チェック対象テーブル一覧（カンマ区切り） |

### チェック内容

1. **必須ドキュメントの存在チェック** — `required_docs` で指定されたファイルが存在するか
2. **APIルート網羅性** — `api_dir` 内の `route.ts` / `route.js` が `api_doc` に記載されているか
3. **DBテーブル網羅性** — `tables` のテーブル名が `db_doc` に記載されているか

`api_dir`/`api_doc` や `db_doc`/`tables` を省略すると、該当チェックはスキップされます。
