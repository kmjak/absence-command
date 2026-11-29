公欠申請を半自動で行うSkillです。以下の手順に従って処理を進めてください。

## 前提: Google Chrome と Claude in Chrome が必要

申請の送信（Step 6）は **Google Chrome を Claude in Chrome 拡張機能で操作して**行います。
拡張機能が Chrome に入っていて Claude Code とつながっていないと申請できません
（Arc など Chrome 以外のブラウザでは拡張機能を入れても接続できません）。

通常の申請（Step 1 以降）を始める前に、Step 6-1 の 1.（`tabs_context_mcp` での接続確認）を先に行い、
つながらない場合はその時点で案内して終了してください。日付や理由を聞いてから送信できないと分かるのを避けるためです。
`setup` サブコマンドの場合はこの確認は不要です。

---

## Step 0: サブコマンドの振り分け

`$ARGUMENTS` の先頭がサブコマンド名の場合は、対応する手順ファイルを読み込んでそちらに処理を委ねてください。
サブコマンド名を除いた残りの引数（`--check` や日付など）は、そのまま委譲先の `$ARGUMENTS` として扱います。
委譲先の処理が終わったらこのコマンドは終了し、Step 1 以降には進まないでください。

| 先頭の引数 | 委譲先 | 内容 |
|-----------|--------|------|
| `setup` | `.claude/commands/absence-setup.md` | 初期セットアップ |

```
/absence setup           # セットアップを対話で実行
/absence setup --check   # 現状の診断だけ（設定は変更しない）
```

どのサブコマンドにも当てはまらない場合（引数なし、または日付が渡された場合）は、
そのまま Step 1 へ進んで通常の手動申請を行ってください。

---

## Step 1: 日付入力

`$ARGUMENTS` に日付（`YYYY-MM-DD` または `YYYYMMDD`）が渡されている場合は、
**それを申請日として扱い、この Step での質問はスキップ**してください
（`/absence-list` から日付を選んで呼ばれた場合がこれに当たります）。

**この手順（Step 1〜Step 7）が扱う日付は常に1日だけです。**
複数の日付が渡された場合は、**1日目について Step 7 まで完了させてから**、
2日目を新しい申請として Step 1 からやり直してください。
複数の日付を1回の申請にまとめてはいけません（詳細は Step 6 を参照）。

渡されていない場合のみ、以下を聞いてください:

```
公欠を申請する日付を入力してください（例: 2026-07-03）:
```

入力された日付の曜日を算出し、`data/weekdays.md` に記載されている曜日に含まれるか確認してください。

**含まれない場合**は「その日は授業がないため申請できません」と伝えて処理を終了してください。

**含まれる場合**は `YYYY-MM-DD (曜日)` の形式で確認を表示してから次のステップへ。

例: `2026-07-04 (土曜日)`

---

## Step 2: 授業選択

`data/timetable.md` を読み込み、入力された日付の曜日に対応する授業を全て取得してください。

**授業が存在しない曜日の場合**は「その曜日には授業がありません」と伝えて処理を終了してください。

授業が存在する場合は番号選択形式で提示し、公欠を申請する授業を複数選択させてください。

その際、**実際にどのコマが欠席になっているか**と**そのコマが申請済みかどうか**を以下で取得し、
欠席のコマに `←欠席`、既に申請済みのコマに `←申請済み` を付けて提示してください
（ポータル側のデータなので、出席済みのコマを誤って申請したり、同じコマを二重申請するのを防げます）。

```bash
./scripts/absence_list.sh --detail <YYYY-MM-DD>
```

出力例（コマ単位のステータス付き）:

```
2026-09-18 (金) の欠席コマ（4コマ）
この日のステータス: 🔸 一部申請（うち2コマ申請済み）

  1限 … ビジネストレーニング  🕒 申請中（申請番号 333613）
  2限 … ビジネストレーニング  🕒 申請中（申請番号 333613）
  3限 … システム開発Ⅱ         ⬜ 未申請
  4限 … システム開発Ⅱ         ⬜ 未申請
```

取得に失敗した場合（セッション切れ等）は印を付けずにそのまま提示して構いません。

```
公欠を申請する授業を選んでください（複数選択可）:

  1) 1限/ネットワーク演習Ⅱ/山本先生  ←欠席・申請済み（🕒 申請中 / 申請番号 333613）
  2) 2限/ネットワーク演習Ⅱ/山本先生  ←欠席

番号をカンマ区切りで入力してください（Enterで「←欠席」かつ未申請のコマを選択）:
```

ユーザーが入力したら次のステップへ。Enter のみの場合は、`←欠席` が付いていて**まだ申請していない**
コマを全て選択したものとして扱ってください（申請済みのコマは既定では選ばない）。

