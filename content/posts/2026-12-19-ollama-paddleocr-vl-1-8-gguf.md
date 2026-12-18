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

## 2. プロジェクト構成

画像、OCRの生テキスト、整形済みのMarkdown、スクリプトを、用途ごとのフォルダに分けます。

```text
project-ocr/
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

## 3. 専用Python仮想環境（`.venv`）

既存の汎用仮想環境（`my_venv`）とは分け、プロジェクト内に `.venv` を作成します。Ollama経由でGGUF版を動かすだけなら、OpenCVやPaddlePaddle本体（`libgl1`, `libgomp1`, `paddlepaddle-gpu` 等）は入れず、最小構成で足ります。

```bash
# 既存のvenvにいる場合だけ抜ける。入っていないときに実行するとエラーになる
deactivate

python3 -m venv .venv
source .venv/bin/activate
pip install ollama pillow pillow-heif

```

* `ollama`：ローカルOllama APIの呼び出し用
* `pillow` / `pillow-heif`：画像処理およびiPhoneの **HEIC** 形式をメモリ上でJPEGバイト列に変換して渡すため

---

## 4. Pythonスクリプト（フォルダ一括処理・HEIC対応）

`temperature: 0` を指定しておくと、同じ画像に対する出力の再現性が高くなります。HEICファイルはOllamaが直接読めないことがあるため、`pillow-heif` でJPEGバイトデータに変換して渡します。

スクリプトは `01_scripts/run_ocr.py` として保存します。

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

※上のコードが行っているのは、`02_images/` の画像を読み、結果を `03_output/` に `.txt` で書くところまでです。第5節の結果は、これをベースに Codex へ次の改良を加えてもらったあとのものです。

1. 画像パスを引数で渡せば1枚だけ処理、省略すればフォルダ一括処理
2. 複雑なレイアウトでは領域分割し、縦書きの列を右から左へ1列ずつOCR
3. 生テキストを `03_output/` に残したうえでMarkdownを `04_md/` に出力し、同一行が5行以上連続する箇所は「要確認」と表示

### 未公開画像はエージェントに渡さない

Ollamaでの推論と、Codex や Claude Code、Cursor などのAIエージェントとのやり取りでは、データの行き先が違います。

`run_ocr.py` からローカルの Ollama（`http://localhost:11434`）を呼んでいるあいだ、画像もOCRの出力も、このPC（WSL2内）の外には出ません。インターネットを使うのは `ollama pull` でモデルを取得するときだけで、取得後はオフラインでも同じ処理が動きます。

エージェントにスクリプトの作成と、ターミナルでの `.venv/bin/python 01_scripts/run_ocr.py` の実行を頼む段階では、送られるのは主にコード、ディレクトリ名、実行ログです。`02_images/` の画像そのものは、エージェントがファイルを開かない限り送られません。`03_output/` や `04_md/` を読ませて誤字や反復を直させたり、原画像を開いて列順を確認させたりすると、抽出テキストや画像がエージェントのサーバに送られます。

高山寺の未公開資料のように、外部に出せない画像をローカルだけで処理するときは、役割を分けます。

`run_ocr.py` のような単一スクリプトの小さな修正は、Ollama上のローカルLLM（この環境では `qwen3:14b`）で行います。スクリプトだけを渡せばよく、未公開画像は外に出ません。大規模な設計変更や、複雑な領域分割のロジックは、公開画像を使って Codex などのクラウド型エージェントに任せます。

1. **クラウド型に任せる開発:** `demo.png` や、第5節で使った上海博物館の公開画像だけで、設計変更や領域分割の作成・調整・動作確認を行う。
2. **本番の画像:** スクリプトが済んだら、エージェントは使わず、自分のターミナルから `.venv/bin/python 01_scripts/run_ocr.py` を実行する。
3. **エージェントを開いたままにするとき:** プロンプトや `AGENTS.md` / `CLAUDE.md` に、「`02_images/` の画像は直接読まない」「`03_output/` と `04_md/` の中身は参照しない」と書いておく。
4. **公開画像の探し方** `宋版`と`文化財`を指定して検索するか、国立国会図書館デジタルコレクション、国書データベース、京都大学貴重資料デジタルアーカイブなどで探してください。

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

* **まずはOllama単体＋軽量なPython環境で十分実用的**。LM Studioを別途入れなくても、普段のターミナルから呼び出せる。未公開画像をエージェントに渡さない分け方は、第4節に書いた。
* **VLM単体ではレイアウト解析が弱点になりやすい**ため、見開きや解説欄つきの画像は「領域分割」「1列ずつの切り出し」で反復ハルシネーションを防ぐのが有効。
* 画像枚数が増えて手動の座標分割が手間になったら、前処理（レイアウト解析）だけPaddlePaddleに任せ、文字認識をOllama（OpenAI互換エンドポイント `http://localhost:11434/v1`）に投げる `paddleocr doc_parser` 連携を検討する。

