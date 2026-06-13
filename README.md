# 韓国語フラッシュカード

韓国語学習用フラッシュカードWebアプリ。

## 機能

| モード | 表面 | 裏面 |
|---|---|---|
| ハングル単語 | ハングル単語 | 日本語訳 |
| 常用漢字 | 日本常用漢字1文字 | ハングル読み方 |

- 等級（初級 / 中級 / 上級）・品詞でフィルタして出題
- カードをクリックで答えを表示、もう一度クリックで次の問題へ

## 技術スタック

- **バックエンド**: Python 3.12 + FastAPI
- **フロントエンド**: React 18 + TypeScript + TailwindCSS
- **インフラ**: Docker + Docker Compose + Nginx

## セットアップ

### 1. データの準備

このリポジトリにはデータファイルは含まれていません。以下から手動でダウンロードしてください。

#### KRDICT（ハングル単語データ）

1. [国立国語院 한국어기초사전](https://krdict.korean.go.kr/) からAPIキーを取得、またはJSONデータをダウンロード
2. `external/krdict/` に配置

#### 漢字→ハングル対応表

1. [trilingual.jp](https://trilingual.jp/) の「漢字ハングル対応表」PDFをダウンロード
2. `external/trilingual.jp/kanji-hangul.pdf` として配置

### 2. DBインポート

```bash
mkdir -p data

# KRDICT インポート
docker compose run --rm \
  -v $(pwd)/external/krdict:/tmp/krdict \
  backend python scripts/import_krdict.py \
  --json-dir /tmp/krdict --db /app/data/krdict.db

# 漢字インポート
docker compose run --rm \
  -v $(pwd)/external/trilingual.jp/kanji-hangul.pdf:/tmp/kanji-hangul.pdf \
  backend python scripts/import_kanji.py \
  --pdf /tmp/kanji-hangul.pdf --db /app/data/kanji.db
```

### 3. 起動

```bash
docker compose up -d
# → http://localhost でアクセス
```

### 開発モード（ホットリロード）

```bash
docker compose -f docker-compose.dev.yml up
# → http://localhost:5173 でアクセス
```

## データライセンス

このアプリケーションのソースコードは [MIT License](LICENSE.txt) です。

ただし、使用するデータは別途ライセンスが適用されます。

| データ | 提供元 | ライセンス |
|---|---|---|
| KRDICT（한국어기초사전） | 국립국어원（国立国語院） | 공공누리（韓国公共ライセンス）。帰属表示必須、商用利用は制限される可能性あり。詳細は [krdict.korean.go.kr](https://krdict.korean.go.kr) を参照。 |
| 漢字ハングル対応表 PDF | trilingual.jp | 明示的なライセンス記載なし。個人学習目的の使用を想定。 |

**重要**: KRDICTデータを利用する際は、国立国語院の利用規約を必ず確認してください。商用利用には別途許諾が必要な場合があります。
