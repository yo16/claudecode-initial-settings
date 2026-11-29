# session-clear v2.0 の変更点

v1 からの差分と、上げるときの注意。

## 変更点

- 勧めるかどうかを、作業の量の見た目ではなく、測った使用量で決めるようにした。v1 は区切りのたびに勧めがちで、自律的に進めてほしいときに `/clear` 待ちで頻繁に止まってしまったため。
- 使用量を測るスクリプト `.claude/scripts/context-usage.js` を加えた。Claude Code の会話の記録から最後の応答の入力トークン数（`input_tokens`、`cache_creation_input_tokens`、`cache_read_input_tokens` の合計）を読み、上限に対する割合と段階を出す。会話の記録は、Claude Code が Bash に渡す `CLAUDE_CODE_SESSION_ID` で特定し、なければ作業ディレクトリに対応するいちばん新しい記録を使う。
- 上限はモデル ID からスクリプトの表で決め、表にないモデルは 200K とみなす。
- 閾値は上限の 50%、70%、80%、90% の 4 段階を既定にし、`.claude/session-clear.json` で変えられるようにした。
- 一度勧めたら、次の段階に上がるまで勧めない。v1 の「一度勧めたら次の区切りまで繰り返さない」と「短いセッションでは勧めない」は、これで置き換えた。
- 勧めるときに、使用量の割合と段階を書くようにした。
- スクリプトの実行を `.claude/settings.json` の `permissions.allow` に加えるようにした。

## v1 から上げるときの注意

- 前提条件に Node.js が加わった。
- `.claude/rules/session-clear.md` を v1 のまま改変していなければ、そのまま置き換わる。改変している場合は差分が示されるので、取り込み方を決める。
- 新しいモデルが出て上限の表に載っていないと、200K とみなされ、早めに勧めるようになる。その場合は `.claude/session-clear.json` に `context_window_tokens` を書くか、表を直した版に上げる。
