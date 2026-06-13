# 韓国語フラッシュカードアプリ 設計書

## 1. 概要

韓国語学習用フラッシュカードWebアプリ。2種類の学習モードを提供する。

| モード | 表面 | 裏面 |
|---|---|---|
| ハングル単語モード | ハングル単語 | 日本語訳 |
| 常用漢字モード | 日本常用漢字1文字 | ハングル読み方 |

---

## 2. 技術スタック

| レイヤー | 技術 |
|---|---|
| バックエンド | Python 3.12 + FastAPI + uvicorn |
| フロントエンド | React 18 (Vite) + TypeScript + TailwindCSS |
| データストア | SQLite (2DB) |
| Webサーバ | Nginx（本番: 静的ファイル配信 + APIリバースプロキシ） |
| コンテナ | Docker + Docker Compose |
| パッケージ管理 | pip (backend) / npm (frontend) |

---

## 3. ディレクトリ構成

```
flashcard-korean-language/
├── backend/
│   ├── Dockerfile           # バックエンドコンテナ定義
│   ├── main.py              # FastAPI アプリ エントリポイント
│   ├── database.py          # SQLite 接続ヘルパー
│   ├── routers/
│   │   ├── words.py         # GET /api/words/* (ハングル単語モード)
│   │   └── kanji.py         # GET /api/kanji/* (常用漢字モード)
│   ├── scripts/
│   │   ├── import_krdict.py # KRDICT JSON → krdict.db インポート
│   │   └── import_kanji.py  # PDF/CSV → kanji.db インポート
│   └── requirements.txt
├── frontend/
│   ├── Dockerfile           # フロントエンドコンテナ定義（マルチステージビルド）
│   ├── nginx.conf           # Nginx 設定（静的配信 + /api プロキシ）
│   ├── src/
│   │   ├── App.tsx
│   │   ├── types.ts          # 型定義
│   │   ├── api.ts            # バックエンドAPIクライアント
│   │   ├── components/
│   │   │   ├── FlashCard.tsx     # カード（表/裏フリップ）
│   │   │   ├── FilterPanel.tsx   # 等級・品詞フィルタ
│   │   │   └── ModeSelector.tsx  # モード切り替えタブ
│   │   └── hooks/
│   │       └── useFlashcard.ts   # カード状態管理ロジック
│   ├── index.html
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   └── package.json
├── data/                    # ホストにバインドマウント（DB永続化）
│   ├── krdict.db            # 韓国語単語DB（KRDICT由来）
│   └── kanji.db             # 常用漢字→ハングルDB
├── docker-compose.yml       # 本番用
├── docker-compose.dev.yml   # 開発用（ホットリロード）
├── docs/
│   └── design.md            # 本設計書
└── README.md
```

---

## 4. データベース設計

### 4.1 krdict.db（既存スキーマ流用）

参考コード `import_json.py` のスキーマをそのまま使用。

```sql
-- 単語エントリ
CREATE TABLE entries (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    target_code  INTEGER,
    word         TEXT    NOT NULL,       -- ハングル単語
    pronunciation TEXT   DEFAULT '',     -- 発音表記
    level        TEXT    DEFAULT '',     -- 초급 / 중급 / 고급
    pos          TEXT    DEFAULT '',     -- 품사 (명사, 동사, ...)
    level_code   TEXT    DEFAULT '',     -- level1 / level2 / level3
    pos_code     TEXT    DEFAULT ''      -- 1=명사, 5=동사, 6=형용사, ...
);

-- 語義
CREATE TABLE senses (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    entry_id     INTEGER NOT NULL REFERENCES entries(id),
    sense_order  INTEGER,
    definition   TEXT    DEFAULT ''      -- 韓国語定義文
);

-- 翻訳（日本語）
CREATE TABLE translations (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    sense_id     INTEGER NOT NULL REFERENCES senses(id),
    language     TEXT    DEFAULT '',     -- '일본어'
    trans_word   TEXT    DEFAULT '',     -- 日本語訳語
    trans_dfn    TEXT    DEFAULT ''      -- 日本語定義
);

CREATE INDEX idx_word      ON entries(word);
CREATE INDEX idx_level_pos ON entries(level_code, pos_code);
```

### 4.2 kanji.db（新規）

```sql
CREATE TABLE kanji (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    character   TEXT NOT NULL UNIQUE,  -- 漢字1文字 e.g. "日"
    hangul      TEXT NOT NULL          -- ハングル読み e.g. "일"
);

CREATE INDEX idx_character ON kanji(character);
```

---

## 5. データ取得・インポート

### 5.1 ハングル単語（KRDICT）

- **ソース**: KRDICT配布JSONファイル（手動ダウンロード済み）
- **スクリプト**: `backend/scripts/import_krdict.py`
  - 参考コード `import_json.py` をそのまま流用・パス調整
