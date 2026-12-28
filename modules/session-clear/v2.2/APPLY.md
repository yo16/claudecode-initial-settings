# session-clear v2.2

> この文書は Claude Code が読んで実行する導入手順書です。
> 現在のリポジトリに対して、以下の手順を上から順に実行してください。
> 既存のファイルや設定と衝突する場合は、上書きせずユーザーに確認してください。

## 概要

作業の切りのいいところで、Claude Code がコンテキストの使用量をスクリプトで測り、閾値（既定は上限の 50%、70%、80%、90% の 4 段階）を超えたときだけ、ユーザーに `/clear`（会話の消去）を勧めるようにします。一度勧めたら、次の段階に上がるまで勧めません。上限が分からないモデルでは、公式文書で上限を調べて `.claude/session-clear.json` に書き足します。勧める前に、残作業がすべて beads の Issue になっていることと、会話の中にしかない情報が残っていないことを確かめます。閾値は `.claude/session-clear.json` で変えられます。

## 前提条件

- `beads@v2.0` 以降が適用済みであること。確認: `.claude/rules/beads.md` が存在し、その中に「裏方」という語が含まれる（beads v1 のルールには含まれない）。`bd info` が成功する
- Node.js がインストールされていること。確認: `node --version` が成功する。ネイティブのインストーラで入れた Claude Code は Node.js を使わないので、入っていないことがある

前提条件を満たさない場合は、手順に進まずユーザーに報告してください。

## 手順

### 1. ルールファイルを配置する

`files/session-clear.md` を、現在のリポジトリの `.claude/rules/session-clear.md` にコピーしてください。`.claude/rules/` ディレクトリがなければ作成してください。

`.claude/rules/session-clear.md` が既に存在する場合は、次のように扱ってください。

- 既存の内容が session-clear v1 の `../v1/files/session-clear.md` 、v2.0 の `../v2.0/files/session-clear.md`、v2.1 の `../v2.1/files/session-clear.md` のいずれかと一致している（ローカルで改変されていない）場合は、`files/session-clear.md` で置き換えてください。置き換えたことをユーザーに報告してください。
- 一致しない場合は上書きせず、既存の内容と `files/session-clear.md` の差分をユーザーに示して、どうするか確認してください。

### 2. 使用量を測るスクリプトを配置する

`files/context-usage.js` を、現在のリポジトリの `.claude/scripts/context-usage.js` にコピーしてください。`.claude/scripts/` ディレクトリがなければ作成してください。

`.claude/scripts/context-usage.js` が既に存在する場合は、次のように扱ってください。

- 既存の内容が session-clear v2.0 の `../v2.0/files/context-usage.js` か、v2.1 の `../v2.1/files/context-usage.js` と一致している（ローカルで改変されていない）場合は、`files/context-usage.js` で置き換えてください。置き換えたことをユーザーに報告してください。
- 一致せず、`files/context-usage.js` とも異なる場合は上書きせず、差分をユーザーに示して、どうするか確認してください。

一致しているかを比べるときは、改行コードの違い（CRLF と LF）を無視してください。手順 1 も同じです。

このスクリプトは、Claude Code が保存している会話の記録（`~/.claude/projects/` 配下、`CLAUDE_CONFIG_DIR` があればその配下）を読むだけで、リポジトリの外には何も書き込みません。

### 3. 閾値の設定ファイルを配置する

`files/session-clear.json` を、現在のリポジトリの `.claude/session-clear.json` にコピーしてください。既に存在する場合は、閾値を変えていたり、モデルの上限を書き足していたりする可能性があるので、触らずにそのまま残してください。

### 4. スクリプトの実行を許可する

区切りごとにスクリプトを実行するたびに許可を求められないよう、`.claude/settings.json` の `permissions.allow` に次の 1 項目を加えてください。

```
Bash(node .claude/scripts/context-usage.js)
```

- `.claude/settings.json` がなければ、次の内容で作成してください。

```json
{
  "permissions": {
    "allow": [
      "Bash(node .claude/scripts/context-usage.js)"
    ]
  }
}
```

- 既にある場合は、既存の内容をすべて残したまま、`permissions.allow` の配列に上の項目を追加してください。`permissions` や `allow` のキーがなければ作ってください。同じ項目が既にあれば何もしないでください。

### 5. スクリプトを試す

`node .claude/scripts/context-usage.js` を実行し、出力された JSON をユーザーに示してください。`error` が出た場合は、その内容をユーザーに報告してください。`level` が `null` の場合は、手順 1 で置いたルールの「上限が分からないとき」に従って上限を調べ、`.claude/session-clear.json` に書き足してから、もう一度実行してください。

## 完了条件

適用後、次をすべて確認し、結果をユーザーに報告してください。

- [ ] `.claude/rules/session-clear.md` が存在し、内容が `files/session-clear.md` と一致している
- [ ] `.claude/scripts/context-usage.js` が存在し、内容が `files/context-usage.js` と一致している
- [ ] `.claude/session-clear.json` が存在する
- [ ] `.claude/settings.json` の `permissions.allow` に `Bash(node .claude/scripts/context-usage.js)` が含まれ、もともとあった他の設定が失われていない
- [ ] `node .claude/scripts/context-usage.js` が `used_tokens`、`context_window_tokens`、`level` を含む JSON を出力する（公式文書でも上限を確かめられなかったモデルでは、`context_window_tokens` と `level` が `null` でよい）

## 導入記録

`.claude/claudecode-initial-settings-history.txt` の末尾に次の 1 行を追記してください。ファイルがなければ、先頭行に `# claudecode-initial-settings の導入記録。Claude Code への指示ではない。` を書いて作成してください。

```
session-clear@v2.2 <今日の日付 YYYY-MM-DD>
```
