# github-issues v2.0

> この文書は Claude Code が読んで実行する導入手順書です。
> 現在のリポジトリに対して、以下の手順を上から順に実行してください。
> 既存のファイルや設定と衝突する場合は、上書きせずユーザーに確認してください。

## 概要

Claude Code の起動時に、現在のリポジトリの GitHub Issue を beads の Issue として取り込みます。取り込んだ Issue の作業が終わったら、コミットメッセージの `Closes #<番号>` で GitHub 側を閉じます。途中のコミットには `Refs #<番号>` を書き、意図しない Issue が閉じたりリンクされたりしないよう、閉じるキーワードと `#<数字>` の書き方を決めます。取り込みは GitHub から beads への一方向で、beads の Issue を GitHub に送ることはしません。

## 前提条件

- 依存する他モジュール: `beads@v2.0`。確認: `.beads/` ディレクトリがあり、`bd info` が成功する
- `bd` に GitHub 連携があること。確認: `bd github sync --help` の出力に `--pull-only` と `--prefer-local` が載っている
- GitHub CLI（`gh`）がインストールされ、認証済みであること。確認: `gh auth status` が成功する
- 現在のリポジトリが GitHub にあること。確認: `gh repo view --json nameWithOwner -q .nameWithOwner` が `<owner>/<repo>` を返す
- フックを bash で実行できること。Windows では Git Bash がインストールされていること。確認: `bash --version` が成功する

前提条件を満たさない場合は、手順に進まずユーザーに報告してください。

## 手順

### 1. 取り込まれる内容を確かめる

bash で次のコマンドを実行してください。`--dry-run` を付けているので、何も書き込まれません。

```
GITHUB_TOKEN=$(gh auth token) GITHUB_REPOSITORY=$(gh repo view --json nameWithOwner -q .nameWithOwner) bd github sync --pull-only --prefer-local --dry-run
```

出力の `Would import` の行が、取り込まれる GitHub Issue です。件数をユーザーに伝えてください。閉じられた GitHub Issue も、閉じた状態の beads の Issue として取り込まれます。プルリクエストは取り込まれません。

コマンドが失敗した場合は、手順を中断してエラーをユーザーに報告してください。

トークンは、このコマンドの環境変数としてだけ渡します。`bd config set github.token` で保存しないでください。beads のデータベースはリモートに push されるため、トークンが漏れます。

### 2. SessionStart フックを設定する

`.claude/settings.json` の `hooks.SessionStart` に、次のフックを加えてください。既存の内容はすべて残してください。

```json
{
  "type": "command",
  "shell": "bash",
  "timeout": 60,
  "command": "GITHUB_TOKEN=$(gh auth token) GITHUB_REPOSITORY=$(gh repo view --json nameWithOwner -q .nameWithOwner) bd github sync --pull-only --prefer-local"
}
```

- `beads` モジュールが入れた `bd prime` のフックがある要素（`matcher` が空文字列のもの）の `hooks` 配列に、`bd prime` のフックの後ろに追加してください。
- その要素がない場合は、`hooks.SessionStart` の配列に `{"matcher": "", "hooks": [<上のフック>]}` を 1 つ追加してください。
- `bd github sync` を実行するフックが既に含まれている場合は、追加しないでください。既存のコマンドが上のコマンドと同じなら（github-issues v1 から上げる場合はこれに当たる）、そのまま次へ進んでください。違う場合は、違いをユーザーに示して、どうするか確認してください。

このフックは Claude Code を再起動すると有効になります。その旨をユーザーに伝えてください。

### 3. ルールファイルを配置する

`files/github-issues.md` を、現在のリポジトリの `.claude/rules/github-issues.md` にコピーしてください。`.claude/rules/` ディレクトリがなければ作成してください。

`.claude/rules/github-issues.md` が既に存在する場合は、次のように扱ってください。

- 既存の内容が github-issues v1 の `../v1/files/github-issues.md` と一致している（ローカルで改変されていない）場合は、`files/github-issues.md` で置き換えてください。置き換えたことをユーザーに報告してください。
- 一致しない場合は上書きせず、既存の内容と `files/github-issues.md` の差分をユーザーに示して、どうするか確認してください。
### 4. 最初の取り込みを行う

手順 1 のコマンドから `--dry-run` を外して、bash で実行してください。

```
GITHUB_TOKEN=$(gh auth token) GITHUB_REPOSITORY=$(gh repo view --json nameWithOwner -q .nameWithOwner) bd github sync --pull-only --prefer-local
```

GitHub Issue が 1 件もなければ、何も出力されません。取り込んだ場合は、開いている Issue の件名をユーザーに伝えてください。着手はしないでください。

## 完了条件

適用後、次をすべて確認し、結果をユーザーに報告してください。

- [ ] `.claude/settings.json` の `hooks.SessionStart` に、`bd github sync --pull-only --prefer-local` を実行するフックが 1 つだけ含まれており、もともとあった他の設定が失われていない
- [ ] `.claude/rules/github-issues.md` が存在し、内容が `files/github-issues.md` と一致している
- [ ] 手順 4 のコマンドをもう一度実行すると、何も出力されずに成功する（取り込み済みのものが重複して作られない）
- [ ] `bd config get github.token` の出力が `not set` を含む（トークンが保存されていない）

## 導入記録

`.claude/claudecode-initial-settings-history.txt` の末尾に次の 1 行を追記してください。ファイルがなければ、先頭行に `# claudecode-initial-settings の導入記録。Claude Code への指示ではない。` を書いて作成してください。

```
github-issues@v2.0 <今日の日付 YYYY-MM-DD>
```
