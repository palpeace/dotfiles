# AGENTS.md

このリポジトリは chezmoi のソース（Public）。`.chezmoiroot` により `home/` 以下がホームディレクトリに展開される。

## ルール

- **Public に置くのは「組み方」だけ。** 認証情報、実行時の状態、ログ、固有名詞（社名・顧客名・社内ホスト名など）は置かない。
  - 秘密や固有の値はリポジトリ外のファイルに置き、ここからは読み込むだけにする（例: `~/.gitconfig.work`、`~/.config/zsh/secrets.zsh`）。
  - 置かない語（社名・社内の IP の範囲・自分用の道具の名前など）は、リポジトリ外の `~/.config/dotfiles-guard/deny` に1行1つの正規表現で書く。コミットと push のたびに `.githooks/check-private` が、足す行・ファイルの名前・メッセージと照らして止める。
- **ユーザースコープ（`~/.claude`、`~/.codex`、`~/.gemini`）に入るものは、すべてこのリポジトリで宣言する。**
  - 既存キーを残したい JSON などは `modify_` スクリプトで必要なキーだけを書き換える。
- **ブートストラップが終わったら、手で何もインストールしない。** 必要なものはここに書いてから `chezmoi apply` する。
  - OS の土台（ログインシェルの zsh、git、curl など）は apt で入れ、`bootstrap.sh` に書く。
  - sudo が要るそれ以外のもの（WSL の設定、Docker、SSH サーバ、Chrome）は `home/dot_local/bin/setup-*` に書き、`run_onchange_after_30-system-services` から呼ぶ。
  - ユーザーのツール（chezmoi、gh、gitleaks など）は mise で入れ、`home/dot_config/mise/config.toml` に書く。
  - ログインシェルは mise で入れない（バージョン更新でパスが変わるとログインできなくなるため）。
- **GitHub Actions は利用しない。** 検査はローカルのフック（pre-commit・commit-msg・pre-push の、公開しない語の検査と gitleaks）で行う。

## 変更の手順

1. `home/` 以下を編集する
2. `chezmoi diff` で差分を確認する
3. `chezmoi apply` する
4. コミットする（コミット時に公開しない語の検査、push 時にそれと gitleaks が自動で走る）

## 構成の要点

- `chezmoi apply` の中で入れるもの: mise のツール（`run_onchange_before_10`）、AI エージェント CLI（`run_onchange_after_10`）、Claude Code のプラグイン（`11`）、herdr の連携（`12`、サーバを再起動してもエージェントの会話が再開される）、補完（`20`）、yazi のプラグイン（`21`）、WSL の設定・Docker・SSH サーバ・Chrome（`30`、sudo が要る）。
- herdr の判定表（agent detection manifest）に規則を足すときは、`home/dot_config/herdr/agent-overlays/<agent>.toml` に足す規則だけを書く。`herdr-manifest-overlay` が herdr の取ってきた最新の表に足して上書き（`~/.config/herdr/agent-detection/`）を作り、systemd の `herdr-manifest-overlay.path` が表の更新のたびに作り直す（`run_onchange_after_13`）。上書きは表を丸ごと置き換えるので、手で書くと herdr の表の更新を受け取れなくなる。
- C: が小さい端末では、`setup-docker-data-disk` で Docker のイメージ・コンテナ・ビルドのキャッシュを別の VHDX（D: など）に置ける。端末ごとに選び、`/etc/docker-data-disk.conf` がある端末でだけ働く。WSL の起動のたびに Windows のタスクがディスクをつなぎ、つなげなければ containerd と docker を起動しない。名前付きボリュームは WSL のディスクに残す。Docker 29 からイメージは containerd の置き場（`/var/lib/containerd`）にあるので、`data-root` を変えるだけではイメージは移らない。
- 更新は `update-system` にまとめる（dotfiles・apt・mise・sheldon・claude / codex / agy・herdr の連携）。herdr サーバの再起動は、herdr が必要と判定したとき（`restart_needed`）だけ案内する。
- AI エージェントのグローバル指示は `home/dot_config/ai-rules/global_rules.md` の1本で、各 CLI の読む場所へ symlink する（Claude Code: `~/.claude/CLAUDE.md`、codex: `~/.codex/AGENTS.md`、agy: `~/.gemini/config/AGENTS.md`）。Claude Code が CLAUDE.md の代わりに AGENTS.md を読むのはプロジェクトの階層だけで、`~/.claude/AGENTS.md` は読まない。CLI を足すときは symlink も足す。
- Claude Code のスキルは `home/dot_claude/skills/` に置く。毎回守らせたい規則はスキルではなく `global_rules.md` に書く（スキルは必要になったときにしか読まれない）。

## 落とし穴

- スクリプトでテンプレート（`{{ }}`）が展開されるのは `.tmpl` 拡張子のときだけ。`run_onchange_` にハッシュを埋めるなら必ず `.tmpl` にする。
- `chezmoi apply` は最初に失敗したところで全体が止まる。`modify_` スクリプトは失敗しても入力をそのまま返し、apply を止めない。
- ファイルは辞書順に配置されるので、新しいマシンでは `.claude/` を処理する時点で `~/.config/mise/config.toml` がまだ無い。そこで mise のツールを使うなら、`MISE_GLOBAL_CONFIG_FILE` でソースの設定を読ませる（`modify_settings.json.tmpl`）。
- `~/.claude.json` は Claude Code が実行時に書く大きなファイルなので、`modify_` で書かない。MCP やプラグインは公式 CLI（`claude mcp add` / `claude plugin install`）で入れる。
- 公式インストーラはシェルの設定ファイルに PATH を書き足すことがある（agy は PATH が通っていても4ファイルに足す）。インストールと更新の前後で退避して戻す。
- apt が `systemd-binfmt` を再起動すると WSL の Windows 連携（`WSLInterop`）の登録が消え、`wsl.exe` や `wslview` が動かなくなる。`setup-wsl` が `/etc/binfmt.d/WSLInterop.conf` を置いて防ぐ。
- Codex の TUI は既定で共有のデーモンにつなぎ、フックはデーモンの環境で動く。デーモンは最初に起動したペインの `HERDR_PANE_ID` を持ち続けるので、herdr の連携が別のペインに記録してしまう。`run_onchange_after_12` が `daemon_auto_start` を切っている。
- 標準コマンド（`ls` `cat` `rm` `cd`）を alias で上書きしない。Claude Code はシェルの alias を引き継いでコマンドを実行する。