- **インポート先**: `data/krdict.db`

```bash
python backend/scripts/import_krdict.py --json-dir /path/to/krdict --db data/krdict.db
```

### 5.2 常用漢字→ハングル

- **第一候補**: `trilingual.jp` PDF（手動ダウンロード前提）
  - `backend/scripts/import_kanji.py --pdf /path/to/kanji-hangul.pdf --db data/kanji.db`
  - pdfplumber でテーブル抽出 → `character, hangul` を取得
- **フォールバック**: GitHub `masoris/hanja_hangul` の `src/hanja.csv`
  - `backend/scripts/import_kanji.py --csv /path/to/hanja.csv --db data/kanji.db`
  - 日本常用漢字2136字リストと突き合わせてフィルタ
  - 常用漢字リストは Unicode プロパティ `JOYO_KANJI` or 別途ハードコード

インポートスクリプトはPDF優先・CSV自動フォールバックで動作する。

---

## 6. API 設計

ベースURL: `http://localhost:8000`

### 6.1 ハングル単語モード

#### `GET /api/words/random`

ランダム単語をN件取得。

| パラメータ | 型 | デフォルト | 説明 |
|---|---|---|---|
| `level` | string | `""` (全等級) | `level1` / `level2` / `level3` |
| `pos` | string | `""` (全品詞) | `1`=名詞 / `5`=動詞 / `6`=形容詞 / `8`=副詞 |
| `count` | int | `1` | 取得件数（最大20） |

**レスポンス**:
```json
[
  {
    "word": "나무",
    "pronunciation": "나무",
    "grade": "초급",
    "pos": "명사",
    "senses": [
      {
        "trans_word": "木。樹木。",
        "trans_dfn": "줄기가 목질로 된 여러해살이 식물."
      }
    ]
  }
]
```

#### `GET /api/words/count`

フィルタ条件での件数確認（フロントのUI表示用）。

| パラメータ | 型 | 説明 |
|---|---|---|
| `level` | string | `level1` / `level2` / `level3` / `""` |
| `pos` | string | `1` / `5` / `6` / `8` / `""` |

**レスポンス**: `{"count": 2545}`

### 6.2 常用漢字モード

#### `GET /api/kanji/random`

ランダム漢字をN件取得。

| パラメータ | 型 | デフォルト | 説明 |
|---|---|---|---|
| `count` | int | `1` | 取得件数（最大20） |

**レスポンス**:
```json
[
  {"character": "日", "hangul": "일"},
  {"character": "本", "hangul": "본"}
]
```

#### `GET /api/kanji/count`

登録漢字数確認。

**レスポンス**: `{"count": 2136}`

---

## 7. フロントエンド設計

### 7.1 画面構成

```
┌─────────────────────────────────────┐
│  韓国語フラッシュカード              │
│  [ハングル単語]  [常用漢字]  ← タブ │
├─────────────────────────────────────┤
│  [等級: 全て▼] [品詞: 全て▼]        │  ← FilterPanel（ハングル単語モードのみ）
│                 件数: 2545件         │
├─────────────────────────────────────┤
│                                     │
│         ┌───────────────┐           │
│         │               │           │
│         │    나무        │  ← 表面  │
│         │               │           │
│         └───────────────┘           │
│          クリックで答えを表示        │
│                                     │
└─────────────────────────────────────┘

クリック後（フリップアニメーション）:

│         ┌───────────────┐           │
│         │  木。樹木。   │  ← 裏面  │
│         │               │           │
│         └───────────────┘           │
│          クリックで次の問題へ        │
```

### 7.2 コンポーネント責務

| コンポーネント | 責務 |
|---|---|
| `App.tsx` | モード状態管理、レイアウト |
| `ModeSelector.tsx` | タブ切り替え（ハングル単語 / 常用漢字） |
| `FilterPanel.tsx` | 等級・品詞セレクタ、該当件数表示 |
| `FlashCard.tsx` | カード表示・フリップアニメーション・クリックハンドラ |
| `useFlashcard.ts` | カードデータ取得・状態（表/裏）・次カード遷移ロジック |

### 7.3 カード状態マシン

```
[loading] → [front] → [back] → [loading] → ...
                ↑ APIから次カード取得
```

- `front` 表示中: クリック → `back` へ遷移（フリップアニメーション）
- `back` 表示中: クリック → API呼び出し → `loading` → 次カード `front`

### 7.4 フリップアニメーション

TailwindCSS + CSS3 `transform: rotateY` による3Dフリップ。

### 7.5 フィルタUI

- **等級**: `全て / 初級(초급) / 中級(중급) / 上級(고급)`
- **品詞**: `全て / 名詞 / 動詞 / 形容詞 / 副詞`
- フィルタ変更時に件数を即座に更新（`/api/words/count` 呼び出し）
- 件数0の場合はカード開始ボタンを無効化

