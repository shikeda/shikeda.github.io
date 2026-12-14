---
title: "Rust製CLIツール ripgrep（rg）と qsv の導入と活用法（WSL2 / macOS）"
date: "2026-12-14"
draft: false
description: "人文系のTSV・XMLを扱う環境向けに、高速検索の ripgrep（rg）と巨大TSV/CSVを集計する qsv の導入手順、WSL2・macOSでのつまずき、コメント行付きTSVの扱いをまとめる"
tags:
- "Rust"
- "CLI"
- "ripgrep"
- "qsv"
- "TSV"
categories:
- "ツール"
---

Rust言語が話題ですが、人文系データや大規模なTSV・XMLコーパスを扱う研究環境では、**「自分でRustのコードを書く」こと以上に、「Rust製の高速なコマンドラインツールを導入する」こと**に即効性のあるメリットがあります。

今回は、定番の高速検索ツール **`ripgrep` (`rg`)** と、巨大なTSV/CSVファイルを軽快に集計・加工できる **`qsv`** の導入手順と、WSL2（Ubuntu）および macOS（Apple Silicon）で実際に遭遇したインストール時のつまずきポイント、さらに `#` コメント行を含むTSVデータを扱うための設定をまとめます。

---

## 1. `ripgrep` (`rg`) の導入と基本操作

`ripgrep`（コマンド名は `rg`）は `grep` の高速な代替ツールです。デフォルトで再帰検索を行い、`.gitignore` に指定されたファイルは自動で除外してくれます。UTF-8の日本語や漢字データの検索も高速かつ安定しています。

### インストール

* **WSL2（Ubuntu）**
```bash
sudo apt update && sudo apt install -y ripgrep

```


* **macOS（Homebrew）**
```zsh
brew install ripgrep

```



### 基本的な使い方

`grep` とほぼ同じ感覚で使えます。

```bash
# 特定のディレクトリ内のTSVファイルからIDを検索する
rg F00011 ~/Hdic_data/krm/*.tsv

# サブディレクトリも含めて .tsv のみを検索する
rg -g "*.tsv" F00011 ~/Hdic_data/krm/

# 完全一致（F000110 などを除外）で検索する
rg -w F00011 ~/Hdic_data/krm/*.tsv

# .gitignore の対象も含めて強制的に検索する
rg --no-ignore F00011 ~/Hdic_data/krm/*.tsv

```

#### 色付け表示とパイプ連携

`rg` はターミナルに直接出力するとき、検索語やファイル名・行番号に自動で色を付けてくれます。一方で、パイプで別コマンドに渡したりファイルにリダイレクト（`> result.tsv`）したりする際は自動で色付けを外すため、データに制御文字が混ざる心配がありません。

出力が多くて `less` で眺めつつ色を残したい場合は、`--color=always` と `less -R` を組み合わせます。

```bash
rg --color=always F00011 ~/Hdic_data/krm/*.tsv | less -R

```

---

## 2. `qsv` の導入（ビルド時の注意点と回避策）

`qsv` は、Excelやpandasで開くと重いTSV/CSVファイルをターミナル上で瞬時に集計・検索・結合できるツールです。

今回、WSL2 と macOS の両方でパッケージマネージャからの導入を試みましたが、いずれもソースからのビルドでつまずいたため、**GitHub Releases で配布されているビルド済みバイナリを直接配置する方法**が最も確実かつ数秒で完了しました。

### つまずきポイント（メモ）

* **WSL2（`cargo install qsv --locked`）**: 機能フラグ（`--features="feature_capable"`）を指定しないとバイナリが生成されず、フラグを付けても `qsv v16.1.0` では依存クレートの不整合でコンパイルエラーが発生した。
* **macOS（`brew install qsv`）**: `cmake` や `llvm`、`rust` などの巨大な依存関係を含むソースビルドが走り、Command Line Tools のバージョンや `cmake` の不整合でエラーになった。

### ビルド済みバイナリの導入手順

#### WSL2（Ubuntu）の場合

`/tmp` でアーカイブを解凍し、パスの通っている `~/.cargo/bin/` に配置します。

```bash
cd /tmp
curl -LO https://github.com/dathere/qsv/releases/download/16.1.0/qsv-16.1.0-x86_64-unknown-linux-gnu.zip
unzip qsv-16.1.0-x86_64-unknown-linux-gnu.zip
mv /tmp/qsv ~/.cargo/bin/
chmod +x ~/.cargo/bin/qsv
qsv --version

```

#### macOS（Apple Silicon）の場合

`aarch64-apple-darwin` 版をダウンロードして `/usr/local/bin/` に配置し、Gatekeeper の検疫属性（`com.apple.quarantine`）を解除します。

