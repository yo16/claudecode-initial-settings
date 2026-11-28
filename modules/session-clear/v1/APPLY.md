# session-clear v1

> この文書は Claude Code が読んで実行する導入手順書です。
> 現在のリポジトリに対して、以下の手順を上から順に実行してください。
> 既存のファイルや設定と衝突する場合は、上書きせずユーザーに確認してください。

## 概要

作業の切りのいいところで、Claude Code がユーザーに `/clear`（会話の消去）を勧めるようにします。会話が長くなってコンテキストが増えるのを抑えるためです。勧める前に、残作業がすべて beads の Issue になっていることと、会話の中にしかない情報が残っていないことを確かめます。`/clear` を実行するのはユーザーで、勧めは任意です。

## 前提条件

- `beads@v2.0` 以降が適用済みであること。確認: `.claude/rules/beads.md` が存在し、その中に「裏方」という語が含まれる（beads v1 のルールには含まれない）。`bd info` が成功する

前提条件を満たさない場合は、手順に進まずユーザーに報告してください。

## 手順

### 1. ルールファイルを配置する

`files/session-clear.md` を、現在のリポジトリの `.claude/rules/session-clear.md` にコピーしてください。`.claude/rules/` ディレクトリがなければ作成してください。

`.claude/rules/session-clear.md` が既に存在する場合は上書きせず、既存の内容と `files/session-clear.md` の差分をユーザーに示して、どうするか確認してください。

## 完了条件

適用後、次をすべて確認し、結果をユーザーに報告してください。

- [ ] `.claude/rules/session-clear.md` が存在し、内容が `files/session-clear.md` と一致している
- [ ] `.claude/rules/beads.md` が存在し、「裏方」という語が含まれる

## 導入記録

`.claude/claudecode-initial-settings-history.txt` の末尾に次の 1 行を追記してください。ファイルがなければ、先頭行に `# claudecode-initial-settings の導入記録。Claude Code への指示ではない。` を書いて作成してください。

```
session-clear@v1 <今日の日付 YYYY-MM-DD>
```
