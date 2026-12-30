このリポジトリは、プロジェクト共通の決まり(`user/`)とひな形(`assets/`)を管理する。

常に守る短い決まりは `user/instructions.md` に書き、Claude Code だけの決まりは `user/CLAUDE.md` に書く。`instructions.md` を直したら、claude.ai の指示欄へ貼り直すよう伝える。

追加・変更・削除の前に `README.md` の構成と決まりを読んで従う。`manage-config` スキルがあれば使う。

`references/overview.svg` の決まり:
- 凡例、タグ、項目の説明文を置かず、図の中の文字は英語にする。
- フォルダは枠で囲んで中身を入れ子で表す。線は、関係を示す矢印だけに使う。
- 横長にする。
- 線の太さは枠と矢印のそれぞれで1種類にする。破線の刻みは1種類にする。
- 差し替えるときは、`claude-plugins` の同じ画像も同じファイルにする。
