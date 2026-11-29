# 公欠申請 Claude Code Skill

学生ポータルへの公欠申請を Claude Code の `/absence` コマンドで半自動化するSkillです。

## 必要なもの

- [Claude Code](https://claude.ai/code)
- `curl` / `jq` / `python3`
- **Google Chrome と [Claude in Chrome](https://claude.ai/chrome) 拡張機能**（`/absence` での申請に必須）

> **申請は Chrome 経由でしか送れません。**
> 申請フォームの送信は、Claude Code が Google Chrome を Claude in Chrome 拡張機能で操作して行います。
> 拡張機能を Chrome に入れ、Claude Code と同じアカウントで claude.ai にログインしておいてください。
> Arc など Chrome 以外のブラウザでは、拡張機能を入れても Claude Code から接続できません。
>
> ポータルへのログインは Chrome 上でご自身で行います（Claude はパスワードを入力しません）。
> ログイン画面: `<STUDENT_PORTAL_URL>/PortalManagementWeb/html/login.html?lsc=OCA`
>
> 以前は curl で申請APIに直接 POST していましたが、2026-10-31 以降ポータルがこれを 403 で拒否するため、
> ブラウザ操作に切り替えました。欠席一覧・申請状況の取得（`/absence-list`）は今も API 経由で、Chrome なしで動きます。

---

## セットアップ

### かんたんな方法: `/absence setup`

リポジトリをクローンして Claude Code を起動し、以下を実行してください。
環境チェックから `.env`・時間割の作成、ポータルへの疎通確認までを対話で進めます。

```bash
git clone <repository-url>
cd <repository-name>
claude
```

```
/absence setup
```

現状の確認だけしたい場合は `/absence setup --check`（設定は変更されません）。

診断だけをシェルから直接実行することもできます:

```bash
./scripts/absence_setup.sh           # チェックのみ
./scripts/absence_setup.sh --fix     # 雛形コピー・chmod・ディレクトリ作成・PHPSESSID取得まで自動実行
./scripts/absence_setup.sh --probe   # ポータルへの疎通確認まで実行
./scripts/absence_setup.sh --session # PHPSESSID を取り直して .env に設定
```

---

### 手動でセットアップする場合

#### 1. リポジトリをクローン

```bash
git clone <repository-url>
cd <repository-name>
```

#### 2. 環境変数を設定

```bash
cp .env.example .env
```

`.env` を編集して以下を設定してください:

```env
STUDENT_PORTAL_URL=https://your-school-portal.example.com
STUDENT_PORTAL_USER_ID=your_student_id
STUDENT_PORTAL_PASSWORD=your_password
```

`STUDENT_PORTAL_PHPSESSID` は手で設定する必要はありません。以下を実行すると、
ポータルにログインして発行されたセッションIDを自動で `.env` に書き込みます:

```bash
./scripts/session.sh
```

`./scripts/absence_setup.sh --fix`（および `/absence setup`）でも同じ取得が行われます。
セッションが切れたときも同じコマンドで取り直せます。

#### 3. 時間割を設定

`data/timetable.example.md` を参考に `data/timetable.md` を作成してください:

```bash
cp data/timetable.example.md data/timetable.md
```

`data/timetable.md` を自分の時間割に編集してください。フォーマット:

```markdown
### 月曜日

- 1限/授業名/講師名先生
- 2限/授業名/講師名先生
```

#### 4. スクリプトに実行権限を付与

```bash
chmod +x scripts/login.sh scripts/attendance.sh scripts/absence_list.sh scripts/applications.sh scripts/absence_setup.sh scripts/session.sh
```

---

## 使い方

Claude Code を起動し、用途に応じて以下のいずれかのコマンドを入力してください。

### `/absence setup` — 初期セットアップ

```
/absence setup           # セットアップを対話で実行
/absence setup --check   # 現状の診断だけ（設定は変更しない）
```

やること:

1. **環境診断** — 必要コマンド・`.env`・時間割・実行権限・`logs/log` の有無をチェック
2. **自動修復** — 雛形のコピー、`chmod +x`、ディレクトリ作成
3. **`.env` の入力** — 未設定・雛形のままの項目だけを対話で埋める
4. **時間割の作成** — `data/timetable.md` / `data/weekdays.md` を整える
5. **疎通確認** — 実際にポータルへアクセスして出欠データが取れるか確認
6. **Chrome 連携の確認** — Claude in Chrome 拡張機能につながるか確認

### `/absence` — 手動で公欠申請

```
/absence
```

あとは対話に従って進めるだけです:

1. **日付入力** — 公欠を申請する日付を入力（例: `2026-07-04`）
2. **授業選択** — 該当日の授業が一覧表示されるので番号を選択（複数可）
3. **証明写真** — ファイルパスを入力（任意）
4. **理由入力** — 自分で入力 or 写真をもとにClaudeが自動生成
5. **申請実行** — Claude が Chrome で申請フォームに入力・写真を添付して送信（ログインはご自身で）
6. **ログ保存** — `logs/log/` に申請内容が保存されます

### `/absence-list` — 欠席日の一覧を申請ステータス付きで出力

```
/absence-list
```

学生ポータルの「出欠確認」ページが内部で使っている API エンドポイント
（`/PortalManagementWeb/public/attendancedetail/search`）を直接叩き、
欠席になっている日付を構造化データで取得して一覧表示します。HTMLのスクレイピングは行いません。

あわせて「申請一覧」の API から公欠届の申請状況を取得し、日付ごとのステータスを表示します:

```
欠席一覧（直近3ヶ月 / 全 30 コマ・13 日分）
内訳: ⬜ 未申請 10日 ・ 🕒 申請中 2日 ・ 🔸 一部申請 1日

   1) 🕒 申請中    2026-09-18 (金) … システム開発Ⅱ, ビジネストレーニング（4コマ）
   2) 🔸 一部申請  2026-09-16 (水) … ネットワーク演習Ⅱ（2コマ・うち1コマ申請済み）
   3) ⬜ 未申請    2026-09-09 (水) … ネットワーク演習Ⅱ（2コマ）
```

| 表示 | 意味 |
|------|------|
| ⬜ 未申請 | まだ公欠届を出していない（キャンセル済みの申請しか無い場合もこれ） |
| 🕒 申請中 | 提出済みだがまだ承認されていない（ポータル上は「未承認」） |
| 🔸 一部申請 | その日の欠席コマの一部だけが申請されている |
| ✅ 承認済 | 承認済み。一覧には表示されません（見出しに「承認済 N日は非表示」と出ます） |
| ❌ 却下 | 申請したが却下された |

コマ単位のステータスは `./scripts/absence_list.sh --detail 2026-09-18` で確認できます。
`/absence` で授業を選ぶときも、申請済みのコマには印が付き、既定では選ばれません（二重申請の防止）。

申請ステータスは申請ごとの詳細APIから取得するため初回だけ時間がかかりますが、
結果は `logs/.applications_cache.json` にキャッシュされ、2回目以降は高速です
（承認状態は毎回取り直すため、「未承認 → 承認済」の変化はキャッシュがあっても反映されます）。
ステータスが不要なときは `./scripts/absence_list.sh 1m --no-status` で省略できます。

表示範囲を引数で指定できます（省略時は **今年度 = 4/1以降**）:

```
/absence-list          # 今年度（4/1以降）
/absence-list 1m       # 直近1ヶ月
/absence-list 3m       # 直近3ヶ月
/absence-list 6m       # 直近6ヶ月
/absence-list 1y       # 直近1年
/absence-list all      # 全期間
/absence-list 20260601 # 指定日以降
```

---

## ファイル構成

```
.
├── .claude/
│   └── commands/
│       ├── absence-setup.md    # /absence setup の手順定義（初期セットアップ）
│       ├── absence.md          # /absence コマンド定義（手動申請）
│       └── absence-list.md     # /absence-list コマンド定義（欠席日一覧）
├── data/
│   ├── timetable.md            # 自分の時間割（.gitignore対象）
│   ├── timetable.example.md
│   └── weekdays.md             # 授業がある曜日
├── scripts/
│   ├── login.sh                # ポータルへのログインスクリプト（API取得用）
│   ├── session.sh              # ログインしてPHPSESSIDを取得し .env に自動設定
│   ├── attendance.sh           # 出欠データ取得（欠席日一覧の取得元）
│   ├── applications.sh         # 公欠届の申請データ取得（申請ステータスの取得元）
│   ├── absence_list.sh         # 欠席日を範囲指定でステータス付き整形表示
│   ├── absence_status.py       # 欠席データと申請データの突き合わせ・整形
│   └── absence_setup.sh        # セットアップ状態の診断・自動修復
├── logs/
│   ├── log/                    # 申請ログ（.gitignore対象）
│   └── .applications_cache.json # 申請詳細のキャッシュ（.gitignore対象）
├── .env                        # 環境変数（.gitignore対象）
└── .env.example                # 環境変数のテンプレート
```

---

## 注意事項

- `data/timetable.md` と `.env` は `.gitignore` に含まれているためコミットされません
