# session-clear v2.1 の変更点

v2.0 からの差分と、上げるときの注意。

## 変更点

- 上限の表にないモデルを 200K とみなすのをやめた。上限が分からないときは `context_window_tokens`、`used_percent`、`level` を `null` にし、`/clear` を勧めない。v2.0 では、上限が 1M の新しいモデルで実際の約 5 倍の割合が出て、11% ほどの使用量で「56%」と勧めてしまったため。
- 上限の表に `claude-opus-5-6`、`claude-sonnet-5-6` などを加え、上限が 200K のモデルも表に載せた。
- `level` が `null` のときは、判定できなかったこととモデル ID を、会話で 1 回だけ報告に書くようにした。表が古くなったことに気づけるようにするためである。
- `thresholds_tokens`（トークン数の閾値）を設定していれば、上限が分からないモデルでも段階を判定する。

## v2.0 から上げるときの注意

- 前提条件は v2.0 と同じ。
- `.claude/rules/session-clear.md` と `.claude/scripts/context-usage.js` を改変していなければ、そのまま置き換わる。改変している場合は差分が示されるので、取り込み方を決める。
- `.claude/session-clear.json` は変わらない。v2.0 の誤りを避けるために `context_window_tokens` を書いていたなら、消してよい。残すと、どのモデルにもその値が使われる。
- 表にない新しいモデルでは `/clear` が勧められなくなる。勧めてほしければ、`context_window_tokens` を書くか、表を直した版に上げる。