```zsh
cd /tmp
curl -LO https://github.com/dathere/qsv/releases/download/16.1.0/qsv-16.1.0-aarch64-apple-darwin.zip
unzip qsv-16.1.0-aarch64-apple-darwin.zip
mv /tmp/qsv /usr/local/bin/
chmod +x /usr/local/bin/qsv
xattr -d com.apple.quarantine /usr/local/bin/qsv
qsv --version

```

※ `/usr/local/bin/` への移動で権限エラーが出る場合は `sudo mv` を使用します。

---

## 3. `#` コメント行を含むTSVファイルを `qsv` で扱う設定

研究用データセットでは、TSVファイルの冒頭に `#` で始まるメタデータやライセンス表記などのコメント行を置くことがよくあります。そのまま `qsv headers` を実行すると、1行目のコメントが列名として認識されてしまいます。

```text
$ qsv headers ~/Hdic_data/krm/krm_wakun.tsv
1   # HDIC Project

```

これを解決するには、環境変数 **`QSV_COMMENT_CHAR`** に `#` を設定します。

* **WSL2（bash）の場合**
```bash
echo "export QSV_COMMENT_CHAR='#'" >> ~/.bashrc
source ~/.bashrc

```


* **macOS（zsh）の場合**
```zsh
echo "export QSV_COMMENT_CHAR='#'" >> ~/.zshrc
source ~/.zshrc

```



これで、`#` で始まるコメント行が常にスキップされるようになります。
（なお、ヘッダ行がなくデータ行から始まるファイルの場合は、各コマンドに `-n` オプションを付けます。）

さきほどうまくいかなかった `qsv headers` は次のように適切に表示されます。

```text
$ qsv headers ~/Hdic_data/krm/krm_wakun.tsv
1   wakun_id
2   definition_seq_id
3   kazama_location
4   hanzi_entry
5   wakun_elements
6   wakun_form
7   wakun_standard_hanzi
8   wakun_variant_in_hanzi
9   variant_hanzi_for_wakun
10  japan_knowledge_id
```

---

## 4. `qsv` の便利な使い方

拡張子が `.tsv` であればタブ区切りを自動認識します。末尾に `| qsv table` を繋ぐと、ターミナル上で列が整列して見やすくなります。

### データの検品・全体像の把握

```bash
# 列名と列番号を確認
qsv headers krm_wakun.tsv

# 行数（レコード数）を数える
qsv count krm_wakun.tsv

# 全列の基本統計（空白数・ユニーク数・文字長など）を確認
qsv stats krm_wakun.tsv --cardinality | qsv select field,type,min_length,max_length,nullcount,cardinality | qsv table

# 特定の列の出現頻度（表記揺れや異常値のチェック）
qsv frequency -s wakun_form --limit 20 krm_wakun.tsv | qsv table

```

### 検索・抽出・結合・重複チェック

```bash
# 特定の列を対象に正規表現検索（-v で不一致行を抽出）
qsv search -s wakun_form "やはら" krm_wakun.tsv | qsv table

# 必要な列だけを取り出す（列名でも列番号でも指定可）
qsv select 1,4,5 krm_wakun.tsv > subset.tsv

# 2つのTSVを共通のキー列で左外部結合する（VLOOKUPの代わり）
qsv join --left ID列 krm_wakun.tsv ID列 krm_main.tsv > merged.tsv

# 指定列の重複行だけを別ファイルに書き出す（検品用）
qsv dedup -s wakun_form --dupes-output dupes.tsv krm_wakun.tsv > /dev/null

```

### Excelとの相互変換とパイプ連携

```bash
# TSVをそのままExcelファイル（.xlsx）に変換
qsv to xlsx output.xlsx krm_wakun.tsv

# Excelファイルの特定シートをTSVとして抽出
qsv excel -s Sheet1 input.xlsx -d $'\t' > output.tsv

```

`qsv` は標準出力にデフォルトでカンマ区切り（CSV）を出すため、パイプで繋いで加工した後、最終的にTSVで保存したいときは末尾に `qsv fmt -t` を挟みます。

```bash
# 5列目で検索し、1,4,5列目だけを抽出してTSVとして保存
qsv search -s 5 "HH__" krm_wakun.tsv | qsv select 1,4,5 | qsv fmt -t > result.tsv

```

---

## まとめ

* テキスト全体の高速検索には **`rg`**、列構造を意識した検品・集計・結合には **`qsv`** を使い分けると、Pythonスクリプトを書くまでもない日常の作業が大幅に軽くなる。
* `qsv` のインストールは、`cargo` や `brew` でのビルドにこだわらず、GitHubのビルド済みバイナリを配置するのが最も確実。
* `#` コメント行を含むTSVを常用する場合は、`QSV_COMMENT_CHAR='#'` をシェルの設定ファイルに書いておくとストレスなく運用できる。

**追記**
この記事は、Geminiとの壁打ち対話を要約したものです。
