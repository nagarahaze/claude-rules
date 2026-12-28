# claude-rules

> 作者が自分用に作った決まりとひな形です。ほかの環境で期待どおりに動くことや、Claude の作業結果が改善することは保証しません。取り込む前に内容を確認してください。

すべてのプロジェクトで使う Claude Code の決まりと、新しいプロジェクトのひな形です。個人の情報は入れません。このリポジトリだけで使えます。

![全体図。Claude が読むファイルと、~/.claude、claude-rules、claude-plugins の関係](references/overview.png)

## 前提となるソフト
インストールは自分で行います。確認コマンドは PowerShell、zsh、bash で共通です。

| ソフト | 何に使うか | 区分 | 有無の確認 | 入手先 |
| --- | --- | --- | --- | --- |
| Git | clone と更新 | ZIP で入手する場合は不要 | `git --version` | https://git-scm.com/downloads |
| Claude Code | 決まりを読んで使う | 必須 | `claude --version`(デスクトップアプリだけの場合は、アプリが開けること) | https://code.claude.com/docs/en/setup |

`user/CLAUDE.md` と `assets/` を使うのに、ほかのソフトは要りません。Python を使う作業がある場合だけ Python(入手先 <https://www.python.org/downloads/>)が必要です。ないときの対処は `user/CLAUDE.md` の「Python」にあります。

## 使い方

`CLAUDE.md` の `@` の取り込みは、手元のファイルのパスを指定する仕組みです。そのため、このリポジトリを手元に置いて使います。環境ごとの標準シェル(Windows は PowerShell、macOS は zsh、Linux は bash)を使います。

1. このリポジトリを clone します(3つの環境で同じコマンドです)。取得に認証が必要な場合は、先に GitHub の認証を済ませます。HTTPS なら `gh auth login` と `gh auth setup-git`([GitHub CLI](https://cli.github.com/))、SSH ならパスフレーズの入力なしで使える鍵を用意します。clone 先のパスには空白を入れないでください。
   ```
   git clone https://github.com/nagarahaze/claude-rules "$HOME/Documents/Claude/Projects/claude-rules"
   ```
   Git を使わない場合は、GitHub のリポジトリのページで「Code」→「Download ZIP」を選び、展開したフォルダを `claude-rules` の名前で同じ場所に置きます。
2. 自分だけのフォルダ `~/Documents/Claude/Local/` と、ユーザー側の `~/.claude/CLAUDE.md` を用意します。下のコマンドは、無いフォルダとファイルをひな形(`assets/local/`、`assets/user/`)から作り、`~/.claude/CLAUDE.md` に `@` の行が無ければ足します。すでにある内容は残ります(UTF-8)。clone 先を変えた場合は、コマンドの `Documents/Claude/Projects/claude-rules` と、できたファイルの `@` の行を置き換えます(区切りは `/`)。

   **Windows(PowerShell)**
   ```powershell
   $repo = "$HOME\Documents\Claude\Projects\claude-rules"
   $local = "$HOME\Documents\Claude\Local"
   $file = "$HOME\.claude\CLAUDE.md"
   New-Item -ItemType Directory -Force $local, "$HOME\.claude" | Out-Null
   if (-not (Test-Path "$local\secrets.md")) { Copy-Item "$repo\assets\local\secrets.md" "$local\secrets.md" }
   if (-not (Test-Path $file)) { Copy-Item "$repo\assets\user\CLAUDE.md" $file }
   $line = '@~/Documents/Claude/Projects/claude-rules/user/CLAUDE.md'
   if (-not ((Get-Content $file -Encoding UTF8) -contains $line)) { [IO.File]::AppendAllText($file, "`n$line`n") }
   ```

   **macOS(zsh)、Linux(bash)**
   ```sh
   repo="$HOME/Documents/Claude/Projects/claude-rules"
   local_dir="$HOME/Documents/Claude/Local"
   file="$HOME/.claude/CLAUDE.md"
   mkdir -p "$local_dir" "$HOME/.claude"
   [ -e "$local_dir/secrets.md" ] || cp "$repo/assets/local/secrets.md" "$local_dir/secrets.md"
   [ -e "$file" ] || cp "$repo/assets/user/CLAUDE.md" "$file"
   line='@~/Documents/Claude/Projects/claude-rules/user/CLAUDE.md'
   tr -d '\r' < "$file" | grep -qxF "$line" || printf '\n%s\n' "$line" >> "$file"
   ```

   `Local` の `secrets.md` を開き、必要な項目を書きます。未記載は `(none)` のままにします。
3. Claude を開き直し、`/memory` を実行して、読み込まれる指示ファイルを確かめます。`/context` でも確認できます。外のファイルの読み込みについて確認が表示されたら、内容を確かめて許可します。

### 新しいプロジェクトで使う
プロジェクトのフォルダで実行します。`CLAUDE.md` がすでにある場合は、上書きしません。写したあと、中身を書き換えます。そのプロジェクトだけの決まりやスキルは、そのリポジトリの `.claude/` に置きます。

**Windows(PowerShell)**
```powershell
if (-not (Test-Path CLAUDE.md)) { Copy-Item "$HOME\Documents\Claude\Projects\claude-rules\assets\project\CLAUDE.md" CLAUDE.md }
```

**macOS(zsh)、Linux(bash)**
```sh
[ -e CLAUDE.md ] || cp "$HOME/Documents/Claude/Projects/claude-rules/assets/project/CLAUDE.md" CLAUDE.md
```

### 更新
clone した場合は、次のコマンドを実行します(3つの環境で同じです)。ZIP の場合は、入手し直してフォルダを置き換えます。次に Claude を開いたときから効きます。
```
git -C "$HOME/Documents/Claude/Projects/claude-rules" pull
```

### いつ読まれるか
| 時期 | 読まれるもの |
| --- | --- |
| セッションの開始時 | `~/.claude/CLAUDE.md` と `@` 先の `user/CLAUDE.md`、プロジェクトの `CLAUDE.md` と `CLAUDE.local.md`、`paths` の無い rules |
| 対象のファイルを読んだとき | `paths` 付きの rules(`~/.claude/rules/` と `.claude/rules/`) |
| 作業で必要なとき | `~/Documents/Claude/Local/` の該当するファイル |
| 自動では読まれない | `README.md`、`references/`、ひな形(写した先が読まれる) |

クラウドのセッションには PC の `~/.claude` と `Local/` が持ち込まれないため、そこで必要な決まりは各プロジェクトの `CLAUDE.md` に書きます。

### rules を足したとき
拡張子やフォルダを限る決まりは、このリポジトリの `rules/` に置きます。どのファイルにも `paths` を付けます(すべての作業で守る決まりは `user/CLAUDE.md` に書きます)。`~/.claude/rules/` の決まりの `paths` は作業フォルダからの相対なので、拡張子で限る場合は `**/*.py` のように書きます。`rules/` は、最初の決まりを作るときに作ります。

`~/.claude/rules/` は取得元ごとに「持ち主/リポジトリ名」の階層で分けます。このリポジトリの分は `~/.claude/rules/nagarahaze/claude-rules` を `rules/` へのリンクにします。一度作れば、`git pull` で増えたファイルもそのまま対象になります。コピーは使いません。clone を移した場合は、リンクを外して作り直します。

**Windows(PowerShell)** ジャンクションを使います。
```powershell
$link = "$HOME\.claude\rules\nagarahaze\claude-rules"
New-Item -ItemType Directory -Force "$HOME\.claude\rules\nagarahaze" | Out-Null
if (-not (Test-Path $link)) { New-Item -ItemType Junction -Path $link -Target "$HOME\Documents\Claude\Projects\claude-rules\rules" | Out-Null }
```

**macOS(zsh)、Linux(bash)**
```sh
link="$HOME/.claude/rules/nagarahaze/claude-rules"
mkdir -p "$HOME/.claude/rules/nagarahaze"
[ -e "$link" ] || ln -s "$HOME/Documents/Claude/Projects/claude-rules/rules" "$link"
```

リンクを外すときは、リンクだけを消します。Windows は `(Get-Item "$HOME\.claude\rules\nagarahaze\claude-rules").Delete()`、macOS と Linux は `rm "$HOME/.claude/rules/nagarahaze/claude-rules"`(末尾に `/` を付けない)です。

リンクを作ったら Claude を開き直し、対象のファイルを読ませてから `/context` で決まりが読み込まれたかを確かめます。

### 外し方
`~/.claude/CLAUDE.md` をエディタで開き、足した行を消して保存します。rules のリンクを作った場合は、「rules を足したとき」の手順で外します。写したプロジェクトの `CLAUDE.md` は残ります。

| 環境 | 開くコマンド |
| --- | --- |
| Windows | `notepad "$HOME\.claude\CLAUDE.md"` |
| macOS | `open -e "$HOME/.claude/CLAUDE.md"` |
| Linux | `nano "$HOME/.claude/CLAUDE.md"` |

### 確認した範囲
- Windows: 手順2とプロジェクトのひな形のコピーのコマンドは、一時フォルダで試しました。実際の `~/.claude` では試していません。
- rules のリンク: Windows の Claude Code で、一時フォルダの `rules/nagarahaze/claude-rules`(ジャンクション)越しに、`paths` の無い決まりは開始時に、`paths` 付きの決まりは該当するファイルを読んだ後に読み込まれることを確かめました(API は手元の代役)。デスクトップアプリでは未確認です。
- **macOS と Linux は未確認です。**
- Windows で、GitHub からの clone ができることを確かめました。
- ZIP の入手、`@` の読み込み、`/memory`、確認の表示は、どの環境でも未確認です。

## 構成
区分は、標準(Claude の公式の仕様にある名前と場所)、慣例(Git などで広く使う名前)、独自(自分で決めた)です。空のフォルダは作りません。

### このリポジトリ
| 場所 | 区分 | 内容 |
| --- | --- | --- |
| `CLAUDE.md` | 標準 | このリポジトリで作業するときの決まり |
| `user/CLAUDE.md` | 独自 | すべての作業で守る決まり(20〜50行)。ファイル名は標準 |
| `rules/` | 独自 | `paths` 付きの決まり(あるときだけ作る)。`~/.claude/rules/nagarahaze/claude-rules` からリンクする |
| `assets/project/` | 独自 | 新しいプロジェクトへ写すひな形 |
| `assets/user/` | 独自 | `~/.claude/CLAUDE.md` へ写すひな形 |
| `assets/local/` | 独自 | `~/Documents/Claude/Local/` へ写すひな形 |
| `references/` | 独自 | 資料。`overview.png` は2つのリポジトリの全体図(アイコンの一部は [primer/octicons](https://github.com/primer/octicons)、MIT) |
| `README.md` | 慣例 | 説明 |
| `.gitignore` `.gitattributes` | 慣例 | Git の設定 |

このリポジトリの構成は、この表が正本です。

### プラグインの構成(作られうるフォルダとファイル)
プラグインを作るときに使う場所です。2026-12-27 に公式ドキュメント(<https://code.claude.com/docs/en/plugins/manifest-reference>)で確認した内容です。この表で判断し、リンクは表が古いと疑うときに人が確かめるためのものです。必要なものだけを作ります。

| 場所 | 区分 | 入れるもの |
| --- | --- | --- |
| `.claude-plugin/plugin.json` | 標準 | プラグインの情報。`.claude-plugin/` にはこれだけを置く |
| `skills/<name>/SKILL.md` | 標準 | スキル |
| `agents/` | 標準 | サブエージェント |
| `hooks/hooks.json` | 標準 | フック |
| `.mcp.json` | 標準 | MCP サーバー |
| `.lsp.json` | 標準 | 言語サーバー |
| `output-styles/` | 標準 | 出力スタイル |
| `workflows/` | 標準 | ワークフロー(`.js`) |
| `themes/` | 標準 | 配色テーマ |
| `monitors/monitors.json` | 標準 | モニター |
| `bin/` | 標準 | 有効な間、PATH に入る実行ファイル。claude.ai と Cowork はこのフォルダを持つプラグインを入れない |
| `evals/` | 標準 | 評価の問題 |
| `scripts/` | 慣例 | フックなどが呼ぶコード(Python) |
| `README.md` | 慣例 | 使い方と、前提となるソフト |

プラグイン直下の `CLAUDE.md` は読み込まれないので置きません。

スキル(`skills/<name>/`)の中:

| 場所 | 区分 | 入れるもの |
| --- | --- | --- |
| `SKILL.md` | 標準 | 必須。手順の本体 |
| `scripts/` | 標準 | 実行するコード(Python) |
| `references/` | 標準 | 必要なときに読む資料 |
| `assets/` | 標準 | 出力に使うひな形、画像、データ |
| `evals/evals.json` | 標準 | skill-creator で使う評価の問題 |

置き分け: Claude が読んで判断に使うものは `references/`、出力にそのまま使う・コピーするものは `assets/`。見本も同じ基準でどちらかに置く。

### プロジェクトの標準の構成
2026-12-27 に公式ドキュメント(<https://code.claude.com/docs/en/claude-directory>)で確認した内容です。この表で判断し、リンクは表が古いと疑うときに人が確かめるためのものです。

| 場所 | 区分 | 入れるもの |
| --- | --- | --- |
| `CLAUDE.md` | 標準 | 毎回読むこと |
| `.claude/CLAUDE.md` | 標準 | `CLAUDE.md` の別の置き場所(どちらか1つだけ作る) |
| `CLAUDE.local.md` | 標準 | 自分だけの指示(Git に入れない) |
| `AGENTS.md` | 標準 | `CLAUDE.md` がないときに読める指示 |
| `.mcp.json` | 標準 | 共有する MCP サーバー |
| `.worktreeinclude` | 標準 | 新しい worktree に写すファイルの指定 |
| `.claude/settings.json` | 標準 | 権限、hooks など |
| `.claude/settings.local.json` | 標準 | 自分だけの設定(Git に入れない) |
| `.claude/rules/` | 標準 | テーマ別の決まり(ここでは `paths` 付きだけを使う) |
| `.claude/skills/` | 標準 | スキル |
| `.claude/agents/` | 標準 | サブエージェント |
| `.claude/agent-memory/` | 標準 | サブエージェントの記憶 |
| `.claude/output-styles/` | 標準 | 出力スタイル |
| `.claude/workflows/` | 標準 | ワークフロー |
| `references/` | 独自 | 資料 |
| `assets/` | 独自 | ひな形と素材 |
| `scripts/` | 独自 | 実行するコード |

### ユーザー側(`~/.claude/`)の標準の構成
| 場所 | 区分 | 入れるもの |
| --- | --- | --- |
| `CLAUDE.md` | 標準 | すべてのプロジェクトで読む指示 |
| `settings.json` | 標準 | 自分の既定の設定 |
| `rules/` `skills/` `agents/` `output-styles/` `workflows/` | 標準 | すべてのプロジェクトで使う決まり、スキルなど(中身はプロジェクトの `.claude/` と同じ) |
| `agent-memory/` | 標準 | サブエージェントの記憶 |
| `projects/<project>/memory/` | 標準 | 自動メモリ(Claude が書く) |
| `keybindings.json` | 標準 | キー割り当て |
| `themes/` | 標準 | 配色 |
| `plugins/` | 標準 | 入れたプラグイン(Claude が管理する) |

このほかに、アプリが作るファイルがあります。`~/.claude.json`(`~/.claude/` の外)もアプリが管理します。

### 自分だけのフォルダ(`~/Documents/Claude/Local/`)
区分は独自です。セキュリティに関わる情報(ユーザーID、パスワード、サーバーの接続先など)で Git で管理できないものと、その PC だけの事情を置き、どのリポジトリにも入れません。それ以外の決まりは Git で管理するものに書きます。無い環境では「使い方」の手順で作ります。

| 場所 | 内容 | 読まれるとき |
| --- | --- | --- |
| `secrets.md` | ユーザーID、パスワード、接続先などの一覧 | 作業に必要なとき |
| `<分類>.md` | その分類の情報(PC だけの事情など) | 作業に必要なとき |

## 決め方
- 毎回読む決まりは `CLAUDE.md` に書きます。
- プラグインとスキルのスクリプトは Python にそろえる。標準ライブラリを基本にし、追加のライブラリが要る場合は前提ソフトに書く。
- 退避するときは `_retired/<YYYY-MM-DD>/` に移し(独自)、`CLAUDE.md` は名前の末尾に `.old` を付けます。

## アップロードの決まり
- トークン、パスワード、API キー、秘密鍵、`.env` は入れません。
- このリポジトリには、個人情報、端末固有のパスやユーザー名、セキュリティ上の問題になる情報、他人の著作物を入れません。
- ファイルの中身だけでなく、画像、ファイル名、commit の履歴と作者情報も確かめます。
- push の前に、対象ファイルと検査結果を確認します。

`config-keeper` プラグインが入っていれば、`manage-config` と `audit-config` で追加や点検ができます。
