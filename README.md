# SoL Dance Community - ギャラ計算システム

スタッフのギャラ（報酬）を自動計算し、日本語対応の明細PDFをダウンロードできるシステム。

## システム構成

```
Google Sheets (attendance)
    ↓ GAS Web App API（ADMIN_TOKEN認証）
GitHub Pages (フロントエンド)
    → 集計・計算 → 明細PDF生成（日本語対応）
```

## 機能

- 月別のレッスンデータ自動取得（GAS API経由）
- 講師ごとのレッスン集計（10人以下 / 11人以上 自動判定）
- 講師別の単価入力 → ギャラ自動計算
- 明細書の宛名・交通費・控除額を手動編集可能
- 日本語対応の明細PDFダウンロード
- 係印「四月朔日」表示

## セットアップ手順

### Step 1: GAS に関数を追加

既存の Code.gs に **3箇所だけ** 追記します。既存機能への影響はありません。

#### 追加① `ADMIN_APIS` に1行追加（256行目付近）

```javascript
const ADMIN_APIS = new Set([
  'adminGetStatus',
  'check_fresh_member',
  // ... 既存のエントリ ...
  'force_record_renewal',
  'getGalaData',              // ← ★この1行を追加
]);
```

#### 追加② `handleAdminApi_` の switch に1 case 追加（10027行目付近）

```javascript
case 'getGalaData':
  return handleGetGalaData_(p);
```

#### 追加③ `gas/gala_additions.gs` の `handleGetGalaData_` 関数をファイル末尾に貼り付け

`gas/gala_additions.gs` の関数部分（コメントの「【追加③】」以降）をそのまま Code.gs の末尾にコピペしてください。

#### デプロイ

既存のウェブアプリを **新しいバージョン** として再デプロイするだけでOKです。

### Step 2: GitHub Pages

1. 新しいリポジトリを作成（例: `sol-gala-system`）
2. `index.html` をプッシュ
3. Settings → Pages → Source: `main` → Save
4. `https://yourusername.github.io/sol-gala-system/` でアクセス可能に

### Step 3: 初回設定

1. ブラウザでGitHub PagesのURLを開く
2. GAS Web App URLとADMIN TOKENを入力（ブラウザに自動保存）

## 使い方

1. **対象月を選択** → 「データ取得」
2. **講師を選択** → レッスン集計が自動表示
3. **単価を入力**（10人以下 / 11人以上）→ ギャラ自動計算
4. **明細を編集**（宛名・交通費・控除額など必要に応じて修正）
5. **プレビュー** で確認 → **「明細PDFダウンロード」**

## 明細書の項目

| 項目 | 入力方法 |
|------|----------|
| 年・月 | 自動（対象月から） |
| 宛名 | 自動（講師名）→ 手動修正可 |
| 労働日数 | 自動（レッスン数） |
| 労働時間 | 自動（stamp_count参照、1stamp=1時間） |
| 支給額 | 自動（単価×回数、区分ごとの内訳表示） |
| 交通費 | 手動入力（デフォルト0） |
| 控除 | 手動入力（デフォルト0） |
| 差引支給額 | 自動計算 |
| 事業所名 | SoL Dance Community |
| 係印 | 四月朔日 |

## ファイル構成

```
sol-gala-system/
├── index.html              # フロントエンド（GitHub Pages）
├── gas/
│   └── gala_additions.gs   # GAS追加コード（既存Code.gsに追記）
└── README.md
```

## 技術仕様

- **PDF日本語対応**: html2pdf.js（html2canvas + jsPDF）でHTMLを画像レンダリング → PDF化
- **認証**: 既存の ADMIN_TOKEN をそのまま使用
- **データ集計ロジック**: `date + class_id + instructor` でレッスン枠を特定
- **stamp_count**: 空欄/1 → 1カウント, 2 → 2カウント

## 既存システムへの影響

**影響なし。** 追加するのは以下の3点のみで、既存のルーティング・関数と一切干渉しません：

1. `ADMIN_APIS` Set に新しい文字列 `'getGalaData'` を追加 → この名前でリクエストが来ない限り何も起きない
2. `handleAdminApi_` switch に新しい case を追加 → 同上
3. ファイル末尾に独立した関数を追加 → 既存関数と名前が被らない（`handleGetGalaData_` は新規名）