---

## 8. Docker構成

### 8.1 コンテナ構成

```
┌──────────────────────────────────────────────┐
│  Docker Compose ネットワーク                  │
│                                              │
│  ┌──────────────────┐  /api/*  ┌──────────┐  │
│  │  frontend (Nginx) │ ──────► │ backend  │  │
│  │  :80             │         │ :8000    │  │
│  └──────────────────┘         └────┬─────┘  │
│                                    │        │
└────────────────────────────────────┼────────┘
                              volume │ ./data
                              ┌──────▼──────┐
                              │  data/      │
                              │  krdict.db  │
                              │  kanji.db   │
                              └─────────────┘
```

| コンテナ | ベースイメージ | 役割 |
|---|---|---|
| `backend` | `python:3.12-slim` | FastAPI + uvicorn |
| `frontend` | `node:20-slim` → `nginx:alpine` | React ビルド → Nginx 配信 |

### 8.2 各 Dockerfile

#### `backend/Dockerfile`

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### `frontend/Dockerfile`（マルチステージビルド）

```dockerfile
# --- ビルドステージ ---
FROM node:20-slim AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# --- 配信ステージ ---
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

#### `frontend/nginx.conf`

```nginx
server {
    listen 80;

    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://backend:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 8.3 docker-compose.yml（本番）

```yaml
services:
  backend:
    build: ./backend
    expose:
      - "8000"
    volumes:
      - ./data:/app/data
    restart: unless-stopped

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend
    restart: unless-stopped
```

### 8.4 docker-compose.dev.yml（開発: ホットリロード）

```yaml
services:
  backend:
    build: ./backend
    command: uvicorn main:app --host 0.0.0.0 --port 8000 --reload
    expose:
      - "8000"
    volumes:
      - ./backend:/app          # ソース変更を即時反映
      - ./data:/app/data
    restart: unless-stopped

  frontend:
    image: node:20-slim
    working_dir: /app
    command: npm run dev -- --host 0.0.0.0
    ports:
      - "5173:5173"
    volumes:
      - ./frontend:/app         # ソース変更を即時反映
    environment:
      - VITE_API_BASE_URL=http://localhost:8000
    depends_on:
      - backend
```

> 開発時は Vite の `vite.config.ts` で `/api` → `http://backend:8000` にプロキシ設定する。

---

## 9. 起動手順

### 初回セットアップ（DBインポート）

```bash
mkdir -p data

# KRDICT インポート（コンテナ内でスクリプト実行）
docker compose run --rm backend \
  python scripts/import_krdict.py \
  --json-dir /path/to/krdict \    # ← ホスト側パスをマウントして渡す場合は下記参照
  --db /app/data/krdict.db

# 漢字インポート（PDF）
docker compose run --rm \
  -v /path/to/kanji-hangul.pdf:/tmp/kanji-hangul.pdf \
  backend python scripts/import_kanji.py \
  --pdf /tmp/kanji-hangul.pdf --db /app/data/kanji.db
```

> KRDICT JSONディレクトリも同様に `-v /path/to/krdict:/tmp/krdict` でマウントして渡す。

### 本番起動

```bash
docker compose up -d
# → http://localhost でアクセス
```

### 開発起動（ホットリロード）

```bash
docker compose -f docker-compose.dev.yml up
# → http://localhost:5173 でアクセス
```

---

## 10. 実装順序

1. **データ層**: `data/krdict.db` インポート確認 → `kanji.db` インポートスクリプト作成
2. **バックエンド**: FastAPI + 2エンドポイント実装 → `backend/Dockerfile` 作成・動作確認
3. **フロントエンド**: Vite+React+Tailwind セットアップ → コンポーネント実装 → `frontend/Dockerfile` 作成
4. **Docker統合**: `docker-compose.yml` 作成 → `docker compose up` で疎通確認
5. **開発環境**: `docker-compose.dev.yml` でホットリロード確認

---

## 11. 未解決事項・注意点

| 項目 | 内容 |
|---|---|
| PDF解析精度 | trilingual.jp PDFのテーブル構造次第でパーサ調整が必要。問題があれば `masoris/hanja_hangul` CSVに切り替え |
| 常用漢字フィルタ | masoris CSVは全漢字収録のため日本常用漢字2136字でフィルタが必要（リストをスクリプト内にハードコード or 別ファイル管理） |
| 単語の複数義 | 1単語が複数senseを持つ場合、フラッシュカードでは第1義の `trans_word` のみ表示 |
| CORS | 本番はNginxリバースプロキシで解決。開発時はViteプロキシ or FastAPI CORSMiddleware |
| DBマウント | `data/` はホストにバインドマウント。コンテナ再ビルド後もデータ保持される |
