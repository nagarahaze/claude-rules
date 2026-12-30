# claude-rules

> 作者が自分用に作った決まりとひな形です。ほかの環境で期待どおりに動くことや、Claude の作業結果が改善することは保証しません。取り込む前に内容を確認してください。

プロジェクトへ写して使う Claude Code の決まりと、新しいプロジェクトのひな形です。個人の情報は入れません。このリポジトリだけで使えます。

![全体図。claude-rules の決まりはプロジェクトへ写してローカルの Code が読み、push でクラウドの Code に届く。claude-plugins のプラグインは claude.ai に追加すると、チャットと Code に届く](references/overview.svg)

## 前提となるソフト
インストールは自分で行います。確認コマンドは PowerShell、zsh、bash で共通です。

| ソフト | 何に使うか | 区分 | 有無の確認 | 入手先 |
| --- | --- | --- | --- | --- |
| Git | clone と更新 | ZIP で入手する場合は不要 | `git --version` | https://git-scm.com/downloads |
| Claude Code | 決まりを読んで使う | 必須 | `claude --version`(デスクトップアプリだけの場合は、アプリが開けること) | https://code.claude.com/docs/en/setup |

`rules/` と `assets/` を使うのに、ほかのソフトは要りません。

## 使い方

このリポジトリを手元に置き、決まりとひな形をプロジェクトへ写して使います。環境ごとの標準シェル(Windows は PowerShell、macOS は zsh、Linux は bash)を使います。

1. このリポジトリを clone します(3つの環境で同じコマンドです)。clone 先を変えた場合は、下のコマンドの `Claude/Projects/claude-rules` を置き換えます。
   ```
   git clone https://github.com/nagarahaze/claude-rules "$HOME/Claude/Projects/claude-rules"
   ```
   Git を使わない場合は、GitHub のリポジトリのページで「Code」→「Download ZIP」を選び、展開したフォルダを `claude-rules` の名前で同じ場所に置きます。
2. プロジェクトのフォルダで、共通の決まりを写します(下の「決まりを写す」)。
3. 同じフォルダで、ひな形の `CLAUDE.md` を写します。すでにある場合は上書きしません。写したあと、そのプロジェクト固有の内容に書き換えます。

   **Windows(PowerShell)**
   ```powershell
   if (-not (Test-Path CLAUDE.md)) { Copy-Item "$HOME\Claude\Projects\claude-rules\assets\project\CLAUDE.md" CLAUDE.md }
   ```

   **macOS(zsh)、Linux(bash)**
   ```sh
   [ -e CLAUDE.md ] || cp "$HOME/Claude/Projects/claude-rules/assets/project/CLAUDE.md" CLAUDE.md
   ```
4. Claude を開き直し、`/memory` か `/context` で読み込まれた決まりを確かめます。
5. 写した決まりと `CLAUDE.md` を、そのプロジェクトのリポジトリに commit します。クラウドの Code はこれを読みます。