---

## 8. LM Studioでも同じ要点

LM Studioでも、ここで整理したやり方（フォルダ一括処理・領域分割・1列ずつのOCR・`temperature: 0`での再現性確保・生テキストとMarkdownの2段階保存）をほぼそのまま使えます。

LM Studioには OpenAI互換のローカルAPIサーバー（デフォルトで `http://localhost:1234/v1`）があります。Python側では `ollama` ライブラリを `openai` ライブラリに替え、画像は Data URL で渡します。フォルダ一括処理、領域分割、1列ずつのOCR、`03_output/` への生テキストと `04_md/` へのMarkdown保存は、下の `run_ocr` を呼ぶ側に残します。

### LM Studio側でやる準備

1. LM Studioで `PaddleOCR-VL-1.8 GGUF` をロードする。
2. 左側の **Developer**（または Local Server）タブで、ローカルサーバーを起動する（通常 `http://127.0.0.1:1234`）。

GUI上に、`http://localhost:1234/v1` のようなエンドポイントURLと、ロード中のモデル名（API Identifier）が表示されます。

### Pythonスクリプト側の違い

依存パッケージは次のとおりです。

```bash
pip install openai pillow pillow-heif

```

Ollama版は、HEICだけをJPEGバイト列にし、それ以外はファイルパスを渡していました。LM Studioでは、画像を JPEG の Data URL（`data:image/jpeg;base64,...`）にして渡します。

```python
import base64
from io import BytesIO
from pathlib import Path
from openai import OpenAI
from PIL import Image
import pillow_heif

pillow_heif.register_heif_opener()

# LM Studioのローカルサーバーに接続（api_key は空でなければよい）
client = OpenAI(base_url="http://localhost:1234/v1", api_key="lm-studio")
# LM Studio画面に表示される API Identifier を書く
MODEL = "paddleocr-vl-1.8-gguf"

def image_to_data_url(img_path: Path) -> str:
    """画像をJPEGのData URL（Base64）に変換する。HEICもこの経路で渡す。"""
    with Image.open(img_path) as im:
        buf = BytesIO()
        im.convert("RGB").save(buf, format="JPEG", quality=95)
        b64 = base64.b64encode(buf.getvalue()).decode("utf-8")
    return f"data:image/jpeg;base64,{b64}"

def run_ocr(img_path: Path, prompt: str = "OCR:") -> str:
    data_url = image_to_data_url(img_path)
    response = client.chat.completions.create(
        model=MODEL,
        messages=[
            {
                "role": "user",
                "content": [
                    {"type": "text", "text": prompt},
                    {"type": "image_url", "image_url": {"url": data_url}},
                ],
            }
        ],
        temperature=0,
    )
    return response.choices[0].message.content

```

`run_ocr` の戻り値は、第4節の掲載コードと同じく `03_output/` にそのまま書きます。`04_md/` へのMarkdownと、同一行が5行以上続くときの「要確認」は、第4節末の改良リストにあるもので、掲載しているコードには入っていません。

この関数は PNG も含め、すべての画像を JPEG（quality 95）に変換してから渡します。細字の多い資料では、ファイルパスのまま渡した Ollama 版と結果がずれることがあります。

### Ollama版との違い・注意点

* **処理の骨格は同じです。** フォルダ一括処理、宋版のような複雑な画像の領域分割と1列切り出し、`03_output/`（生テキスト）と `04_md/`（整形Markdown）の分離、同一行が5行以上続く箇所の「要確認」は、同じロジックのまま `run_ocr` に渡せます。
* **WSL2からWindows側のLM Studioへ繋ぐとき。** この記事の環境（Windows 11）では、WSL2から `localhost` に届くことが多いです。接続できないときは、Windows側のIPアドレスを `base_url` に書き、LM Studioのサーバー設定でネットワークからの接続を許可します。
* **両方で使える書き方。** 第7節で触れたとおり、Ollamaにも OpenAI互換エンドポイント（`http://localhost:11434/v1`）があります。最初から `openai` ライブラリの形で書いておけば、`base_url` と `MODEL` を切り替えるだけで LM Studio と Ollama の両方に使えます。Ollama側のモデル名は `AuditAid/PaddleOCR-VL-1.8-GGUF` です。

