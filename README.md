# Rimlight

Claude Code / Codex の状態を、画面の縁の発光で知らせる macOS メニューバーアプリ。

- 黄 = 指示待ち / 赤 = エラー / 緑 = 完了。画面の上半分 = Codex、下半分 = CC
- 各ツールの hooks から `localhost:48620` を叩いて発光させる(外部送信なし)
- 完了イベントごとに一言サマリーを収集し、メニューバーから直近のアクティビティ履歴を閲覧できる

## Requirements

- macOS 14+
- Claude Code / Codex

## インストール

1. [Releases](https://github.com/matsumoto-akio/rimlight/releases/latest) から最新の DMG をダウンロード
2. マウントして `Rimlight.app` を `Applications` にドラッグ
3. 起動(Gatekeeperで公証済みアプリとして確認される)

## セットアップ(セルフセットアップ・プロンプト方式)

メニューバーの「セットアップ」サブメニューには4項目ある:
- 「Claude Code: セットアップをコピー」「Codex: セットアップをコピー」
- 「Claude Code: セットアップ解除をコピー」「Codex: セットアップ解除をコピー」

いずれも設定データそのものではなく「CC/Codex自身に貼る作業指示プロンプト」を
コピーする。使い方は「メニューでコピー→対象のAIにペースト→承認→完了」の1往復のみ。
手動で `~/.claude/settings.json` や `CLAUDE.md` を編集する必要はない。

セットアップ側のプロンプトは、対象のAI自身に次を行わせる:
- hooksの追記(`~/.claude/settings.json` / `~/.codex/config.toml`)。既にRimlightの
  hooksが入っている場合は何も変更せず、その旨だけ報告させる(冪等)
- 応答ルールの追記(`~/.claude/CLAUDE.md` / `AGENTS.md`)。同じ規則が既にあれば
  重複追記させない(冪等)
- 最後に `[rimlight] セットアップ完了` とだけ返答させる。この返答自体がStopフックを
  発火させ画面が緑に光るため、動作確認を兼ねる

セットアップ解除側のプロンプトは、対称の手順を逆方向に行わせる(詳細は後述)。

コピーされる文面は以下:

### Claude Code: セットアップをコピー

````text
Rimlightのセットアップをお願いします。以下の手順を順番に実行してください。

【手順1: hooksの追加(冪等)】
~/.claude/settings.json を読み込んでください。
中に "Application Support/Rimlight/hooks/" という文字列が既に含まれている
場合、Rimlightのhooksは既に設定済みです。ファイルは一切変更せず、その旨
だけ報告して手順2に進んでください。
含まれていない場合は、以下のJSONの "hooks" の中身を、既存の "hooks" キーが
あればマージする形で(既存のイベント・コマンドを消さずに追記する形で)、
無ければ新規のキーとして追加してください。マージ前に念のため
~/.claude/settings.json.bak にバックアップを取ってください(既に同名の
バックアップがあれば上書きせず日時サフィックスを付けてください)。
ここで参照している各スクリプト(off.sh / notification.sh / stop.sh /
touch.sh)はRimlight.appが起動のたびに自動配置するため、あなたが作成
する必要はありません。Rimlightが一度でも起動していれば既に存在します。

```json
{
  "hooks": {
    "Notification": [{ "hooks": [{ "type": "command",
      "command": "\"$HOME/Library/Application Support/Rimlight/hooks/notification.sh\"" }] }],
    "Stop": [{ "hooks": [{ "type": "command",
      "command": "\"$HOME/Library/Application Support/Rimlight/hooks/stop.sh\"" }] }],
    "UserPromptSubmit": [{ "hooks": [{ "type": "command",
      "command": "\"$HOME/Library/Application Support/Rimlight/hooks/off.sh\"" }] }],
    "PostToolUse": [{ "matcher": ".*", "hooks": [
      { "type": "command",
        "command": "\"$HOME/Library/Application Support/Rimlight/hooks/off.sh\"" },
      { "type": "command",
        "command": "\"$HOME/Library/Application Support/Rimlight/hooks/touch.sh\"" }
    ] }],
    "ElicitationResult": [{ "hooks": [{ "type": "command",
      "command": "\"$HOME/Library/Application Support/Rimlight/hooks/off.sh\"" }] }],
    "SessionEnd": [{ "hooks": [{ "type": "command",
      "command": "\"$HOME/Library/Application Support/Rimlight/hooks/off.sh\"" }] }]
  }
}
```

【手順2: 応答ルールの追加(冪等)】
まず ~/.claude/rimlight.md に、以下の内容をそのまま書き込んでください
(このファイルはRimlight専有のファイルです。既に存在していても内容を
最新に保つため、無条件に上書きしてください)。

## Rimlight向けの応答ルール
最終応答の末尾に、その回答で行った作業の一言サマリーを次の形式で1行含めること:
[rimlight] <30字以内の要約>
- 1行のみで書く(改行を含めない)
- 使ってよい記号は「・」のみ
- 引用符(" ' `)・バックスラッシュ(\)・絵文字は使わない

次に ~/.claude/CLAUDE.md を読み込んでください。
中に "@~/.claude/rimlight.md" という行が既に含まれている場合、何も追記
せずその旨だけ報告して手順3に進んでください。
含まれていない場合は、ファイルの末尾に次の1行だけを追記してください
(他の内容は一切変更しないでください):

@~/.claude/rimlight.md

【手順3: 完了報告】
上記1・2が両方終わったら(既に設定済みだった場合も含む)、それまでの説明文は
一切書かず、最後の返答本文を厳密に次の1行だけにしてください:

[rimlight] セットアップ完了

(この返答自体がRimlightのStopフックを発火させ、画面が緑色に光ります。光れば
hooksが正しく動作している確認になります)
````

### Codex: セットアップをコピー

````text
Rimlightのセットアップをお願いします。以下の手順を順番に実行してください。

【手順1: hooksの追加(冪等)】
~/.codex/config.toml を読み込んでください。
中に "127.0.0.1:48620" という文字列が既に含まれている場合、Rimlightのhooksは
既に設定済みです。ファイルは一切変更せず、その旨だけ報告して手順2に進んで
ください。
含まれていない場合は、以下の [[hooks...]] ブロックを、既存の [hooks] 設定が
あれば残したまま追記する形でマージしてください。マージ前に念のため
~/.codex/config.toml.bak にバックアップを取ってください(既に同名の
バックアップがあれば上書きせず日時サフィックスを付けてください)。

```toml
[[hooks.UserPromptSubmit]]

[[hooks.UserPromptSubmit.hooks]]
type = "command"
timeout = 5
command = 'input=$(cat); session_id=$(printf "%s" "$input" | sed -n "s/.*\"session_id\"[ ]*:[ ]*\"\([^\"]*\)\".*/\1/p"); curl -s --max-time 3 "http://127.0.0.1:48620/off?tool=codex&session=${session_id}" >/dev/null 2>&1; exit 0'

[[hooks.PermissionRequest]]

[[hooks.PermissionRequest.hooks]]
type = "command"
timeout = 5
command = 'input=$(cat); session_id=$(printf "%s" "$input" | sed -n "s/.*\"session_id\"[ ]*:[ ]*\"\([^\"]*\)\".*/\1/p"); project=$(printf "%s" "$input" | sed -n "s/.*\"cwd\"[ ]*:[ ]*\"\([^\"]*\)\".*/\1/p" | sed "s:.*/::" | tr -cd "A-Za-z0-9_.-"); curl -s --max-time 3 "http://127.0.0.1:48620/set?tool=codex&state=waiting&session=${session_id}&project=${project}" >/dev/null 2>&1; exit 0'

[[hooks.Stop]]

[[hooks.Stop.hooks]]
type = "command"
timeout = 5
command = 'input=$(cat); session_id=$(printf "%s" "$input" | sed -n "s/.*\"session_id\"[ ]*:[ ]*\"\([^\"]*\)\".*/\1/p"); project=$(printf "%s" "$input" | sed -n "s/.*\"cwd\"[ ]*:[ ]*\"\([^\"]*\)\".*/\1/p" | sed "s:.*/::" | tr -cd "A-Za-z0-9_.-"); activity=$(printf "%s" "$input" | sed -n "s/.*\"last_assistant_message\"[ ]*:[ ]*\".*\[rimlight\] \([^\"]*\).*/\1/p"); curl -s --max-time 3 -G --data-urlencode "activity=${activity}" "http://127.0.0.1:48620/set?tool=codex&state=done&session=${session_id}&project=${project}" >/dev/null 2>&1; exit 0'
```

【手順2: 応答ルールの追加(冪等)】
AGENTS.md を読み込んでください(無ければプロジェクトルート、あるいは
~/.codex/AGENTS.md に新規作成してください)。
中に見出し "## Rimlight向けの応答ルール" が既に含まれている場合、何も追記せず
その旨だけ報告して手順3に進んでください。
含まれていない場合は、ファイルの末尾に以下をそのまま追記してください。

## Rimlight向けの応答ルール
最終応答の末尾に、その回答で行った作業の一言サマリーを次の形式で1行含めること:
[rimlight] <30字以内の要約>
- 1行のみで書く(改行を含めない)
- 使ってよい記号は「・」のみ
- 引用符(" ' `)・バックスラッシュ(\)・絵文字は使わない

【手順3: 完了報告】
上記1・2が両方終わったら(既に設定済みだった場合も含む)、最後の返答本文の
最後の行を厳密に次の1行にしてください:

[rimlight] セットアップ完了

(hooksがtrust・有効化されていれば、この返答でRimlightのStopフックが発火し
画面が緑色に光ります)

---
(人間の方へ: 上記の設定が終わってもCodexはまだ発光しません。Codexのコマンド
欄で /hooks を開き、3つのフック(UserPromptSubmit / PermissionRequest /
Stop)をそれぞれtrustした上でスペースキーでONにし、Active: 3/3になることを
確認してください。設定ファイルの変更を確実に読み込ませるため、反映後は
新しい会話を開始してから /hooks を開くことを推奨します。それが終われば、
次にCodexへ何か依頼したときの完了時に画面が緑色に光ります)
````

### Claude Code: セットアップ解除をコピー

````text
Rimlightのセットアップ解除をお願いします。以下の手順を順番に実行してください。

【手順1: hooksの削除(冪等)】
~/.claude/settings.json を読み込んでください。
中に "Application Support/Rimlight/hooks/" という文字列が含まれていない
場合、Rimlightのhooksは既に解除済みです。ファイルは一切変更せず、その旨
だけ報告して手順2に進んでください。
含まれている場合は、"hooks" 内の各イベント(Notification / Stop /
UserPromptSubmit / PostToolUse / ElicitationResult / SessionEnd)を確認し、
"command" の値に "Application Support/Rimlight/hooks/" を含むエントリだけを
削除してください。同じイベント配列の中に他のツール由来のコマンドが同居
している場合は、そのコマンドは絶対に消さず残してください。削除の結果、
イベント内の "hooks" 配列やイベント自体が空になった場合は、その
イベントキーごと削除して構いません。削除前に念のため
~/.claude/settings.json.bak にバックアップを取ってください(既に同名の
バックアップがあれば上書きせず日時サフィックスを付けてください)。

【手順2: 応答ルールの削除(冪等)】
~/.claude/CLAUDE.md を読み込んでください。
中に "@~/.claude/rimlight.md" という行が含まれていない場合、何もせずその旨
だけ報告して手順3に進んでください。
含まれている場合は、その1行だけを削除してください(前後の他の内容は
一切変更しないでください)。
続けて ~/.claude/rimlight.md が存在すれば削除してください(存在しなければ
何もしなくて構いません)。

【手順3: 完了報告】
上記1・2が両方終わったら(既に解除済みだった場合も含む)、それまでの説明文は
一切書かず、最後の返答本文を厳密に次の1行だけにしてください:

Rimlightの設定を解除しました
````

### Codex: セットアップ解除をコピー

````text
Rimlightのセットアップ解除をお願いします。以下の手順を順番に実行してください。

【手順1: hooksの削除(冪等)】
~/.codex/config.toml を読み込んでください。
中に "# rimlight-begin" という文字列が含まれていない場合、Rimlightの
hooksは既に解除済みです。ファイルは一切変更せず、その旨だけ報告して
手順2に進んでください。
含まれている場合は、"# rimlight-begin" の行から "# rimlight-end" の行
まで(両端の行を含めて)まるごと削除してください。他の [hooks] 設定や
無関係な行は一切変更しないでください。削除前に念のため
~/.codex/config.toml.bak にバックアップを取ってください(既に同名の
バックアップがあれば上書きせず日時サフィックスを付けてください)。

【手順2: 応答ルールの削除(冪等)】
AGENTS.md を読み込んでください(見つからなければ何もせず手順3に進んで
ください)。
中に見出し "## Rimlight向けの応答ルール" が含まれていない場合、何もせず
その旨だけ報告して手順3に進んでください。
含まれている場合は、その見出しから始まるセクション全体(次の "## " 見出しの
直前まで、あるいはファイル末尾まで)を削除してください。それ以外の内容は
一切変更しないでください。

【手順3: 完了報告】
上記1・2が両方終わったら(既に解除済みだった場合も含む)、最後の返答本文の
最後の行を厳密に次の1行にしてください:

Rimlightの設定を解除しました

---
(人間の方へ: 上記の削除が終わったら、Codexのコマンド欄で /hooks を開き、
Rimlightのフックが一覧から消えていることを確認してください。設定ファイルの
変更を確実に読み込ませるため、新しい会話を開始してから確認することを
推奨します)
````

## アクティビティ履歴の保存先

`~/Library/Application Support/Rimlight/activity.jsonl` に1行1エントリで追記される
(上限1,000件、超過分は古い方から切り詰め)。メニューバーの「アクティビティ履歴」→
「ログファイルを開く」からも開ける。外部送信は一切行わない。

## Uninstall

Rimlightは「ユーザーファイル最小侵襲」方式を採用しており、CC/Codex
それぞれの設定ファイルに書き込む内容は最小限のマーカー付きブロックに留まる。
その除去はセルフセットアップ・プロンプトと対称の「セットアップ解除」プロンプト
(上記「セットアップ」節参照)に任せられる。

1. メニューバーの「セットアップ」→「Claude Code: セットアップ解除をコピー」
   /「Codex: セットアップ解除をコピー」を、対象のAIにそれぞれ貼って実行する。
   `~/.claude/settings.json` のhooksエントリ・`~/.claude/CLAUDE.md` の
   `@~/.claude/rimlight.md` 行・`~/.claude/rimlight.md`・`~/.codex/config.toml`
   の `# rimlight-begin`〜`# rimlight-end` ブロック・`AGENTS.md` のRimlight節が
   これで除去される。
2. 残るのはアプリ本体側の領分のみ。手動で以下を行う:
   - **アプリ本体**: `Rimlight.app` をゴミ箱へ入れる。「ログイン時に起動」を
     有効にしていた場合は、削除前にメニューバーの設定でオフにしておくこと
     (オフにせず削除すると、ログイン項目に無効なエントリが残る)。
   - **`~/Library/Application Support/Rimlight/`**: ディレクトリごと削除する
     (hooksスクリプト本体・アクティビティ履歴 `activity.jsonl` が含まれる)。

## License

配布条件は [LICENSE](LICENSE) を参照。本リポジトリはバイナリ配布のみを行い、
ソースコードは非公開です。
