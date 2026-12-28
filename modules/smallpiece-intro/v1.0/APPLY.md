# smallpiece-intro v1.0

> この文書は Claude Code が読んで実行する導入手順書です。
> 現在のリポジトリに対して、以下の手順を上から順に実行してください。
> 既存のファイルや設定と衝突する場合は、上書きせずユーザーに確認してください。

## 概要

このリポジトリで作った Web サイトを公開したら、Claude Code が Small Piece の HP のリポジトリ（`yo16/yo16_base_2024_4`）の GitHub Issue に、「HP でサイトを紹介し、リンクを張る」タスクを登録するようにします。適用時には Issue を登録しません。

## 前提条件

- GitHub CLI（`gh`）がインストールされ、認証されていること。`gh auth status` で確認する。
- `gh` のアカウントで HP のリポジトリを読め、Issue が有効であること。次のコマンドが成功し、`hasIssuesEnabled` が `true` であることを確認する。このリポジトリは非公開なので、権限のないアカウントでは失敗する。

  ```
  gh repo view yo16/yo16_base_2024_4 --json hasIssuesEnabled,viewerPermission
  ```

- 現在のリポジトリが、HP のリポジトリそのものではないこと。`git remote get-url origin` で確認する。
- 依存する他モジュール: なし

前提条件を満たさない場合は、手順に進まずユーザーに報告してください。

## 手順

### 1. ルールファイルを配置する

`files/smallpiece-intro.md` を、現在のリポジトリの `.claude/rules/smallpiece-intro.md` にコピーしてください。`.claude/rules/` ディレクトリがなければ作成してください。

`.claude/rules/smallpiece-intro.md` が既に存在する場合は上書きせず、既存の内容と `files/smallpiece-intro.md` の差分をユーザーに示して、どうするか確認してください。

### 2. 既に公開しているサイトがあるかを調べて報告する

`README.md` などから、このリポジトリのサイトが既に公開されているかを調べ、次のいずれかをユーザーに報告してください。ここでは Issue を登録しないでください。

- **公開していない、またはサイトがない**: 「公開済みのサイトなし」と報告する。
- **公開している**: 次のコマンドで、そのサイトを紹介する Issue が HP のリポジトリにあるかを調べる。あればその URL を報告する。なければ、サイト名と URL を示し、紹介のタスクを登録したければ指示してほしいと伝える。既に HP で紹介済みのことや、紹介しないと決めていることがあるため、指示なしには登録しない。

  ```
  gh issue list -R yo16/yo16_base_2024_4 --state all --limit 1000 --json number,title,state,url
  ```

## 完了条件

適用後、次をすべて確認し、結果をユーザーに報告してください。

- [ ] `.claude/rules/smallpiece-intro.md` が存在し、内容が `files/smallpiece-intro.md` と一致している
- [ ] ユーザーへの報告に、手順 2 の結果を含めている
- [ ] 手順 1 で置いたファイルと導入記録のほかに、このモジュールの適用による変更がない（`git status` で確認する）

## 導入記録

`.claude/claudecode-initial-settings-history.txt` の末尾に次の 1 行を追記してください。ファイルがなければ、先頭行に `# claudecode-initial-settings の導入記録。Claude Code への指示ではない。` を書いて作成してください。

```
smallpiece-intro@v1.0 <今日の日付 YYYY-MM-DD>
```
