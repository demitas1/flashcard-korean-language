# 韓国語フラッシュカードアプリ 実装計画

## Context

設計書（docs/design.md）に基づき、韓国語フラッシュカードWebアプリを実装する。
`external/` に必要なデータファイルが揃った状態から開始する。

- `external/krdict/` : KRDICT JSON 11ファイル（約1GB、54,655エントリ）
- `external/trilingual.jp/kanji-hangul.pdf` : 常用漢字→ハングル対応表（20ページ、3,218行）

確認が取りやすいよう細かいPhaseに分割する。

---

## Phase 1: データインポートスクリプト

### Phase 1-A: KRDICT インポートスクリプト

**作成ファイル**: `backend/scripts/import_krdict.py`

参考コード `/home/demitas/work/tmp/korean_dict_api/import_json.py` をほぼそのまま流用。
変更点: デフォルトパスのみ調整。

DBスキーマ（参考コードと同一）:
```
entries(id, target_code, word, pronunciation, level, pos, level_code, pos_code)
senses(id, entry_id, sense_order, definition)
translations(id, sense_id, language, trans_word, trans_dfn)
```

**検証方法**:
```bash
cd backend
python scripts/import_krdict.py \
  --json-dir ../external/krdict \
  --db ../data/krdict.db
sqlite3 ../data/krdict.db "SELECT COUNT(*) FROM entries; SELECT COUNT(*) FROM translations WHERE language='일본어';"
# 期待: entries ~54,655件、translations 数万件
```

---

### Phase 1-B: 漢字インポートスクリプト

**作成ファイル**: `backend/scripts/import_kanji.py`

PDF解析方針:
- `pdftotext -layout` コマンドでテキスト抽出（pdfplumberは環境制限で不可）
- 2段組レイアウトを正規表現でパース
- パターン: `(\d+)\s+(\d+)\s+(\S)\s+(\S+)` → No., 級, 漢字, ハングル
- 複数読みは「、」区切りを `/` に変換してそのまま保存（例: `누、루` → `누/루`）
- フロントエンドでは `/` 区切りをそのまま表示

DBスキーマ（設計書から grade 列を追加）:
```sql
CREATE TABLE kanji (
    id        INTEGER PRIMARY KEY AUTOINCREMENT,
    character TEXT NOT NULL UNIQUE,
    hangul    TEXT NOT NULL,       -- 複数読みは "/" 区切り（例: "누/루"）
    grade     INTEGER DEFAULT 0    -- PDF の 級 列（1〜10）
);
```

**検証方法**:
```bash
python scripts/import_kanji.py \
  --pdf ../external/trilingual.jp/kanji-hangul.pdf \
  --db ../data/kanji.db
sqlite3 ../data/kanji.db "SELECT COUNT(*) FROM kanji; SELECT * FROM kanji LIMIT 10;"
# 期待: 約2,000〜3,218件
```

---

## Phase 2: バックエンドAPI

**作成ファイル**:
- `backend/requirements.txt`
- `backend/main.py`
- `backend/database.py`
- `backend/routers/words.py`
- `backend/routers/kanji.py`

### 実装内容

`database.py`: SQLite接続（db pathは環境変数 `DATA_DIR` で切り替え可能にする）

`routers/words.py`:
- `GET /api/words/random?level=&pos=&count=1` → ランダム単語（日本語訳つき）
- `GET /api/words/count?level=&pos=` → 件数

`routers/kanji.py`:
- `GET /api/kanji/random?count=1` → ランダム漢字
- `GET /api/kanji/count` → 件数

レスポンス型（WordItem）:
```json
{"word": "나무", "pronunciation": "나무", "grade": "초급", "pos": "명사",
 "senses": [{"trans_word": "木。樹木。", "trans_dfn": "..."}]}
```

**検証方法**:
```bash
cd backend
pip install fastapi uvicorn
DATA_DIR=../data uvicorn main:app --port 8000 &
curl "http://localhost:8000/api/words/random?level=level1&count=1"
curl "http://localhost:8000/api/words/count?level=level1"
curl "http://localhost:8000/api/kanji/random?count=3"
curl "http://localhost:8000/api/kanji/count"
```

---

## Phase 3: フロントエンドセットアップ