既に申請済み（🕒 申請中 / ✅ 承認済）のコマをユーザーが明示的に選んだ場合は、
「そのコマは申請番号 XXXX で申請済みですが、もう一度申請しますか？(y/N)」と確認を取り、
`y` 以外なら選択から外してください。

その日の欠席コマがすべて申請済みだった場合は、その旨を伝えて
「それでも申請しますか？(y/N)」と確認し、`y` でなければ処理を終了してください。

---

## Step 3: 公欠日付の特定

Step 1 で入力された日付をYYYYMMDD形式に変換して使用してください。

---

## Step 4: 写真の確認

以下を聞いてください:

```
公欠理由の証明写真はありますか？
写真がある場合はファイルパスを入力してください（なければEnterを押してください）:
```

---

## Step 5-A: 写真がない場合

公欠の理由をテキストで入力させてください:

```
公欠の理由を入力してください:
```

入力されたら **Step 6** へ進んでください（写真は添付せずに送信します）。

---

## Step 5-B: 写真がある場合

以下を聞いてください:

```
公欠理由を…
  (1) 自分で入力する
  (2) Claudeに写真をもとに考えてもらう
```

### (1) 自分で入力する場合

公欠の理由をテキストで入力させてください。その後 **Step 6** へ。

### (2) Claudeに考えさせる場合

写真を読み込み、イベント・行事の内容を把握したうえで、以下のフォーマットで簡潔な公欠理由を生成してください:

```
「イベント名」に参加するためです。
（参加理由を1〜2文で。自分が何を知りたかった・解決したかった・学びたかったかを学生らしい口調で）
```

例:
```
「DBデザイン勉強会」に参加するためです。
DBのid管理方法をUUIDにするかintのauto incrementを使うかで悩んでいたので参加します。
```

生成した理由をユーザーに提示し、確認を取ってから **Step 6** へ。

---

## Step 6: Chrome で申請フォームを送信

申請は **Google Chrome を Claude in Chrome（`mcp__claude-in-chrome__*`）で操作して**、
ポータルの「各種申請」画面から送信します。

> 以前は `scripts/run.sh`（curl で申請APIへ multipart POST）で送っていましたが、
> 2026-10-31 以降ポータル側がこの POST を 403 Forbidden で拒否するようになったため、ブラウザ操作に切り替えました。
> ログイン・出欠取得・申請一覧の API（`attendance.sh` / `applications.sh` / `absence_list.sh`）は引き続き curl で動きます。

**1回の送信＝1日分の申請です。** フォームの欠席日①〜⑤には必ず「同じ1つの日付」だけを入れてください。
①〜⑤の枠は**その日の中で選択された複数のコマ**を並べるためのものであり、別々の日をまとめる枠ではありません。
申請したい日が複数ある場合は、**日付ごとにフォームを開き直して別々に送信**し、
Step 7 のログ保存まで終えてから次の日付に進んでください。

### 6-1. Chrome の接続とログインを確認する

1. `mcp__claude-in-chrome__tabs_context_mcp`（`createIfEmpty: true`）を呼んで接続を確認する。
   **「Browser extension is not connected」などで失敗した場合はここで止め**、以下を案内して終了してください
   （申請内容はユーザーの再開を待つ。curl での送信にフォールバックしないこと）:
   - **Google Chrome** に Claude 拡張機能（https://claude.ai/chrome）を入れ、Claude Code と同じアカウントで claude.ai にログインする
   - 拡張機能を入れた直後は Chrome の再起動が必要なことがある
   - **Arc など Chrome 以外の Chromium 系ブラウザでは接続できない**（拡張機能は入っても Claude Code から操作できない）
2. 接続できたら新しいタブで以下を開く（`<URL>` は `.env` の `STUDENT_PORTAL_URL`）:
   `<URL>/PortalManagementWeb/html/student_application_detail.html?lsc=OCA&mode=0`
3. ログイン画面（`/PortalManagementWeb/html/login.html?lsc=OCA`）に飛ばされた場合や「申請名」の選択欄が出ない場合は、
   **ユーザーにそのタブでログインしてもらってください**。
   **ID・パスワードを Claude が入力してはいけません**（`.env` に値があっても使わない）。
   「ログインしたら『続けて』と送ってください」と伝えて待ち、再開後に 2. の URL を開き直します。

### 6-2. フォームに入力する

`mcp__claude-in-chrome__javascript_tool` で以下を実行し、申請名に「公欠届」（value=`8`）を選んで各欄を埋めます。
`REASON` / `DATE`（Step 3 の YYYYMMDD）/ `PERIODS`（Step 2 で選んだコマ、最大5件）を差し替えてください。

