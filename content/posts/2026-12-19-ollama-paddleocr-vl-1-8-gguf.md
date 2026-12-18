---
title: "OllamaでPaddleOCR-VL-1.8-GGUFを動かす：宋版・漢文OCRの環境構築と検証メモ"
date: 2026-12-19T07:00:00+09:00
draft: false
description: "LM Studioを入れず、既存のOllama上で PaddleOCR-VL-1.8-GGUF を動かし、宋版・解説欄・HEIC画像で検証した手順をまとめる"
tags:
- "Ollama"
- "OCR"
- "PaddleOCR"
- "WSL2"
- "古典籍"
categories:
- "ツール"
---

知人から「LM Studioで **PaddleOCR-VL-1.8 GGUF**（BaiduによるオープンソースのOCR特化VLM）を試したところ、高速かつ認識率が高く、宋版の漢文テキストにも実用的だった」という情報を得ました。

普段使っている **Ollama** の環境がすでにあるため、新たにLM Studioを入れず、Ollama上で `AuditAid/PaddleOCR-VL-1.8-GGUF` を動かして宋版・解説欄・HEIC画像で検証した手順をまとめます。後から同じ環境で使い直すときのリファレンス用メモです。

---

## 1. 実行環境

* **OS:** Windows 11 Pro（WSL2 Ubuntu）
* **ハードウェア:** RTX 5060 Ti（VRAM 16GB） / Ryzen 7 7700 / メモリ 64GB（2025年10月購入）
* **推論基盤:** Ollama（WSL2側）
* **モデル:** `AuditAid/PaddleOCR-VL-1.8-GGUF`（約0.9Bパラメータの軽量VLM）
* **開発・実行補助:** Codex / Python 3（プロジェクト専用 `.venv`）

---

## 2. プロジェクト構成とリポジトリ初期化

画像ファイルや仮想環境をGit管理から外しつつ、スクリプト・Markdown・検証メモを残せるようにフォルダ構成を分けます。

```text
project-ocr/
├── .gitignore
├── 01_scripts/     # Ollama呼び出し用Pythonスクリプト
├── 02_images/      # 入力画像（PNG / JPG / HEIC 等）
├── 03_output/      # OCR生テキスト（そのまま保存）
├── 04_md/          # 整形済みMarkdown・照合メモ
└── 05_docs/        # ドキュメント類

```

### ディレクトリ作成・Ollamaの確認・モデル取得

```bash
mkdir -p ~/project-ocr/{01_scripts,02_images,03_output,04_md,05_docs}
cd ~/project-ocr

# GPUとOllamaの確認
nvidia-smi
ollama --version
ollama list

# モデルの取得と確認
ollama pull AuditAid/PaddleOCR-VL-1.8-GGUF
ollama show AuditAid/PaddleOCR-VL-1.8-GGUF

# テスト用デモ画像の取得（任意）
cd 02_images
wget -O demo.png https://paddle-model-ecology.bj.bcebos.com/paddlex/imgs/demo_image/paddleocr_vl_demo.png
cd ..

```

> **Ollamaの起動確認メモ**
> `ollama list` が通ればサーバーは応答しています。HTTP APIの確認は `curl http://localhost:11434`（`Ollama is running` と返ればOK）、WSL2のサービス状態は `systemctl status ollama` で見られます。

---

## 3. 専用Python仮想環境（`.venv`）と `.gitignore`

既存の汎用仮想環境（`my_venv`）とは分け、プロジェクト内に `.venv` を作成します。Ollama経由でGGUF版を動かすだけなら、OpenCVやPaddlePaddle本体（`libgl1`, `libgomp1`, `paddlepaddle-gpu` 等）は入れず、最小構成で足ります。

```bash
# 既存のvenvにいる場合は抜ける
deactivate

python3 -m venv .venv
source .venv/bin/activate
pip install ollama pillow pillow-heif

```

* `ollama`：ローカルOllama APIの呼び出し用
* `pillow` / `pillow-heif`：画像処理およびiPhoneの **HEIC** 形式をメモリ上でJPEGバイト列に変換して渡すため

### `.gitignore`

```gitignore
# Python仮想環境
.venv/
__pycache__/
*.py[cod]
*$py.class

# 画像データ
02_images/*
!02_images/.gitkeep

# OCR生出力（差分管理したい場合はコメントアウト）
03_output/*
!03_output/.gitkeep

# エディタ・OS一時ファイル
.DS_Store
Thumbs.db
*.swp
*~
.vscode/
.cursor/
.env
.env.local

```

### GitHubプライベートリポジトリの作成（`gh` CLI）

これは必要に応じて設定します。
`GitHub`を使っていて、`gh`コマンドが使える場合です。

```bash
touch 02_images/.gitkeep 03_output/.gitkeep 04_md/.gitkeep
git init -b main
git add .
git status
git commit -m "Initial commit: setup project-ocr structure"
gh repo create project-ocr --private --source=. --remote=origin --push

```

---

## 4. Pythonスクリプト（フォルダ一括処理・HEIC対応）

`temperature: 0` を指定しておくと、同じ画像に対する出力の再現性が高くなります。HEICファイルはOllamaが直接読めないことがあるため、`pillow-heif` でJPEGバイトデータに変換して渡します。

スクリプトのファイル名は、`run_ocr.py`や`ocr_test.py`などわかりやすい名前にすればいいと思います。

