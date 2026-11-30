<div align="center">

<img src="img/logo.png" alt="通勤看板ロゴ" width="96" height="96">

# 通勤看板

**路線ではなく「いつもの移動」で見る運行情報ボード。**

日本語 | [繁體中文](#繁體中文) | [English](#english)

[www.tsukinkanban.com](https://www.tsukinkanban.com)

</div>

---

## 日本語

### このアプリが解決したいこと

首都圏の移動は、相互直通運転や乗り継ぎによって、一つの移動に複数の事業者・路線が関わります。一方で運行情報は事業者・路線ごとに発信されるため、「自分の移動に関わる路線はどれで、すべて問題ないか」を毎回自分で組み立て直す必要があります。

しかも生活の中には、通勤以外にも決まった移動があります。毎週の買い物、子どもの通学、家族の通院、空港や島へのアクセス。こうした移動は通勤ほど意識が向かず、確認も後回しにされがちです。

知りたいのは「山手線が今どうか」ではなく、「今日、この移動がスムーズにできるか」のはずです。**通勤看板**は、運行情報の単位を「路線」から「いつもの移動（シーン）」に組み替えた Web アプリ（PWA）です。

### 仕組み

- 一枚のカード ＝ 一つの移動（例：「平日の通勤」「子どもの通学」「伊豆大島へ」）
- 1 枚のカードに、事業者の異なる鉄道・バス路線、東海汽船の航路を最大 6 つまで登録でき、鉄道・バス・船を混在できます
- フライトは情報量が多いため、1 便ごとの専用カード・専用レイアウトで表示します（鉄道・バスのカードと同じボードに並べられます）
- カード表面のランプが、移動全体の状態を〇△×で集約して表示します

カードを**開かなくても**、画面をひと目見るだけで「今日の自分の移動のうち、どれが順調でどれに注意が必要か」がわかります。ボードには最大 5 枚のカードを表示できます。

初期状態のカードと路線はデモ用のスターターデッキです。**カード名・路線・カラーはすべて自由に入れ替えられ**、自分の生活に合わせたボードを作れます。

### ランプの見方

| 記号 | 意味 |
|---|---|
| 〇 | 平常（鉄道は遅延 5 分以内、船は運航予定） |
| △ | 遅れ（鉄道は 6〜15 分）、遅延・見合わせ等の発表、船の条件付き運航・出帆港変更・一部欠航 |
| × | 大幅な遅れ（鉄道は 16 分以上）、船の欠航、情報取得エラー |
| 吹き出し | お知らせの発表、情報確認中、運行中の列車がない、データの提供期間が終了した路線など |
| 地震・雨風・雪 | 運行情報に該当する記述があるときのみ表示 |

記号の形、点灯／消灯の明るさ、ランプ横の文章でも状態を伝えるため、色だけに頼らずに読み取れます。

船は、欠航で ×、条件付き運航・出帆港変更・一部欠航（区間欠航・寄港取りやめ）で △、就航判断待ち・出帆港未定などは吹き出しで表示します。本日運航がない航路や、時刻表のみのバスで本日の便がない場合も × になります。

### 主な機能

| 機能 | 説明 |
|---|---|
| シーンカード | 鉄道・バスの路線、船の航路を最大 6 つまで 1 枚のカードにまとめ、カードスタックで表示。タップで各路線の詳細を確認できます |
| カード表面のランプ | 〇△×の記号と文章で、移動全体の状態をカードを開かずに把握できます |
| 鉄道の遅延分数 | JR 東日本・東武鉄道・都営地下鉄・横浜市営地下鉄は、列車ロケーション情報から方向別の遅延分数を表示。湘南新宿ライン・上野東京ラインは直通列車を判定して運転系統単位で集計し、どの区間の遅れかを示します |
| 方面名での表示 | 「上り／下り」ではなく「大宮・上野・東京方面」のように、行き先の分かる方面名で表示します |
| バス | 都営バス・横浜市営バス・西武バスに対応。停留所順の路線表示、走行中車両の位置と車両ごとの遅れ、到着予測（あと○分／まもなく）、混雑度（提供がある場合）。カード上には自分で選んだ停留所（最大 2 つ）の到着予測を表示します |
| バス停留所検索 | 停留所名から、その停留所に停まる路線と到着情報を一覧できます |
| バス時刻表 | 停留所ごとに平日・土曜・休日の全日の時刻表を表示します（都営バス・横浜市営バス・西武バス・大島バス・三宅村営バス） |
| 船（東海汽船） | 伊豆諸島・小笠原航路の運航情報（運航予定・条件付き運航・一部欠航・就航判断待ち・欠航など）と、各島の本日の着岸港・出帆港変更を表示します。一部欠航では、寄らない港がわかるように表示します。航路はカードに追加でき、日付を切り替えて運航表も確認できます |
| 島しょ部のバス | 大島バス・三宅村営バスの時刻表に対応。三宅島では、船がその日どの港に着くかに応じて、当日運行する港別の便を自動で判定します |
| フライト | 羽田空港の出発便・到着便に対応（成田空港は JAL・ANA 便のみ）。JAL・ANA 便は搭乗口・ターミナル情報もあわせて表示します（Beta）。更新が 15 分以上途絶えた場合は、情報が古い可能性を表示します |
| 空港へのナビゲーション | フライトカードから Google マップを起動し、空港・ターミナルへの経路案内を開始できます |
| 公式サイトへのショートカット | カードに登録した路線・バス・航路の事業者公式サイトへ直接アクセスできます |
| 路線検索 | ヘッダーの検索から、鉄道・バス・船・フライトをインクリメンタルに検索・追加できます |
| パーソナライズ | カードの表示名やカラーを自由にカスタマイズ（端末内保存）。変更はワンタップで取り消せます |
| 同期時計 | 最終データ同期時刻を常時表示し、同期が途切れると警告します |
| 履歴 | 過去の運行状況を時系列で振り返ることができます（船は当日の運航情報の移り変わり） |
| 設定のエクスポート／復元 | クリップボードを介して設定を書き出し・読み込みできます |

### プライバシー

- 会員登録不要・広告なし・サードパーティ Cookie なし
- カードの内容やパーソナライズ設定は端末内（ブラウザ）にのみ保存され、サーバーには一切送信されません
- 位置情報は取得しません
- 設定の引き継ぎはクリップボード経由で行い、サーバーを経由しません
- ホーム画面に追加すれば、ネイティブアプリのように利用できます（PWA 対応）

### データソース

本サービスは、公共交通オープンデータセンターにおいて提供されるデータを利用しています。データは、必ずしも正確・完全なものとは限りません。本サービスの表示内容について、公共交通事業者への直接の問合せは行わないでください。

- 一部のデータ（JR 東日本・東武鉄道・西武鉄道・京急電鉄・京王電鉄・東急電鉄の運行情報、JR 東日本・東武鉄道の列車ロケーション情報、羽田のフライト情報）は「公共交通オープンデータチャレンジ2026」限定で提供されているもので、2027 年 2 月末まで提供予定です。提供終了後は該当する路線を「提供終了」と表示し、終了の 30 日前から予告します
- 船・島しょ部のバスは、東海汽船（時刻表・運航情報）、大島旅客自動車（大島バス時刻表）、三宅村（三宅村営バス時刻表）のデータを利用しています
- このサービスは、以下の著作物を改変して利用しています。
  - 東京都交通局、「運行情報」「列車ロケーション情報」「列車時刻表」「路線系統情報」「バスロケーション情報」「バス停情報」「バス路線情報」「バス時刻表」、クリエイティブ・コモンズ・ライセンス　表示4.0国際（https://creativecommons.org/licenses/by/4.0/deed.ja）
  - 三宅村、三宅村営バス 時刻表データ、クリエイティブ・コモンズ・ライセンス　表示4.0国際（https://creativecommons.org/licenses/by/4.0/deed.ja）
- 対応路線の一覧は、アプリ内「データ元」ページをご覧ください

> 本サービスは個人が開発・運営する**非公式**のサードパーティアプリであり、ODPT および各鉄道・交通事業者とは一切関係がありません。

### 技術構成

- **フレームワークなし** — HTML / CSS / JavaScript（ES Modules）のみで構築。動作にビルド工程は不要です
- **デプロイ** — Cloudflare Pages。公開時に `npm run build`（`scripts/build.mjs`）で JS・CSS を最小化した `dist/` を公開します。リポジトリのソースコードはそのままです
- **PWA** — `manifest.json` によるホーム画面追加・スタンドアロン表示に対応
- **状態保存** — IndexedDB（利用できない環境では localStorage）。サーバー側にユーザーデータは保存しません
- **通信の抑制** — バス・船のデータは、ボードに該当する路線・航路がある場合と検索時にのみ取得します
- **GTFS の取り込み** — 船・島しょ部のバスは GTFS 時刻表を利用。バックエンドが新しい版を毎日確認し、有効開始日に自動で切り替えます
- **アイコン** — [Lucide Icons](https://lucide.dev/)（SVG インライン埋め込み）

### ディレクトリ構成

```
tsukinkanban-web/
├── index.html              # エントリーポイント（アプリシェル）
├── manifest.json           # PWA マニフェスト
├── css/                    # スタイルシート（変数・アニメーション・バス・船など UI 部品別）
├── js/                     # アプリケーションロジック
│   ├── script.js           #   メインエンジン（カード描画・ランプ集約・操作）
│   ├── header.js           #   ヘッダー・検索・カプセルボタンのモード切替
│   ├── buses.js            #   バス（検索・到着予測・停留所パネル）
│   ├── bus-timetable.js    #   バス停留所の時刻表
│   ├── ship.js             #   船（東海汽船の航路カード・運航情報）
│   ├── flights.js          #   フライトカード
│   ├── add-panel.js        #   カードの追加
│   ├── edit-routes.js      #   カード内の路線編集
│   ├── personalization.js  #   カードのカスタマイズ・取り消し
│   ├── history-daemon.js   #   運行履歴の取得
│   ├── data-sources.js     #   データの提供状況・提供終了の案内
│   ├── clock.js            #   同期時計
│   └── ...
├── data/                   # 路線辞書・メニュー文言・端末内 DB
└── img/                    # ロゴ・画像
```

### ローカルで動かす

ビルド不要です。任意の静的サーバーでルートディレクトリを配信してください。

```bash
# 例 1: Python
python3 -m http.server 8000

# 例 2: VS Code の Live Server 拡張機能で index.html を開く
```

ブラウザで `http://localhost:8000` を開けば動作します（運行データの取得には外部 API への接続が必要です）。

### ライセンス

ソースコードは [AGPL-3.0](LICENSE) で公開しています。改変したものを再配布する場合や、Web サービスとして公開する場合は、改変後のソースコードを同じライセンスで公開してください。

「通勤看板」の名称とロゴは、ライセンスの対象外です。Google マップのロゴなど第三者のロゴ・アイコンは、それぞれの権利者に帰属します。詳しくは [NOTICE.md](NOTICE.md) をご覧ください。

`api.tsukinkanban.com` は本サイト（`www.tsukinkanban.com`）専用です。ライセンスの対象には含まれません。このコードをもとに別のサイトを公開する場合は、接続先を自分のバックエンドに変更してください（構築方法は [Wiki](https://github.com/Yu-En-Chen/tsukinkanban-web/wiki) をご覧ください）。

国や地方公共団体などの公的機関には、AGPL-3.0 とは別の個別ライセンスを無償で発行しています。詳しくは [NOTICE.md](NOTICE.md#公的機関向けの無償ライセンス) をご覧ください。

### お問い合わせ

- 開発者: YUEN CHEN（[@yueneuy_c](https://x.com/yueneuy_c)）
- ご意見・不具合報告: info(at)tsukinkanban.com（(at) を @ に読み替えてください）

---

## 繁體中文

### 這個 App 想解決的問題

首都圈的移動因為直通運轉與轉乘，一趟移動常牽涉多家業者、多條路線。但運行資訊是依業者、依路線各自發布，使用者每次都得自己重新組合「我這趟會用到哪幾條、是不是全部沒問題」。

而且生活中除了通勤，還有其他固定的移動：每週採買、小孩通學、家人就醫、前往機場或離島。這些移動不像通勤那樣受到關注，確認也常被往後排。

你真正想知道的從來不是「山手線現在怎樣」，而是「我今天這趟，順不順」。**通勤看板**（つうきんかんばん）就是把運行資訊的單位，從「路線」重組成「日常固定的移動（場景）」的行動網頁應用程式（PWA）。

### 運作方式

- 一張卡片 ＝ 一趟移動（例如「平日通勤」「小孩通學」「去伊豆大島」）
- 一張卡片最多可登錄 6 條不同業者的鐵道、巴士路線與東海汽船航路，鐵道、巴士、船可混合
- 航班資訊量多，以一班一張的專用卡片與專屬排版呈現（可與鐵道、巴士卡片排在同一個看板上）
- 卡片正面的燈號以〇△×彙整整趟移動的狀態

**不用點開卡片**，掃一眼畫面就知道「今天我的哪趟移動順利、哪趟需要注意」。看板上最多顯示 5 張卡片。

初始畫面上的卡片與路線是展示用的起手牌組，**卡片名稱、路線、顏色全部都能自由替換**，組出符合自己生活的看板。

### 燈號說明

| 符號 | 意義 |
|---|---|
| 〇 | 正常（鐵道誤點 5 分以內，船預定航行） |
| △ | 延誤（鐵道 6～15 分）、誤點或停駛等公告、船附條件航行、改港或部分停航 |
| × | 嚴重延誤（鐵道 16 分以上）、船停航、資料取得錯誤 |
| 對話框 | 有公告、資訊確認中、目前沒有列車在跑、資料提供期間已結束的路線等 |
| 地震、雨風、雪 | 只在運行資訊有相關描述時顯示 |

以符號形狀、亮滅明暗、燈號旁的文字說明來傳達狀態，不只依賴顏色。

船班停航為 ×，附條件航行、改港、部分停航（區間停航、取消靠港）為 △，等待開航判斷、靠港未定等以對話框表示。當天沒有航班的航路，或只有時刻表的巴士當天沒有班次時，也會顯示 ×。

### 主要功能

| 功能 | 說明 |
|---|---|
| 場景卡片 | 最多 6 條鐵道、巴士路線或船的航路收進一張卡片，以卡片堆疊呈現，點開可看各路線詳情 |
| 卡面燈號 | 以〇△×符號與文字，不點開卡片也能掌握整趟移動的狀態 |
| 鐵道誤點分鐘數 | JR 東日本、東武鐵道、都營地下鐵、橫濱市營地下鐵由列車位置資料顯示各方向誤點分鐘數；湘南新宿線、上野東京線判定直通列車後以運轉系統為單位彙整，標示誤點區段 |
| 方向名稱 | 不用「上行／下行」，而用「大宮・上野・東京方面」這類看得出目的地的方向名 |
| 巴士 | 支援都營巴士、橫濱市營巴士、西武巴士。依站序顯示路線、行駛中車輛位置與各車誤點、到站預測（還有○分／即將進站）、擁擠度（有提供時）；卡片上顯示自選站牌（最多 2 個）的到站預測 |
| 巴士站牌搜尋 | 輸入站牌名稱，一覽停靠該站的路線與到站資訊 |
| 巴士時刻表 | 依站牌顯示平日、週六、假日的全日時刻表（都營巴士、橫濱市營巴士、西武巴士、大島巴士、三宅村營巴士） |
| 船（東海汽船） | 顯示伊豆諸島、小笠原航路的運航狀況（預定航行、附條件航行、部分停航、等待開航判斷、停航等），以及各島當天的靠港與改港；部分停航時會標出不靠的港。航路可加入卡片，也能切換日期查看航班表 |
| 離島巴士 | 支援大島巴士、三宅村營巴士時刻表。三宅島會依當天船靠哪個港，自動判斷當天會開哪個港的班次 |
| 航班 | 支援羽田機場的出發與抵達航班（成田機場僅限 JAL、ANA 航班）；JAL、ANA 航班一併顯示登機門、航廈資訊（Beta）；超過 15 分鐘未更新時提示資料可能過舊 |
| 機場導航 | 從航班卡開啟 Google 地圖，導航至機場或航廈 |
| 官網捷徑 | 直接開啟卡片內路線、巴士、航路業者的官方網站 |
| 路線搜尋 | 從頂部搜尋列即時搜尋並加入鐵道、巴士、船、航班 |
| 個人化 | 自訂卡片的顯示名稱與顏色（僅存於裝置內），變更可一鍵復原 |
| 同步時鐘 | 常駐顯示最後資料同步時刻，同步中斷時發出警示 |
| 歷史紀錄 | 依時間軸回顧過去的運行狀況（船為當天運航資訊的變化） |
| 設定匯出／還原 | 透過剪貼簿匯出、匯入設定 |

### 隱私

- 免註冊、無廣告、不使用第三方 Cookie
- 卡片內容與個人化設定只存在你的裝置（瀏覽器）內，不會上傳到伺服器
- 不取得位置資訊
- 設定的轉移透過剪貼簿完成，不經過伺服器
- 支援 PWA，加入主畫面後可像原生 App 一樣使用

### 資料來源

本服務使用公共交通開放資料中心提供的資料。資料不保證正確、完整。請勿就本服務的顯示內容直接詢問公共交通業者。

- 部分資料（JR 東日本、東武鐵道、西武鐵道、京急電鐵、京王電鐵、東急電鐵的運行資訊，JR 東日本、東武鐵道的列車位置資訊，以及羽田的航班資訊）為「公共交通オープンデータチャレンジ2026」限定提供，預定提供至 2027 年 2 月底。提供結束後相關路線會顯示「提供終了」，並於結束前 30 天開始預告
- 船與離島巴士使用東海汽船（時刻表、運航資訊）、大島旅客自動車（大島巴士時刻表）、三宅村（三宅村營巴士時刻表）的資料
- 本服務改作並使用以下著作物：
  - 東京都交通局、「運行情報」「列車ロケーション情報」「列車時刻表」「路線系統情報」「バスロケーション情報」「バス停情報」「バス路線情報」「バス時刻表」、Creative Commons 姓名標示 4.0 國際（https://creativecommons.org/licenses/by/4.0/deed.ja）
  - 三宅村、三宅村營巴士 時刻表資料、Creative Commons 姓名標示 4.0 國際（https://creativecommons.org/licenses/by/4.0/deed.ja）
- 支援路線清單請見 App 內的「データ元」頁面

> 本服務為個人開發、營運的**非官方**第三方應用程式，與 ODPT 及各鐵路、交通業者皆無任何關係。

### 技術架構

- **無框架** — 純 HTML / CSS / JavaScript（ES Modules），執行不需要建置流程
- **部署** — Cloudflare Pages。部署時以 `npm run build`（`scripts/build.mjs`）將 JS、CSS 最小化後輸出到 `dist/` 再公開，repo 裡的原始碼不變
- **PWA** — 透過 `manifest.json` 支援加入主畫面與獨立視窗顯示
- **狀態儲存** — IndexedDB（無法使用時改用 localStorage），伺服器端不儲存任何使用者資料
- **減少通訊** — 巴士與船的資料只在看板上有對應路線、航路，或搜尋時才取得
- **GTFS 匯入** — 船與離島巴士使用 GTFS 時刻表，後端每天檢查新版本，到生效日自動切換
- **圖示** — [Lucide Icons](https://lucide.dev/)（以行內 SVG 嵌入）

### 目錄結構

```
tsukinkanban-web/
├── index.html              # 進入點（App Shell）
├── manifest.json           # PWA 設定檔
├── css/                    # 樣式表（變數、動畫、巴士、船等各 UI 元件）
├── js/                     # 應用程式邏輯
│   ├── script.js           #   主引擎（卡片繪製、燈號彙整與操作）
│   ├── header.js           #   頂部列、搜尋、膠囊按鈕模式切換
│   ├── buses.js            #   巴士（搜尋、到站預測、站牌面板）
│   ├── bus-timetable.js    #   巴士站牌時刻表
│   ├── ship.js             #   船（東海汽船航路卡片、運航資訊）
│   ├── flights.js          #   航班卡片
│   ├── add-panel.js        #   新增卡片
│   ├── edit-routes.js      #   編輯卡片內路線
│   ├── personalization.js  #   卡片個人化與復原
│   ├── history-daemon.js   #   取得運行歷史
│   ├── data-sources.js     #   資料提供狀態、提供結束的說明
│   ├── clock.js            #   同步時鐘
│   └── ...
├── data/                   # 路線字典、選單文案、裝置內資料庫
└── img/                    # Logo 與圖片
```

### 本機執行

不需要建置，用任何靜態伺服器指向專案根目錄即可：

```bash
# 方法 1：Python
python3 -m http.server 8000

# 方法 2：用 VS Code 的 Live Server 擴充功能開啟 index.html
```

在瀏覽器打開 `http://localhost:8000` 即可運作（取得即時運行資料需要能連上外部 API）。

### 授權

原始碼以 [AGPL-3.0](LICENSE) 公開。修改後再散布，或作為網路服務公開時，請把修改後的原始碼以相同的授權公開。

「通勤看板」的名稱與 Logo 不在授權範圍內。Google Maps 標誌等第三方的標誌與圖示，權利屬於各權利人。詳細內容請見 [NOTICE.md](NOTICE.md)（日文）。

`api.tsukinkanban.com` 是本站（`www.tsukinkanban.com`）專用，不在授權範圍內。用這份程式碼公開其他網站時，請把連線對象換成自己的後端（架設方式請見 [Wiki](https://github.com/Yu-En-Chen/tsukinkanban-web/wiki/%E8%87%AA%E8%A1%8C%E6%9E%B6%E8%A8%AD%E8%AA%AA%E6%98%8E)）。

### 聯絡方式

- 開發者：YUEN CHEN（[@yueneuy_c](https://x.com/yueneuy_c)）
- 意見回饋、問題回報：info(at)tsukinkanban.com（請將 (at) 替換為 @）

---

## English

**Tsukin Kanban** (通勤看板, roughly "commute board") is a web app (PWA) for checking whether the trips you make regularly in the Tokyo area are running normally today. The interface is in Japanese.

### Why this app exists

Tokyo's rail network is run by dozens of companies: JR East, Tokyo Metro, the city-run Toei Subway, and many private railways. Many trains also run "through" from one company's line onto another's without you changing trains, so a single everyday trip often involves three or four different operators.

Each operator publishes its own service updates, line by line. To find out whether your trip is affected, you have to know every line it uses and check each one separately. Transit apps usually follow the same structure, listing status line by line rather than by trip.

On top of the daily commute, people have other regular trips: a weekly trip to the shops, a child's school run (children in Tokyo often take the train to school on their own), a parent's hospital visits, or getting to the airport. The Tokyo area also includes the Izu Islands, reachable by ferry, where whether the ship sails depends on the weather.

Tsukin Kanban organizes service information around these trips instead of around lines. You set up a card for each trip, and the board tells you at a glance whether each one is fine today.

### How it works

- One card = one trip (for example, "Weekday commute", "Kid's school run", "Ferry to Izu Oshima")
- A card can hold up to 6 lines from different operators, mixing trains, buses and ferries
- Flights get their own card with a layout of their own, on the same board
- Lamps on the front of each card sum up the whole trip, so you don't need to open it

The board holds up to 5 cards. The cards you see at first are only examples: card names, lines and colors can all be changed to fit your own routine.

### Reading the lamps

The lamps use 〇, △ and ×, symbols that are widely used in Japan in the same way as a green, yellow and red traffic light.

| Symbol | Meaning |
|---|---|
| 〇 | Normal (trains: no more than 5 minutes late; ferries: scheduled to sail) |
| △ | Some disruption (trains: 6–15 minutes late, or an announced delay or suspension; ferries: sailing subject to conditions, departure port changed, or some stops cancelled) |
| × | Serious disruption (trains: 16 minutes or more late; ferries: cancelled), or the information couldn't be fetched |
| Speech bubble | There is an announcement, the information is still being checked, no trains are running right now, or the data for that line is no longer available |
| Earthquake / rain and wind / snow | Shown only when the service updates mention them |

The state is also shown by the shape of each symbol, how bright it is, and the text next to it, so color alone is never needed to read it.

For ferries, × means cancelled; △ means sailing subject to conditions, a change of departure port, or a partial cancellation (some legs or stops skipped); and the speech bubble means the decision to sail is still pending or the departure port hasn't been decided. A ferry route with no sailing today, or a timetable-only bus with no departures left today, also shows ×.

### Who it's for

- **People living or working in the Tokyo area.** This is who the app is designed for. It covers trains across the Tokyo area (Tokyo, Kanagawa, Saitama and Chiba), several bus operators, flights at Haneda (and JAL and ANA flights at Narita), and ferries to the Izu Islands.
- **Visitors to Tokyo.** If you are staying in Tokyo, you can set up cards for the trips you make often, such as hotel to office or hotel to the airport, and check them in one place. Keep in mind that the interface is in Japanese.
- **Outside Japan.** The live data covers only the Tokyo area, so the app itself isn't useful for transit elsewhere. The source code is open, though: the idea of organizing transit information by trip rather than by line, and the front end itself, can be adapted to another city by connecting your own backend (see the [Wiki](https://github.com/Yu-En-Chen/tsukinkanban-web/wiki/Self-Hosting-Guide)).

### Main features

| Feature | Description |
|---|---|
| Trip cards | Group up to 6 train lines, bus routes and ferry routes on one card, shown as a stack of cards. Tap a card to see the details of each line |
| Lamps on the card | The 〇△× symbols and text show the state of the whole trip without opening the card |
| Train delays in minutes | For JR East, Tobu Railway, Toei Subway and Yokohama Municipal Subway, shows how late trains are in each direction, based on train location data. For the Shonan-Shinjuku Line and Ueno-Tokyo Line, which run through several other lines, it works out which section the delay is on |
| Directions by destination | Japanese railways usually label directions as "inbound" and "outbound" (toward or away from central Tokyo). The app shows the destination instead, such as "toward Omiya / Ueno / Tokyo" |
| Buses | Toei Bus, Yokohama Municipal Bus and Seibu Bus. Shows stops in order, where each bus is and how late it is, arrival predictions ("in 3 min", "arriving"), and how crowded it is where available. A card can show arrivals for up to 2 stops you choose |
| Bus stop search | Search by stop name to see every route serving that stop and their next arrivals |
| Bus timetables | Full timetables for weekdays, Saturdays and holidays at each stop (Toei Bus, Yokohama Municipal Bus, Seibu Bus, Oshima Bus, Miyake Village Bus) |
| Ferries (Tokai Kisen) | Tokai Kisen is the ferry company serving the Izu Islands from Tokyo. Shows the status of sailings on the Izu Islands and Ogasawara routes (scheduled, subject to conditions, partly cancelled, decision pending, cancelled, etc.), and which port the ship uses at each island today. For partial cancellations, shows which stops are skipped. Ferry routes can be added to cards, and you can switch dates to see the sailing schedule |
| Island buses | Timetables for the buses on Izu Oshima and Miyakejima. On Miyakejima, the ferry uses a different port depending on the weather, and some buses only run to meet it. The app works out which of those buses run today from the port the ferry is using |
| Flights | Departures and arrivals at Haneda Airport (at Narita Airport, JAL and ANA flights only). JAL and ANA flights also show the gate and terminal (Beta). If updates stop for 15 minutes or more, the card warns that the information may be out of date |
| Directions to the airport | Open Google Maps from a flight card to get directions to the airport or terminal |
| Official sites | Jump straight to the official website of the operator of each line, bus route and ferry route on your cards |
| Search | Search for and add trains, buses, ferries and flights as you type, from the header |
| Personalization | Change card names and colors freely (saved on your device). Any change can be undone with one tap |
| Sync clock | Always shows when the data was last updated, and warns you when updates stop |
| History | Look back at how a line's status changed over time (for ferries, how today's status changed) |
| Export / restore settings | Copy your settings out and back in through the clipboard |

### Privacy

- No sign-up, no ads, no third-party cookies
- Your cards and personalization settings are stored only on your device (in the browser) and are never sent to the server
- No location data is collected
- Settings are transferred through the clipboard, not through the server
- Add it to your home screen to use it like a native app (PWA)

### Data sources

This service uses data provided by the Public Transportation Open Data Center (ODPT), Japan's open data platform for public transport. The data is not guaranteed to be accurate or complete. Please do not contact transport operators directly about what this service displays.

- Some data (service information for JR East, Tobu Railway, Seibu Railway, Keikyu, Keio and Tokyu; train location data for JR East and Tobu Railway; flight information for Haneda) is provided only for the Open Data Challenge for Public Transportation 2026, and is scheduled to be available until the end of February 2027. After that, the affected lines are shown as "data feed ended", with notice given from 30 days before
- Ferries and island buses use data from Tokai Kisen (timetables and service status), Oshima Ryokaku Jidosha (Oshima Bus timetables) and Miyake Village (Miyake Village Bus timetables)
- This service uses the following works in modified form:
  - Bureau of Transportation, Tokyo Metropolitan Government, "Train status information", "Train location information", "Train timetable", "Route information", "Bus location information", "Bus stop information", "Bus route information", "Bus timetable", Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/)
  - Miyake Village, Miyake Village Bus timetable data, Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/)
- For the list of supported lines, see the "データ元" (Data sources) page in the app

> This service is an **unofficial** third-party app developed and run by an individual. It is not affiliated with ODPT or with any railway or transport operator.

### Tech stack

- **No framework** — built with plain HTML / CSS / JavaScript (ES Modules). No build step is needed to run it
- **Deployment** — Cloudflare Pages. On publish, `npm run build` (`scripts/build.mjs`) minifies the JS and CSS into `dist/`, which is what gets served. The source code in the repository is left as is
- **PWA** — `manifest.json` supports adding to the home screen and standalone display
- **Storage** — IndexedDB (localStorage where it is unavailable). No user data is stored on the server
- **Fewer requests** — bus and ferry data is fetched only when the board has a matching route, or while searching
- **GTFS import** — ferries and island buses use GTFS timetables. The backend checks daily for new versions and switches over automatically on their effective date
- **Icons** — [Lucide Icons](https://lucide.dev/) (inline SVG)

### Directory structure

```
tsukinkanban-web/
├── index.html              # Entry point (app shell)
├── manifest.json           # PWA manifest
├── css/                    # Stylesheets (variables, animations, buses, ferries and other UI parts)
├── js/                     # Application logic
│   ├── script.js           #   Main engine (card rendering, lamp aggregation, interaction)
│   ├── header.js           #   Header, search, capsule button modes
│   ├── buses.js            #   Buses (search, arrival predictions, stop panel)
│   ├── bus-timetable.js    #   Bus stop timetables
│   ├── ship.js             #   Ferries (Tokai Kisen route cards and service status)
│   ├── flights.js          #   Flight cards
│   ├── add-panel.js        #   Adding cards
│   ├── edit-routes.js      #   Editing the lines on a card
│   ├── personalization.js  #   Card customization and undo
│   ├── history-daemon.js   #   Fetching service history
│   ├── data-sources.js     #   Data feed status and end-of-feed notices
│   ├── clock.js            #   Sync clock
│   └── ...
├── data/                   # Route dictionary, menu text, on-device database
└── img/                    # Logo and images
```

### Running locally

No build is needed. Serve the root directory with any static server.

```bash
# Option 1: Python
python3 -m http.server 8000

# Option 2: open index.html with the Live Server extension in VS Code
```

Open `http://localhost:8000` in your browser (fetching live service data requires a connection to the external API).

### License

The source code is released under [AGPL-3.0](LICENSE). If you redistribute a modified version, or make it available as a web service, please release your modified source code under the same license.

The name "通勤看板" (Tsukin Kanban) and its logo are not covered by the license. Third-party logos and icons, such as the Google Maps logo, belong to their respective owners. See [NOTICE.md](NOTICE.md) (in Japanese) for details.

`api.tsukinkanban.com` is for this site (`www.tsukinkanban.com`) only and is not covered by the license. If you publish another site based on this code, please point it to your own backend (see the [Wiki](https://github.com/Yu-En-Chen/tsukinkanban-web/wiki/Self-Hosting-Guide) for how to set one up).

### Contact

- Developer: YUEN CHEN ([@yueneuy_c](https://x.com/yueneuy_c))
- Feedback and bug reports: info(at)tsukinkanban.com (replace (at) with @)