```javascript
const w = ms => new Promise(r => setTimeout(r, ms));
for (let i = 0; i < 20 && !document.querySelector('#select_application option[value="8"]'); i++) await w(500);
const sel = document.getElementById('select_application');
sel.value = '8'; jQuery(sel).trigger('change');           // 公欠届の入力欄を出す
for (let i = 0; i < 20 && !document.getElementById('flex_free_item1')?.offsetParent; i++) await w(500);

const REASON  = "<理由（改行は \n）>";
const DATE    = "<YYYYMMDD>";                              // 全コマ同じ日付
const PERIODS = ["1限目/授業名/講師名先生", "2限目/授業名/講師名先生"];

const set = (n, v) => { const e = document.querySelector(`[name=${n}]`); e.value = v;
  e.dispatchEvent(new Event('input', {bubbles: true})); e.dispatchEvent(new Event('change', {bubbles: true})); };
set('text_application_remarks', REASON);
PERIODS.forEach((p, i) => { set('flex_free_item' + (i*2+1), DATE); set('flex_free_item' + (i*2+2), p); });
window.confirm = () => true; window.alert = () => {};     // ブラウザのダイアログで操作が止まらないようにする
[...Array(10)].map((_, i) => document.querySelector(`[name=flex_free_item${i+1}]`).value).join(' | ');
```

| 欄 | name | 入れる値 |
|----|------|----------|
| 備考（理由） | `text_application_remarks` | Step 5 の理由 |
| 欠席日①〜⑤ | `flex_free_item1,3,5,7,9` | `YYYYMMDD`（8桁・全て同じ日） |
| 時間/科目名/講師名①〜⑤ | `flex_free_item2,4,6,8,10` | `x限目/授業名/講師名先生`（`data/timetable.md` から生成。講師名には必ず「先生」） |

返り値で日付とコマが正しく入ったことを確認してください。使わない枠は空のままにします。

### 6-3. 写真を添付する（写真がある場合のみ）

1. `mcp__claude-in-chrome__find` で「添付画像の file input」と「申請ボタン」の ref を取得する。
2. `mcp__claude-in-chrome__file_upload` でその file input に写真の**絶対パス**を渡す
   （file input や「選択」ボタンはクリックしない。OSのファイル選択ダイアログが開いて操作できなくなる）。
   対応形式は `.png / .jpg / .jpeg / .gif`。
3. `document.querySelector('[name=text_attached_image_file_name]').value` にファイル名が入ったことを確認する。

写真がない場合はこの手順を飛ばします。

### 6-4. 送信して結果を確認する

1. 6-3 で取得した「申 請」ボタンを `mcp__claude-in-chrome__computer` の `left_click`（`ref` 指定）で押す。
2. 以下を `javascript_tool` で実行し、表示されたメッセージを取得する:

   ```javascript
   const w = ms => new Promise(r => setTimeout(r, ms)); let t = '';
   for (let i = 0; i < 30; i++) {
     t = [...document.querySelectorAll('.modal-body,.bootbox-body')].filter(e => e.offsetParent)
           .map(e => e.innerText.trim()).filter(Boolean).join(' / ');
     if (t) break; await w(500);
   }
   t
   ```

3. `登録完了しました。` なら成功。それ以外のメッセージや何も出ない場合はスクリーンショットを撮って状況を確認し、
   **同じ日付を再送する前に** `./scripts/applications.sh` でその日の申請が既に登録されていないか確かめてください（二重申請の防止）。
4. 成功したら `./scripts/applications.sh` で登録内容を確認し、申請番号（`ad_sid`）と承認状態を Step 7 のログに残します。
5. 全日付の申請が終わったら、作業に使ったタブを `mcp__claude-in-chrome__tabs_close_mcp` で閉じてください。

---

## Step 7: ログの保存

ログも**申請1件（＝1日）につき1ファイル**を作成してください。
複数日をまとめて1ファイルにしないこと。

`logs/log/` ディレクトリに以下の形式でログファイルを保存してください。

ファイル名: `YYYY-MM-DD-<title>.md`
- `YYYY-MM-DD` は公欠で休む日付
- `<title>` は公欠内容から適切に考えてください（例: `network-exercise`, `business-training`）

内容:

```markdown
# 公欠申請ログ

## 申請日時
<送信した日時>（Google Chrome から送信）

## 公欠日
<YYYY-MM-DD>

## 対象授業
<選択した授業一覧>

## 公欠理由
<使用した理由>

## 証明写真
<写真ファイル名 or なし>

## 申請結果
<画面に表示されたメッセージ（例: 登録完了しました。）と、applications.sh で確認した申請番号・承認状態>
```

`logs/log/` ディレクトリが存在しない場合は作成してください。