手順や分野の知識のスキルは [claude-plugins](https://github.com/nagarahaze/claude-plugins) から、ユーザー単位かプロジェクト単位で追加します。自分だけの情報(PC の事情など)は `CLAUDE.local.md` に書き、`.gitignore` に入れます。

### 決まりを写す
このリポジトリの `rules/` のフォルダを、プロジェクトの `.claude/rules/nagarahaze/claude-rules/` へフォルダごと写します。`common/` はすべてのプロジェクトへ写し、ほかの分類は使うプロジェクトだけへ写します。

下のコマンドは、プロジェクトのフォルダで実行します。分類を写すときは `common` を分類の名前に置き換えます。写し直すときも同じコマンドで、写し先のフォルダを入れ直します。写したファイルは直接編集せず、このリポジトリの側を直して写し直します。そのプロジェクトだけの決まりは `CLAUDE.md` か、`nagarahaze/` の外の `.claude/rules/` に書きます。

**Windows(PowerShell)**
```powershell
$category = "common"
$source = "$HOME\Claude\Projects\claude-rules\rules\$category"
$dest = ".claude\rules\nagarahaze\claude-rules\$category"
if (-not $category -or -not (Test-Path $source)) { Write-Host "分類がありません: $source" }
else {
    if (Test-Path $dest) { Remove-Item $dest -Recurse -Force }
    New-Item -ItemType Directory -Force (Split-Path $dest) | Out-Null
    Copy-Item $source $dest -Recurse
}
```

**macOS(zsh)、Linux(bash)**
```sh
category="common"
source_dir="$HOME/Claude/Projects/claude-rules/rules/$category"
dest=".claude/rules/nagarahaze/claude-rules/$category"
if [ -z "$category" ] || [ ! -d "$source_dir" ]; then echo "分類がありません: $source_dir"
else rm -rf "$dest" && mkdir -p "$(dirname "$dest")" && cp -R "$source_dir" "$dest"
fi
```

使うのをやめるときは、`.claude/rules/nagarahaze/claude-rules/` の分類のフォルダを削除します。

### 更新
clone した場合は、次のコマンドを実行し(3つの環境で同じです)、使うプロジェクトで決まりを写し直します。ZIP の場合は、入手し直してフォルダを置き換えてから写し直します。
```
git -C "$HOME/Claude/Projects/claude-rules" pull
```

### いつ読まれるか
| 時期 | 読まれるもの |
| --- | --- |
| セッションの開始時 | プロジェクトの `CLAUDE.md`、`CLAUDE.local.md`、`paths` の無い rules |
| 対象のファイルを読み書きしたとき | `paths` 付きの rules |
| 作業で必要なとき | スキル |
| 自動では読まれない | `README.md`、`references/`、このリポジトリの `rules/` とひな形(写した先が読まれる) |

クラウドのセッションには、リポジトリに commit した `CLAUDE.md` と `.claude/rules/` が届き、claude.ai で有効にしたスキルも読み込まれます。Git に入れていない `CLAUDE.local.md` は届きません([公式](https://code.claude.com/docs/en/cloud-environments))。claude.ai のチャットに届くのは、有効にしたプラグインとスキルです。

### 分類を作る
テーマごとに分ける決まりは、このリポジトリの `rules/<分類>/` に置きます。分類は1つのフォルダで、使うかどうかをフォルダ単位で選びます。拡張子やフォルダを限る決まりには `paths` を付けます。`paths` の無い決まりは、写したプロジェクトのすべての作業で毎回読まれます。`paths` は作業フォルダからの相対なので、拡張子で限る場合は `**/*.py` のように書きます。

### 確認した範囲
- Windows: 決まりとひな形を写すコマンドは、一時フォルダで試しました。写した `rules/nagarahaze/claude-rules/common/` が Windows の Claude Code で読み込まれることを確かめました。
- **macOS と Linux、クラウドのセッション、デスクトップアプリは未確認です。**
- Windows で、GitHub からの clone ができることを確かめました。
- ZIP の入手と `/memory` は未確認です。

## 構成
区分は、標準(Claude の公式の仕様にある名前と場所)、慣例(Git などで広く使う名前)、独自(自分で決めた)です。空のフォルダは作りません。

### このリポジトリ
| 場所 | 区分 | 内容 |
| --- | --- | --- |
| `CLAUDE.md` | 標準 | このリポジトリで作業するときの決まり |
| `rules/` | 独自 | プロジェクトの `.claude/rules/` へ写す決まり。分類ごとのフォルダに分ける |
| └ `common/` | 独自 | すべてのプロジェクトへ写す決まり |
| └ `<分類>/` | 独自 | 使うプロジェクトだけへ写す決まり(あるときだけ作る) |
| `assets/` | 独自 | ひな形を置くフォルダ |
| └ `project/` | 独自 | 新しいプロジェクトへ写すひな形 |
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
すべてのプロジェクトで使うスキル、サブエージェント、ワークフロー、出力スタイル、配色テーマはプラグインで管理し、ここには置きません。`CLAUDE.md` と `rules/` も置きません。

| 場所 | 区分 | 入れるもの |
| --- | --- | --- |
| `settings.json` | 標準 | 自分の既定の設定 |
| `agent-memory/` | 標準 | サブエージェントの記憶 |
| `projects/` | 標準 | プロジェクトごとの記録を置くフォルダ |
| └ `<project>/` | 標準 | 1つのプロジェクトの分 |
| 　└ `memory/` | 標準 | 自動メモリ(Claude が書く) |
| `keybindings.json` | 標準 | キー割り当て |
| `plugins/` | 標準 | 入れたプラグイン(Claude が管理する) |

このほかに、アプリが作るファイルがあります。`~/.claude.json`(`~/.claude/` の外)もアプリが管理します。

## 決め方
- どのプロジェクトでも守る決まりは `rules/common/`、テーマ別の決まりは `rules/<分類>/`、手順と分野の知識は claude-plugins のスキル、プロジェクト固有のものはそのリポジトリ、自分だけの情報はそのプロジェクトの `CLAUDE.local.md` に書きます。
- 退避するときは `_retired/<YYYY-MM-DD>/` に移し(独自)、指示ファイル(`CLAUDE.md`、`SKILL.md`、rules など)は名前の末尾に `.old` を付けます。

## アップロードの決まり
- トークン、パスワード、API キー、秘密鍵、`.env` は入れません。
- 個人情報は入れません。どうしても要る場合は、必要かを検討し、本人に確認してから入れます。
- このリポジトリには、端末固有のパスやユーザー名、セキュリティ上の問題になる情報、他人の著作物を入れません。他人の著作物は、利用条件で認められているものに限り、条件を守って入れます。
- ファイルの中身だけでなく、画像、ファイル名、commit の履歴と作者情報も確かめます。
- push の前に、対象ファイルと検査結果を確認します。

`config-keeper` プラグインが入っていれば、`manage-config` と `audit-config` で追加や点検ができます。
