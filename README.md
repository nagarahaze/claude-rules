# claude-rules

> 作者が自分用に作った決まりとひな形です。ほかの環境で期待どおりに動くことや、Claude の作業結果が改善することは保証しません。取り込む前に内容を確認してください。

すべてのプロジェクトで使う Claude Code の決まりと、新しいプロジェクトのひな形です。個人の情報は入れません。このリポジトリだけで使えます。

![全体図。claude-rules と claude-plugins の内容が、ローカルの Code、claude.ai のチャット、クラウドの Code へ届く経路。rules の分類は、ユーザー側へのリンクかプロジェクトへの写しで読まれる](references/overview.svg)

## 前提となるソフト
インストールは自分で行います。確認コマンドは PowerShell、zsh、bash で共通です。

| ソフト | 何に使うか | 区分 | 有無の確認 | 入手先 |
| --- | --- | --- | --- | --- |
| Git | clone と更新 | ZIP で入手する場合は不要 | `git --version` | https://git-scm.com/downloads |
| Claude Code | 決まりを読んで使う | 必須 | `claude --version`(デスクトップアプリだけの場合は、アプリが開けること) | https://code.claude.com/docs/en/setup |

`user/` と `assets/` を使うのに、ほかのソフトは要りません。Python を使う作業がある場合だけ Python(入手先 <https://www.python.org/downloads/>)が必要です。ないときの対処は `user/CLAUDE.md` の「Python」にあります。

## 使い方

`CLAUDE.md` の `@` の取り込みは、手元のファイルのパスを指定する仕組みです。このリポジトリは手元に置いて使います。環境ごとの標準シェル(Windows は PowerShell、macOS は zsh、Linux は bash)を使います。

1. このリポジトリを clone します(3つの環境で同じコマンドです)。clone 先のパスには空白を入れないでください。
   ```
   git clone https://github.com/nagarahaze/claude-rules "$HOME/Claude/Projects/claude-rules"
   ```
   Git を使わない場合は、GitHub のリポジトリのページで「Code」→「Download ZIP」を選び、展開したフォルダを `claude-rules` の名前で同じ場所に置きます。
2. 自分だけのフォルダ `~/Claude/Local/` と、ユーザー側の `~/.claude/CLAUDE.md` を用意します。下のコマンドは、無いフォルダとファイルをひな形(`assets/local/`、`assets/user/`)から作り、`~/.claude/CLAUDE.md` に `@` の行が無ければ足します。すでにある内容は残ります(UTF-8)。clone 先を変えた場合は、コマンドの `Claude/Projects/claude-rules` と、できたファイルの `@` の行を置き換えます(区切りは `/`)。

   **Windows(PowerShell)**
   ```powershell
   $repo = "$HOME\Claude\Projects\claude-rules"
   $local = "$HOME\Claude\Local"
   $file = "$HOME\.claude\CLAUDE.md"
   New-Item -ItemType Directory -Force $local, "$HOME\.claude" | Out-Null
   if (-not (Test-Path "$local\secrets.md")) { Copy-Item "$repo\assets\local\secrets.md" "$local\secrets.md" }
   if (-not (Test-Path $file)) { Copy-Item "$repo\assets\user\CLAUDE.md" $file }
   $line = '@~/Claude/Projects/claude-rules/user/CLAUDE.md'
   if (-not ((Get-Content $file -Encoding UTF8) -contains $line)) { [IO.File]::AppendAllText($file, "`n$line`n") }
   ```

   **macOS(zsh)、Linux(bash)**
   ```sh
   repo="$HOME/Claude/Projects/claude-rules"
   local_dir="$HOME/Claude/Local"
   file="$HOME/.claude/CLAUDE.md"
   mkdir -p "$local_dir" "$HOME/.claude"
   [ -e "$local_dir/secrets.md" ] || cp "$repo/assets/local/secrets.md" "$local_dir/secrets.md"
   [ -e "$file" ] || cp "$repo/assets/user/CLAUDE.md" "$file"
   line='@~/Claude/Projects/claude-rules/user/CLAUDE.md'
   tr -d '\r' < "$file" | grep -qxF "$line" || printf '\n%s\n' "$line" >> "$file"
   ```

   `Local` の `secrets.md` を開き、必要な項目を書きます。未記載は `(none)` のままにします。
3. Claude を開き直し、`/memory` を実行して、読み込まれる指示ファイルを確かめます。`/context` でも確認できます。`~/.claude/CLAUDE.md` の `@` の取り込みは、確認の表示なしで読まれます(デスクトップアプリの Cowork では確認が出ます)。

### claude.ai で使う
[`user/instructions.md`](user/instructions.md) の中身を、claude.ai の Settings にある個人向けの指示欄(「Instructions for Claude」。画面によっては「Instructions」)へ貼ります([公式](https://support.claude.com/en/articles/10185728-what-personal-preferences-can-i-set-in-claude))。このファイルを直したら貼り直します。手順や分野の知識のスキルは [claude-plugins](https://github.com/nagarahaze/claude-plugins) から追加します。

### 新しいプロジェクトで使う
プロジェクトのフォルダで実行します。`CLAUDE.md` がすでにある場合は、上書きしません。写したあと、中身を書き換えます。そのプロジェクトだけの決まりやスキルは、そのリポジトリの `.claude/` に置きます。

**Windows(PowerShell)**
```powershell
if (-not (Test-Path CLAUDE.md)) { Copy-Item "$HOME\Claude\Projects\claude-rules\assets\project\CLAUDE.md" CLAUDE.md }
```

**macOS(zsh)、Linux(bash)**
```sh
[ -e CLAUDE.md ] || cp "$HOME/Claude/Projects/claude-rules/assets/project/CLAUDE.md" CLAUDE.md
```

### 更新
clone した場合は、次のコマンドを実行します(3つの環境で同じです)。ZIP の場合は、入手し直してフォルダを置き換えます。次に Claude を開いたときから効きます。
```
git -C "$HOME/Claude/Projects/claude-rules" pull
```

### いつ読まれるか
| 時期 | 読まれるもの |
| --- | --- |
| セッションの開始時 | `~/.claude/CLAUDE.md` と `@` 先の `user/CLAUDE.md`、その `@` 先の `user/instructions.md`、プロジェクトの `CLAUDE.md` と `CLAUDE.local.md`、`paths` の無い rules |
| 対象のファイルを読み書きしたとき | `paths` 付きの rules |
| 作業で必要なとき | `~/Claude/Local/` の該当するファイル、スキル |
| 自動では読まれない | `README.md`、`references/`、ひな形(写した先が読まれる) |

クラウドのセッションには PC の `~/.claude` と `Local/` が持ち込まれません([公式](https://code.claude.com/docs/en/cloud-environments))。リポジトリの `CLAUDE.md` と `.claude/rules/` は読まれ、claude.ai で有効にしたスキルも読み込まれます。そこで要る共通の決まりは rules の分類をプロジェクトへ写し、そのプロジェクトで必ず守る決まりは、リポジトリの `CLAUDE.md` に書きます。

### rules を分類ごとに使う
テーマごとに分ける決まりは、このリポジトリの `rules/<分類>/` に置きます。分類は1つのフォルダで、使うかどうかをフォルダ単位で選びます。拡張子やフォルダを限る決まりには `paths` を付けます。`paths` の無い決まりは、置いた範囲のすべての作業で毎回読まれます。`paths` は作業フォルダからの相対なので、拡張子で限る場合は `**/*.py` のように書きます。`rules/` と分類のフォルダは、最初の決まりを作るときに作ります。

置き先は次の2つです。

| 置き先 | 効く範囲 | 置き方 | 更新 |
| --- | --- | --- | --- |
| `~/.claude/rules/nagarahaze/claude-rules/<分類>/` | 自分のすべてのプロジェクト(PC の Code) | 分類のフォルダへのリンク | `git pull` で反映 |
| `<プロジェクト>/.claude/rules/nagarahaze/claude-rules/<分類>/` | そのプロジェクト(クラウドの Code はこれを読む) | 分類のフォルダを写す | 写し直す |

ユーザー側にリンクした分類は、手元の PC で使うプロジェクトへは写しません(同じ決まりが二重に読まれます)。クラウドの Code で使う分類は、プロジェクトへ写します。claude.ai のチャットには rules は届きません。

プロジェクトへは、リンクでなく写して置きます。写したファイルは直接直さず、このリポジトリの側を直して写し直します。このリポジトリで削除したファイルは写し先に残るので、手で消します。

下のコマンドは、`分類の名前` を `rules/` のフォルダ名に置き換えて実行します。

#### 自分のすべてのプロジェクトで使う
**Windows(PowerShell)** ジャンクションを使います。
```powershell
$category = "分類の名前"
$source = "$HOME\Claude\Projects\claude-rules\rules\$category"
$base = "$HOME\.claude\rules\nagarahaze\claude-rules"
if (-not (Test-Path $source)) { Write-Host "分類がありません: $source" }
elseif (-not (Test-Path "$base\$category")) {
    New-Item -ItemType Directory -Force $base | Out-Null
    New-Item -ItemType Junction -Path "$base\$category" -Target $source | Out-Null
}
```

**macOS(zsh)、Linux(bash)**
```sh
category="分類の名前"
source_dir="$HOME/Claude/Projects/claude-rules/rules/$category"
base="$HOME/.claude/rules/nagarahaze/claude-rules"
if [ ! -d "$source_dir" ]; then echo "分類がありません: $source_dir"
elif [ ! -e "$base/$category" ]; then mkdir -p "$base" && ln -s "$source_dir" "$base/$category"
fi
```

使うのをやめるときは、リンクだけを消します。Windows は `(Get-Item "$HOME\.claude\rules\nagarahaze\claude-rules\分類の名前").Delete()`、macOS と Linux は `rm "$HOME/.claude/rules/nagarahaze/claude-rules/分類の名前"`(末尾に `/` を付けない)です。clone を移した場合は、リンクを外して作り直します。

#### プロジェクトで使う
プロジェクトのフォルダで実行します。写し直すときも同じコマンドです。ユーザー側に同じ分類がある場合は写しません。クラウドの Code で使う分類を写すときは、`$cloud`(`cloud`)を `1` にします。

**Windows(PowerShell)**
```powershell
$category = "分類の名前"
$cloud = 0
$source = "$HOME\Claude\Projects\claude-rules\rules\$category"
$dest = ".claude\rules\nagarahaze\claude-rules\$category"
if (-not (Test-Path $source)) { Write-Host "分類がありません: $source" }
elseif ($cloud -ne 1 -and (Test-Path "$HOME\.claude\rules\nagarahaze\claude-rules\$category")) { Write-Host "ユーザー側に適用済みなので写しません: $category" }
else {
    New-Item -ItemType Directory -Force $dest | Out-Null
    Copy-Item "$source\*" $dest -Recurse -Force
}
```

**macOS(zsh)、Linux(bash)**
```sh
category="分類の名前"
cloud=0
source_dir="$HOME/Claude/Projects/claude-rules/rules/$category"
dest=".claude/rules/nagarahaze/claude-rules/$category"
if [ ! -d "$source_dir" ]; then echo "分類がありません: $source_dir"
elif [ "$cloud" != 1 ] && [ -e "$HOME/.claude/rules/nagarahaze/claude-rules/$category" ]; then echo "ユーザー側に適用済みなので写しません: $category"
else mkdir -p "$dest" && cp -R "$source_dir/." "$dest/"
fi
```

使うのをやめるときは、`.claude/rules/nagarahaze/claude-rules/分類の名前` のフォルダを削除します。

置いたら Claude を開き直し、対象のファイルを読ませてから `/context` で決まりが読み込まれたかを確かめます。重複は `config-keeper` の `audit-config` で点検できます。

### 外し方
`~/.claude/CLAUDE.md` をエディタで開き、足した行を消して保存します。rules の分類を置いた場合は、「rules を分類ごとに使う」の手順で外します。claude.ai の指示欄に貼った文は、その欄で消します。写したプロジェクトの `CLAUDE.md` は残ります。

| 環境 | 開くコマンド |
| --- | --- |
| Windows | `notepad "$HOME\.claude\CLAUDE.md"` |
| macOS | `open -e "$HOME/.claude/CLAUDE.md"` |
| Linux | `nano "$HOME/.claude/CLAUDE.md"` |

### 確認した範囲
- Windows: 手順2とプロジェクトのひな形のコピーのコマンドは、一時フォルダで試しました。実際の `~/.claude` では試していません。
- `~/.claude/CLAUDE.md` → `user/CLAUDE.md` → `user/instructions.md` の `@` の取り込みは、Windows の Claude Code で読み込まれることを確かめました。
- rules の分類: Windows で、リンクと写しのコマンドを一時フォルダで試しました。Windows の Claude Code で、一時フォルダの `rules/nagarahaze/claude-rules`(ジャンクション)越しに、`paths` の無い決まりは開始時に、`paths` 付きの決まりは該当するファイルを読んだ後に読み込まれることを確かめました(API は手元の代役)。実際の `~/.claude`、デスクトップアプリ、クラウドは未確認です。
- **macOS と Linux は未確認です。**
- Windows で、GitHub からの clone ができることを確かめました。
- ZIP の入手、`/memory`、claude.ai への貼り付けは未確認です。

## 構成
区分は、標準(Claude の公式の仕様にある名前と場所)、慣例(Git などで広く使う名前)、独自(自分で決めた)です。空のフォルダは作りません。

### このリポジトリ
| 場所 | 区分 | 内容 |
| --- | --- | --- |
| `CLAUDE.md` | 標準 | このリポジトリで作業するときの決まり |
| `user/instructions.md` | 独自 | すべての作業で守る短い決まりの正本。claude.ai の指示欄にも貼る |
| `user/CLAUDE.md` | 独自 | `instructions.md` を取り込み、Claude Code だけに要る決まりを足す(200行未満。公式の目安)。ファイル名は標準 |
| `rules/` | 独自 | テーマ別の決まり(あるときだけ作る)。分類ごとのフォルダ(`rules/<分類>/`)に分ける。使う分類だけを `~/.claude/rules/` へリンクするか、プロジェクトの `.claude/rules/` へ写す |
| `assets/` | 独自 | ひな形を置くフォルダ |
| └ `project/` | 独自 | 新しいプロジェクトへ写すひな形 |
| └ `user/` | 独自 | `~/.claude/CLAUDE.md` へ写すひな形 |
| └ `local/` | 独自 | `~/Claude/Local/` へ写すひな形 |
| `references/` | 独自 | 資料。`overview.svg` は2つのリポジトリの全体図(アイコンの一部は [primer/octicons](https://github.com/primer/octicons)、MIT) |
| `README.md` | 慣例 | 説明 |
| `.gitignore` `.gitattributes` | 慣例 | Git の設定 |

このリポジトリの構成は、この表が正本です。

### プラグインの構成(作られうるフォルダとファイル)
プラグインを作るときに使う場所です。2026-12-27 に公式ドキュメント(<https://code.claude.com/docs/en/plugins/manifest-reference>)で確認した内容です。この表で判断し、リンクは表が古いと疑うときに人が確かめるためのものです。必要なものだけを作ります。

| 場所 | 区分 | 入れるもの |
| --- | --- | --- |
| `.claude-plugin/plugin.json` | 標準 | プラグインの情報。`.claude-plugin/` にはこれだけを置く |
| `skills/` | 標準 | スキルを置くフォルダ |
| └ `<name>/` | 標準 | 1つ分のフォルダ |
| 　└ `SKILL.md` | 標準 | スキル |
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
| `evals/` | 標準 | 評価の問題を置くフォルダ |
| └ `evals.json` | 標準 | skill-creator で使う評価の問題 |
| └ `files/` | 標準 | 評価で入力に使うファイル |

置き分け: Claude が読んで判断に使うものは `references/`、出力にそのまま使う・コピーするものは `assets/`。見本も同じ基準でどちらかに置く。

### プロジェクトの標準の構成
2026-12-27 に公式ドキュメント(<https://code.claude.com/docs/en/claude-directory>)で確認した内容です。この表で判断し、リンクは表が古いと疑うときに人が確かめるためのものです。

| 場所 | 区分 | 入れるもの |
| --- | --- | --- |
| `CLAUDE.md` | 標準 | 毎回読むこと |
| `CLAUDE.local.md` | 標準 | 自分だけの指示(Git に入れない) |
| `.mcp.json` | 標準 | チームで共有する MCP サーバー |
| `.worktreeinclude` | 標準 | 新しい worktree に写すファイルの指定 |
| `.claude/` | 標準 | Claude Code の設定などを置くフォルダ |
| └ `settings.json` | 標準 | 権限、hooks、環境変数、プラグインの有効化 |
| └ `settings.local.json` | 標準 | 自分だけの設定(Git に入れない) |
| └ `rules/` | 標準 | テーマ別の決まり |
| └ `skills/` | 標準 | スキル |
| └ `agents/` | 標準 | サブエージェント |
| └ `agent-memory/` | 標準 | サブエージェントの記憶 |
| └ `output-styles/` | 標準 | 出力スタイル |
| └ `workflows/` | 標準 | ワークフロー |
| `references/` | 独自 | 資料 |
| `assets/` | 独自 | ひな形と素材 |
| `scripts/` | 独自 | 実行するコード |

### ユーザー側(`~/.claude/`)の標準の構成
すべてのプロジェクトで使うスキル、サブエージェント、ワークフロー、出力スタイル、配色テーマはプラグインで管理し、ここには置きません。

| 場所 | 区分 | 入れるもの |
| --- | --- | --- |
| `CLAUDE.md` | 標準 | すべてのプロジェクトで読む指示 |
| `settings.json` | 標準 | 自分の既定の設定 |
| `rules/` | 標準 | すべてのプロジェクトで使う決まり |
| `agent-memory/` | 標準 | サブエージェントの記憶 |
| `projects/` | 標準 | プロジェクトごとの記録を置くフォルダ |
| └ `<project>/` | 標準 | 1つのプロジェクトの分 |
| 　└ `memory/` | 標準 | 自動メモリ(Claude が書く) |
| `keybindings.json` | 標準 | キー割り当て |
| `plugins/` | 標準 | 入れたプラグイン(Claude が管理する) |

このほかに、アプリが作るファイルがあります。`~/.claude.json`(`~/.claude/` の外)もアプリが管理します。

### 自分だけのフォルダ(`~/Claude/Local/`)
区分は独自です。セキュリティに関わる情報(ユーザーID、パスワード、サーバーの接続先など)で Git で管理できないものと、その PC だけの事情を置き、どのリポジトリにも入れません。それ以外の決まりは Git で管理するものに書きます。無い環境では「使い方」の手順で作ります。

| 場所 | 内容 | 読まれるとき |
| --- | --- | --- |
| `secrets.md` | ユーザーID、パスワード、接続先などの一覧 | 作業に必要なとき |
| `<分類>.md` | その分類の情報(PC だけの事情など) | 作業に必要なとき |

## 決め方
- 常に守る短い決まりは `user/instructions.md`、Claude Code だけの決まりは `user/CLAUDE.md`、テーマ別の決まりは `rules/<分類>/`、手順と分野の知識は claude-plugins のスキル、プロジェクト固有のものはそのリポジトリに書きます。
- 退避するときは `_retired/<YYYY-MM-DD>/` に移し(独自)、指示ファイル(`CLAUDE.md`、`SKILL.md`、rules など)は名前の末尾に `.old` を付けます。

## アップロードの決まり
- トークン、パスワード、API キー、秘密鍵、`.env` は入れません。
- 個人情報は入れません。どうしても要る場合は、必要かを検討し、本人に確認してから入れます。
- このリポジトリには、端末固有のパスやユーザー名、セキュリティ上の問題になる情報、他人の著作物を入れません。他人の著作物は、利用条件で認められているものに限り、条件を守って入れます。
- ファイルの中身だけでなく、画像、ファイル名、commit の履歴と作者情報も確かめます。
- push の前に、対象ファイルと検査結果を確認します。

`config-keeper` プラグインが入っていれば、`manage-config` と `audit-config` で追加や点検ができます。
