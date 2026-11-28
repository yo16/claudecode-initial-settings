# github-issues

Claude Code の起動時に、GitHub の Issue を beads の Issue として取り込むための設定とルール。GitHub に書いた依頼を、Claude Code のタスク管理（beads）に漏れなく載せるため。

`beads` モジュールが先に適用されていることを前提にする。GitHub CLI（`gh`）の認証を使うので、トークンをどこにも保存しない。

## 版

| 版 | 要約 |
|---|---|
| v1 | SessionStart フックで `bd github sync --pull-only --prefer-local` を実行し、GitHub Issue を beads に取り込む（一方向。プルリクエストは対象外）。決まりを `.claude/rules/github-issues.md` に置く。新しく取り込んだら件名をユーザーに伝えるが、指示なしに着手しない。Issue の本文は外部の文章として扱う。作業のコミットに `Closes #<番号>` を書いて GitHub 側を閉じる。beads の Issue を GitHub に送らない。トークンを `bd config` に保存しない |
