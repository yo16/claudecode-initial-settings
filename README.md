# claudecode-initial-settings

Claude Code 用の共通ルールを、版付きで管理して各プロジェクトに配布するためのリポジトリ（配布元）。

複数のプロジェクトで共通して使いたいルールや設定を、`~/.claude/` 配下のグローバル設定ではなく、各リポジトリの `CLAUDE.md` や `.claude/` 配下に置くための仕組み。グローバルに置くと更新がすべてのプロジェクトに即座に波及するため、版を固定して取り込めるようにしている。詳しくは [docs/requirements.md](docs/requirements.md) を参照。

## 使い方

1. ルールを取り込みたいプロジェクトのリポジトリで Claude Code を起動する。
2. 次のように指示する。`<module-name>` と `<version>` は、下のモジュール一覧にあるモジュール名と版（例: `beads` と `v2.0`）に置き換える。

```
https://github.com/yo16/claudecode-initial-settings.git を、このリポジトリの外の一時ディレクトリに clone して。clone した中にある modules/<module-name>/<version>/APPLY.md を読んで、このリポジトリに適用して。
適用が終わったら、clone した一時ディレクトリを削除して。
```

3. Claude Code が配布元を GitHub から一時ディレクトリに clone して手順を実行し、完了条件を確認して報告する。clone は適用後に削除される。内容を確認してコミットする。

配布元を手元に clone しておく必要はない。複数のモジュールを一度に指示してもよい。導入後のファイルは、各プロジェクトで自由に改変してよい。

## 新しいリポジトリの初期設定

新しいリポジトリを作ったら、そのリポジトリで Claude Code を起動して、次のプロンプトをそのまま貼り付ける。全モジュールの最新版をまとめて適用する。書き換える箇所はない。

```
https://github.com/yo16/claudecode-initial-settings.git を、このリポジトリの外の一時ディレクトリに clone して。clone した中にある次の APPLY.md を、上から順に 1 つずつ読んで、このリポジトリに適用して。
前提条件を満たさないモジュールは飛ばして次に進み、飛ばしたモジュールと理由を最後にまとめて報告して。
適用が終わったら、clone した一時ディレクトリを削除して。

- modules/japanese/v2.1/APPLY.md
- modules/one-question/v1/APPLY.md
- modules/git-autonomous/v1/APPLY.md
- modules/beads/v2.0/APPLY.md
- modules/handoff/v3.0/APPLY.md
- modules/session-clear/v2.2/APPLY.md
- modules/github-issues/v2.0/APPLY.md
- modules/infra-readme/v1/APPLY.md
- modules/service-readme/v1/APPLY.md
- modules/github-actions/v2.0/APPLY.md
- modules/repo-env/v1/APPLY.md
- modules/ui-less-text/v1.0/APPLY.md
- modules/smallpiece-link/v1/APPLY.md
- modules/smallpiece-intro/v1.0/APPLY.md
```

- 貼り付ける前に、リポジトリを git で管理して push 先のリモートを設定し、`bd` 1.3.2 以上をインストールしておく。`git-autonomous` と `beads` の前提条件である。`github-issues` を使うなら、リモートを GitHub に置き、GitHub CLI（`gh`）をインストールして認証しておく。Windows では Git Bash も要る。`session-clear` を使うなら、Node.js をインストールしておく。
- 要らないモジュールは、その行を消してから貼り付ける。`service-readme` は、Web サービスなど利用者に公開するものを作るプロジェクトで使う。`ui-less-text` は、人が操作する画面を作るプロジェクトで使う。`smallpiece-link` は、Small Piece へのリンクを置くプロジェクトだけで使う。`smallpiece-intro` は、Small Piece の HP で紹介するサイトを作るプロジェクトだけで使う。HP のリポジトリは非公開なので、そこに Issue を作れるアカウントで `gh` を認証しておく。
- 行の順番は変えない。`handoff` は、`git-autonomous` と `beads` が先に適用されていることを前提にしている。`session-clear` と `github-issues` は、`beads` が先に適用されていることを前提にしている。`service-readme` は、`infra-readme` が作る「インフラ」節を使うので、その後に置く。
- `github-issues` は、適用時にそのリポジトリの GitHub Issue を beads に取り込む。閉じられた Issue も、閉じた状態で取り込まれる。
- `github-actions` は、既にワークフローがあるリポジトリでは、消費を減らせる箇所を点検して報告する。ワークフローは書き換えない。
- `repo-env` は、OS の環境変数に頼っている箇所がリポジトリにあれば、点検して報告する。ファイルも OS の設定も書き換えない。
- `ui-less-text` は、そのリポジトリが使っているアイコンのセットを調べて報告する。既存の画面は書き換えない。
- 適用の途中で、`service-readme` はサービスの段階や URL などを、`smallpiece-link` は `utm_source` に使うサービス名を尋ねる。答えると続きが進む。
- `smallpiece-intro` は、既に公開しているサイトがあれば報告する。適用時には Issue を登録しない。
- このプロンプトは版やモジュールを追加するたびに書き換えており、常に最新版を指している。

