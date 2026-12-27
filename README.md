# claude-rules

> 作者が自分用に作った決まりとひな形です。ほかの環境で期待どおりに動くことや、Claude の作業結果が改善することは保証しません。取り込む前に内容を確認してください。

すべてのプロジェクトで使う Claude Code の決まりと、新しいプロジェクトのひな形です。公開するリポジトリのため、個人の情報は入れません。このリポジトリだけで使えます。

## 前提となるソフト
インストールは自分で行います。確認コマンドは PowerShell、zsh、bash で共通です。

| ソフト | 何に使うか | 区分 | 有無の確認 | 入手先 |
| --- | --- | --- | --- | --- |
| Git | clone と更新 | ZIP で入手する場合は不要 | `git --version` | https://git-scm.com/downloads |
| Claude Code | 決まりを読んで使う | 必須 | `claude --version`(デスクトップアプリだけの場合は、アプリが開けること) | https://code.claude.com/docs/en/setup |

`user/CLAUDE.md` と `assets/` を使うのに、ほかのソフトは要りません。Python を使う作業がある場合だけ Python(入手先 <https://www.python.org/downloads/>)が必要です。ないときの対処は `user/CLAUDE.md` の「Python」にあります。

## 使い方

`CLAUDE.md` の `@` の取り込みは、手元のファイルのパスを指定する仕組みです。そのため、このリポジトリを手元に置いて使います。環境ごとの標準シェル(Windows は PowerShell、macOS は zsh、Linux は bash)を使います。

1. このリポジトリを clone します(3つの環境で同じコマンドです)。clone 先のパスには空白を入れないでください。
   ```
   git clone https://github.com/nagarahaze/claude-rules "$HOME/Documents/Claude/Projects/claude-rules"
   ```
   Git を使わない場合は、GitHub のリポジトリのページで「Code」→「Download ZIP」を選び、展開したフォルダを `claude-rules` の名前で同じ場所に置きます。
2. 自分だけの決まりのフォルダと、ユーザー側の `~/.claude/CLAUDE.md` を用意します。自分だけの情報や決まりは `~/Documents/Claude/Local/` に置き、リポジトリやプロジェクトと分けます。下のコマンドは、無いフォルダとファイルをひな形(`assets/local/`、`assets/user/`)から作り、`~/.claude/CLAUDE.md` に無い `@` の行だけを足します。すでにある内容は残ります(UTF-8)。clone 先を変えた場合は、コマンドの `Documents/Claude/Projects/claude-rules` と、できたファイルの `@` の行を置き換えます(区切りは `/`)。`個人の決まり.md` の名前は例です。変える場合は、コマンドと `@` の行を合わせます。

   **Windows(PowerShell)**
   ```powershell
   $repo = "$HOME\Documents\Claude\Projects\claude-rules"
   $mine = "$HOME\Documents\Claude\Local\個人の決まり.md"
   $file = "$HOME\.claude\CLAUDE.md"
   New-Item -ItemType Directory -Force "$HOME\Documents\Claude\Local", "$HOME\.claude" | Out-Null
   if (-not (Test-Path $mine)) { Copy-Item "$repo\assets\local\個人の決まり.md" $mine }
   if (-not (Test-Path $file)) { Copy-Item "$repo\assets\user\CLAUDE.md" $file }
   foreach ($line in '@~/Documents/Claude/Projects/claude-rules/user/CLAUDE.md', '@~/Documents/Claude/Local/個人の決まり.md') {
     if (-not ((Get-Content $file -Encoding UTF8) -contains $line)) { [IO.File]::AppendAllText($file, "`n$line`n") }
   }
   ```

   **macOS(zsh)、Linux(bash)**
   ```sh
   repo="$HOME/Documents/Claude/Projects/claude-rules"
   mine="$HOME/Documents/Claude/Local/個人の決まり.md"
   file="$HOME/.claude/CLAUDE.md"
   mkdir -p "$HOME/Documents/Claude/Local" "$HOME/.claude"
   [ -e "$mine" ] || cp "$repo/assets/local/個人の決まり.md" "$mine"
   [ -e "$file" ] || cp "$repo/assets/user/CLAUDE.md" "$file"
   for line in '@~/Documents/Claude/Projects/claude-rules/user/CLAUDE.md' '@~/Documents/Claude/Local/個人の決まり.md'; do
     tr -d '\r' < "$file" | grep -qxF "$line" || printf '\n%s\n' "$line" >> "$file"
   done
   ```

   `Local` の `個人の決まり.md` を開き、必要な所を書いて、使わない行を消します。
3. Claude を開き直し、`/memory` を実行して、読み込まれる指示ファイルを確かめます。`/context` でも確認できます。外のファイルの読み込みについて確認が表示されたら、内容を確かめて許可します。

### 新しいプロジェクトで使う
プロジェクトのフォルダで実行します。`CLAUDE.md` がすでにある場合は、上書きしません。写したあと、中身を書き換えます。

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

### 外し方
`~/.claude/CLAUDE.md` をエディタで開き、足した行を消して保存します。写したプロジェクトの `CLAUDE.md` は残ります。

| 環境 | 開くコマンド |
| --- | --- |
| Windows | `notepad "$HOME\.claude\CLAUDE.md"` |
| macOS | `open -e "$HOME/.claude/CLAUDE.md"` |
| Linux | `nano "$HOME/.claude/CLAUDE.md"` |

### 確認した範囲
- Windows: 手順2とプロジェクトのひな形のコピーのコマンドは、一時フォルダで試しました。実際の `~/.claude` では試していません。
- **macOS と Linux は未確認です。**
- Windows で、GitHub からの clone ができることを確かめました。
- ZIP の入手、`@` の読み込み、`/memory`、確認の表示は、どの環境でも未確認です。

クラウドのセッションには PC の `~/.claude` が持ち込まれないため、そこで必要な決まりは各プロジェクトの `CLAUDE.md` に書きます。

## 構成
区分は、標準(Claude の公式の仕様にある名前と場所)、慣例(Git などで広く使う名前)、独自(自分で決めた)です。空のフォルダは作りません。

### このリポジトリ
| 場所 | 区分 | 内容 |
| --- | --- | --- |
| `CLAUDE.md` | 標準 | このリポジトリで作業するときの決まり |
| `user/CLAUDE.md` | 独自 | すべての作業で守る決まり(20〜50行)。ファイル名は標準 |
| `assets/project/` | 独自 | 新しいプロジェクトへ写すひな形 |
| `assets/user/` | 独自 | `~/.claude/CLAUDE.md` へ写すひな形 |
| `assets/local/` | 独自 | `~/Documents/Claude/Local/` へ写すひな形 |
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
区分は独自です。自分だけの情報や決まりを置き、リポジトリやプロジェクトと分けます。`~/.claude/CLAUDE.md` から `@` で読み込みます。無い環境では「使い方」の手順で作ります。

## 決め方
- 毎回読む決まりは `CLAUDE.md` に書きます。
- プラグインとスキルのスクリプトは Python にそろえる。標準ライブラリを基本にし、追加のライブラリが要る場合は前提ソフトに書く。
- 退避するときは `_retired/<YYYY-MM-DD>/` に移し(独自)、`CLAUDE.md` は名前の末尾に `.old` を付けます。

## アップロードの決まり
- トークン、パスワード、API キー、秘密鍵、`.env` は入れません。
- このリポジトリは公開するため、個人情報、端末固有のパスやユーザー名、セキュリティ上の問題になる情報、他人の著作物を入れません。
- ファイルの中身だけでなく、画像、ファイル名、commit の履歴と作者情報も確かめます。
- push の前に、対象ファイルと検査結果を確認します。

`config-keeper` プラグインが入っていれば、`manage-config` と `audit-config` で追加や点検ができます。