**作成**: `npm create vite@latest frontend -- --template react-ts`
その後 TailwindCSS を追加。

**作成ファイル**:
- `frontend/package.json`（自動生成）
- `frontend/vite.config.ts`（`/api` → `http://localhost:8000` プロキシ設定を追記）
- `frontend/tailwind.config.js`
- `frontend/src/types.ts`（WordItem, KanjiItem 型定義）
- `frontend/src/api.ts`（fetch ラッパー）

**検証方法**:
```bash
cd frontend && npm install && npm run dev
# → http://localhost:5173 でデフォルトViteページが表示されること
```

---

## Phase 4: フロントエンドコンポーネント

実装順序:

### Phase 4-A: FlashCard コンポーネント

**ファイル**: `frontend/src/components/FlashCard.tsx`

- props: `front: ReactNode`, `back: ReactNode`, `isFlipped: boolean`, `onFlip: () => void`, `onNext: () => void`
- TailwindCSS + CSS3 `transform: rotateY` の3Dフリップ
- `isFlipped=false`: front 表示、クリック → onFlip()
- `isFlipped=true`: back 表示、クリック → onNext()

**検証**: コンポーネント単体をApp.tsxに仮配置してフリップ動作確認

### Phase 4-B: useFlashcard フック

**ファイル**: `frontend/src/hooks/useFlashcard.ts`

- モードとフィルタ条件を受け取りカードデータを管理
- 状態: `card`, `isLoading`, `isFlipped`
- `flip()`: isFlipped を true に
- `nextCard()`: API呼び出し → カードデータ更新 + isFlipped=false にリセット

### Phase 4-C: FilterPanel + ModeSelector

**ファイル**:
- `frontend/src/components/FilterPanel.tsx`（等級・品詞セレクタ + 件数表示）
- `frontend/src/components/ModeSelector.tsx`（タブ切り替え）

### Phase 4-D: App.tsx 統合

全コンポーネントを組み合わせて動作確認。

**検証**: バックエンドを起動した状態で
- ハングル単語モード: フィルタ変更 → 件数更新 → カードフリップ → 次のカード
- 常用漢字モード: カードフリップ → 次のカード

---

## Phase 5: Docker化

### Phase 5-A: バックエンド Dockerfile

**ファイル**: `backend/Dockerfile`

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**検証**:
```bash
docker build -t flashcard-backend ./backend
docker run --rm -v $(pwd)/data:/app/data -p 8000:8000 flashcard-backend
curl http://localhost:8000/api/words/count
```

### Phase 5-B: フロントエンド Dockerfile + Nginx設定

**ファイル**:
- `frontend/Dockerfile`（マルチステージ: node:20-slim → nginx:alpine）
- `frontend/nginx.conf`（`/api/` → `http://backend:8000` プロキシ）

**検証**:
```bash
docker build -t flashcard-frontend ./frontend
docker run --rm -p 8080:80 flashcard-frontend
# → http://localhost:8080 でReactアプリが表示されること（APIは繋がらないがUI確認）
```

### Phase 5-C: docker-compose.yml（本番）

```yaml
services:
  backend:
    build: ./backend
    expose: ["8000"]
    volumes: [./data:/app/data]
    restart: unless-stopped
  frontend:
    build: ./frontend
    ports: ["80:80"]
    depends_on: [backend]
    restart: unless-stopped
```

**検証（エンドツーエンド）**:
```bash
docker compose up -d
# → http://localhost でフルスタック動作確認
docker compose down
```

### Phase 5-D: docker-compose.dev.yml（開発）

ホットリロード対応。ソースをボリュームマウントして開発効率化。

**検証**:
```bash
docker compose -f docker-compose.dev.yml up
# → http://localhost:5173 でフロント、http://localhost:8000 でバックエンド
# → ソース編集が即時反映されること
```

---

## 注意事項

- `data/` ディレクトリはホストにバインドマウント。DBインポートはコンテナ外（ホスト or `docker compose run`）で実行
- kanji PDFの複数読み（「누、루」等）は `"/"` 区切りで保存し、フロントエンドでそのまま表示（例: 裏面に `누/루`）
- KRDICT JSONのインポートは約1GB処理するため数分かかる
- `backend/scripts/` のスクリプトはコンテナに含めるが、起動時には実行しない