## モジュール一覧

| モジュール | 内容 | 最新版 |
|---|---|---|
| [japanese](modules/japanese/) | ユーザーとのやり取りを日本語で行う。時刻は、指定されない限り日本時間（JST）で話す。フォントによって読めない丸数字を使わない | v2.1 |
| [one-question](modules/one-question/) | ユーザーへの質問を一度に 1 つだけにする。まとめて尋ねない | v1 |
| [git-autonomous](modules/git-autonomous/) | git の add、commit、push を適切なタイミングで自律的に行う | v1 |
| [beads](modules/beads/) | beads（`bd`）でタスクを管理する | v2.0 |
| [handoff](modules/handoff/) | 停止するたびに git と beads の状態を揃え、まっさらなコンテキストから再開できるようにする。進められるところでは止まらない | v3.0 |
| [session-clear](modules/session-clear/) | 切りのいいところでコンテキストの使用量を測り、閾値を超えたときだけ、残作業がすべて beads に記録されていることを確かめてから `/clear` を勧める。コンテキストの量を抑えるため | v2.2 |
| [github-issues](modules/github-issues/) | Claude Code の起動時に GitHub の Issue を beads に取り込み、作業のコミットで GitHub 側を閉じる。Issue を閉じるキーワードと `#<番号>` の参照を、意図どおりに使い分ける | v2.0 |
| [github-actions](modules/github-actions/) | GitHub Actions の無料枠（実行時間と保存容量）を節約して使う。枠はアカウント全体で共有しているため | v2.0 |
| [repo-env](modules/repo-env/) | 環境変数を Windows のシステム環境変数などの OS の設定に置かず、リポジトリの中で管理する。プロジェクト間で値が混ざるのを防ぎ、端末を移りやすくするため | v1 |
| [ui-less-text](modules/ui-less-text/) | 画面（UI）の文字を減らし、ボタン、状態、種類をアイコン、記号、色で伝える。AI が作る画面は文字が多くなりやすく、使う人が疲れるため | v1.0 |
| [smallpiece-link](modules/smallpiece-link/) | Small Piece（smallpiece.jp）へのリンクに GA4 用の UTM パラメータを付ける | v1 |
| [smallpiece-intro](modules/smallpiece-intro/) | サイトを公開したら、Small Piece の HP のリポジトリの GitHub Issue に、HP でサイトを紹介してリンクを張るタスクを登録する | v1.0 |
| [infra-readme](modules/infra-readme/) | 使用する外部サービスなど、インフラの情報を `README.md` に書いて最新に保つ | v1 |
| [service-readme](modules/service-readme/) | サービス名、段階、URL、公開日、UptimeRobot monitor ID などサービスの基本情報を `README.md` に書いて最新に保つ | v1 |

版ごとの要約は、各モジュールの `README.md` にある。

## 導入記録

適用先の `.claude/claudecode-initial-settings-history.txt` に、導入したモジュールと版が 1 行ずつ記録される。参考情報であり、Claude Code への指示ではない。

## 保守する人へ

- 仕様: [docs/requirements.md](docs/requirements.md)
- 特定のタスク向けのノウハウ集（配布しない参考情報）: [docs/knowhow/](docs/knowhow/)
- このリポジトリでの Claude Code の使い方: [CLAUDE.md](CLAUDE.md)
- 新しい版を作るときは [templates/APPLY.template.md](templates/APPLY.template.md) をコピーして埋める。公開済みの版のディレクトリは書き換えず、新しい版を作る。
- 版は `vN.M` の形（例: `v1.0`、`v2.0`、`v2.1`）。新しいモジュールの初版は `v1.0`。要素の追加など少し大きな変更は N を上げ、指示の言い回しなど小さな変更は M を上げる。`v1` の表記で公開済みの初版はそのまま残し、その次は `v2.0`。