```python
from io import BytesIO
from pathlib import Path
from ollama import chat
from PIL import Image
import pillow_heif

pillow_heif.register_heif_opener()

IMAGE_DIR = Path("02_images")
OUTPUT_DIR = Path("03_output")
OUTPUT_DIR.mkdir(parents=True, exist_ok=True)

EXTENSIONS = {".png", ".jpg", ".jpeg", ".tif", ".tiff", ".webp", ".heic", ".heif"}
MODEL = "AuditAid/PaddleOCR-VL-1.8-GGUF"
PROMPT = "OCR:"

def prepare_image_input(img_path: Path):
    """HEICの場合はJPEGバイト列に変換し、それ以外はパス文字列を返す"""
    if img_path.suffix.lower() in {".heic", ".heif"}:
        with Image.open(img_path) as im:
            buf = BytesIO()
            im.convert("RGB").save(buf, format="JPEG", quality=95)
            return buf.getvalue()
    return str(img_path)

image_paths = sorted(
    p for p in IMAGE_DIR.iterdir()
    if p.is_file() and p.suffix.lower() in EXTENSIONS
)

for img_path in image_paths:
    out_path = OUTPUT_DIR / f"{img_path.stem}.txt"
    print(f"処理中: {img_path.name} -> {out_path.name}")
    image_data = prepare_image_input(img_path)

    response = chat(
        model=MODEL,
        messages=[
            {
                "role": "user",
                "content": PROMPT,
                "images": [image_data],
            }
        ],
        options={"temperature": 0},
    )

    out_path.write_text(response.message.content, encoding="utf-8")

```

※今回はこれをベースに、Codexに以下の改良を加えてもらいました。

1. 画像パスを引数で渡せば1枚だけ処理、省略すればフォルダ一括処理
2. 複雑なレイアウトでは領域分割し、縦書きの列を右から左へ1列ずつOCR
3. 生テキストを `03_output/` に残したうえでMarkdownを `04_md/` に出力し、同一行が5行以上連続する箇所は「要確認」と表示

---

## 5. 宋版・解説欄・HEICでの検証結果

### 1. 全体1枚のまま渡した場合（反復ハルシネーション）

左に宋版（《金剛記外別解》巻第二）、右に解説欄が並ぶ画像（`宋本《金剛記外別解》卷第二卷端鈐印解說.png`）をそのまま1枚で渡したところ、右側の解説欄や巻首題・印名は読めたものの、**左側の本文で「齊下」が807行連続する反復**が発生しました。

`宋本《金剛記外別解》卷第二卷端鈐印解說`は
上海博物館所蔵本がインターネットで公開されているのを
ダウンロードしたものです。

`宋本《金剛記外別解》卷第二卷端鈐印解說`と`上海博物館`
を指定して検索すれば画像と書誌情報が出てきます。

>本書は1950年代に葉恭綽から上海博物館へ寄贈・収蔵された善本の一つであり、巻端には彼の収蔵・鑑定を示す印記が残されています。

とのことでした。高山寺旧蔵本です。

### 2. 領域分割＋1列ごとの処理

左側の宋版だけを切り出した画像（`宋本《金剛記外別解》卷第二卷冒頭.png`）や、スクリプト側で左右を分割し縦書きを右から左へ1列ずつ渡す方式に変えたところ、反復は解消されました。

* **巻首題:** 「金剛記外別解卷第二」を正確に抽出
* **本文12列:** 読順どおりに出力（「第四釋經初題云金剛般若波羅蜜經者」〜「金剛亦復如是唯從大悲…」）
* **解説欄:** 右横書き見出し・印名（「天下無雙」「讀杜草堂」「恭綽長壽」「澄懷堂珍藏記」）と解説文を読順どおり出力
* **残る課題:** 破損箇所や余白の撰者表記・蔵書印の漏れ、細字の誤認（「利生」→「利竺」、「含身」→「含易」など）は残るため、`03_output/` の生テキストを保持したうえで原画像と照合する運用が必要

### 3. 再現性の確認（HEIC）

iPhoneで撮影した宋版の画像`IMG_3145.HEIC` を再実行したところ、前回の出力（26行・1,120バイト）と**改行を含めてバイト単位で完全一致**しました。`temperature: 0` のおかげで、同じ環境・同じプロンプトであれば再現性は非常に高いです。

---

## 6. VRAM使用量を確認するコマンド

推論中や直後に、以下のコマンドでGPUへの割り当て状況を確認できます。

```bash
# OllamaがロードしているモデルとVRAM/RAM割合
ollama ps

# GPU全体のVRAM使用量（リアルタイム監視）
nvidia-smi
watch -n 1 nvidia-smi

```

`PaddleOCR-VL-1.8-GGUF` は約0.9Bと軽量なため、RTX 5060 Ti（16GB）ではかなり余裕を持って動作します。

---

## 7. まとめ・今後の拡張ポイント

* **まずはOllama単体＋軽量なPython環境で十分実用的**。LM Studioを別途入れなくても、普段のターミナル・AIエージェント環境からそのまま呼び出せる。
* **VLM単体ではレイアウト解析が弱点になりやすい**ため、見開きや解説欄つきの画像は「領域分割」「1列ずつの切り出し」で反復ハルシネーションを防ぐのが有効。
* 画像枚数が増えて手動の座標分割が手間になったら、前処理（レイアウト解析）だけPaddlePaddleに任せ、文字認識をOllama（OpenAI互換エンドポイント `http://localhost:11434/v1`）に投げる `paddleocr doc_parser` 連携を検討する。

