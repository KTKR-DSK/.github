# .github

Organization-wide GitHub configurations and reusable workflows.

## Reusable Workflows

### Claude Code (`claude-reusable.yml`)

Claude Code Action を使用するための共通ワークフローです。

#### 使い方

各リポジトリで以下のようにワークフローを作成してください：

```yaml
# .github/workflows/claude.yml
name: Claude Code

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, assigned]
  pull_request_review:
    types: [submitted]

jobs:
  claude:
    if: |
      (github.event_name == 'issue_comment' && contains(github.event.comment.body, '@claude')) ||
      (github.event_name == 'pull_request_review_comment' && contains(github.event.comment.body, '@claude')) ||
      (github.event_name == 'pull_request_review' && contains(github.event.review.body, '@claude')) ||
      (github.event_name == 'issues' && (contains(github.event.issue.body, '@claude') || contains(github.event.issue.title, '@claude')))
    uses: KTKR-DSK/.github/.github/workflows/claude-reusable.yml@main
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

#### 入力パラメータ

| パラメータ | 説明 | デフォルト |
|-----------|------|-----------|
| `trigger_phrase` | Claudeをトリガーするフレーズ | `@claude` |
| `additional_claude_args` | 追加のClaude引数 | `''` |

#### 必要なシークレット

- `CLAUDE_CODE_OAUTH_TOKEN`: Claude Code の OAuth トークン

#### 含まれる権限

- `contents: write` - ブランチ作成、コミット、プッシュ
- `pull-requests: write` - PR作成・更新
- `issues: write` - Issue操作
- `actions: read` - CI結果の読み取り

#### 許可されるツール

デフォルトで以下のコマンドが許可されています：
- `gh pr:*` - PR操作
- `gh issue:*` - Issue操作
