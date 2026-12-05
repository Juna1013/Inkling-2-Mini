# Inkling 2 Mini 🖋️

Thinking Machines Lab のマルチモーダルモデル [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) を、Hugging Face Transformers で動かして試すためのノートブックです。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Juna1013/Inkling-2-Mini/blob/main/Inkling_2_Mini.ipynb)

## Contents 📝

[Inkling_2_Mini.ipynb](./Inkling_2_Mini.ipynb) では以下を試しています。

- 画像とテキストを入力して質問する
- テキストだけで質問する (二分探索の実装と計算量の説明)
- ファイル操作と Python 実行のツールを持つ、簡易コーディングエージェントを動かす

## Setup on Google Colab 🚀 (推奨)

このノートブックは Google Colab 上で実装しています。

### Attention

- 次のランタイムで実行しました。
  - GPU: G4 (NVIDIA RTX PRO 6000、VRAM 約 96GB)
  - ハイメモリ
- G4 を使うには、Colab の有料プランまたはコンピューティングユニットが必要です。
- 初回はモデルの重み (約 20GB) のダウンロードが発生します。

### 1. open notebook

上の **Open In Colab** バッジからノートブックを開きます。

### 2. change runtime type

「ランタイム」→「ランタイムのタイプを変更」で、ハードウェア アクセラレータに **G4 GPU** を選び、ハイメモリを有効にします。

### 3. (optional) set Hugging Face token

トークンがなくても実行できますが、設定すると Hugging Face Hub のレート制限が緩和され、ダウンロードが速くなります。

Colab の「シークレット」に `HF_TOKEN` という名前で [Hugging Face のアクセストークン](https://huggingface.co/settings/tokens) を登録し、ノートブックからのアクセスを許可してください。

### 4. run cells

上のセルから順番に実行します。最初のセルで `transformers` と `accelerate` を最新版に更新します。

## Setup locally 🖥️

ローカル環境で動かす場合は以下の手順に従ってください。

### Attention

- **この手順は動作確認をしていません。** 確認済みの環境は Google Colab のみです。
- 事前に [Python](https://www.python.org) (3.10 以上) をインストールしておく必要があります。
- [モデルカード](https://huggingface.co/thinkingmachines/Inkling-2-Mini) では、VRAM 32GB 以上の GPU、またはメモリ 32GB 以上の Apple silicon 搭載 Mac が案内されています。ただし、このノートブックの Transformers を使う方法では、それより多くのメモリが必要になる可能性があります。
- Mac などで手軽に動かしたい場合は、モデルカードで紹介されている Ollama や llama.cpp も選択肢です (このノートブックのコードはそのままでは使えません)。

### 1. clone git repository

```bash
git clone "https://github.com/Juna1013/Inkling-2-Mini" && cd "./Inkling-2-Mini"
```

### 2. create virtual environment

```bash
python3 -m venv .venv && source .venv/bin/activate
```

Windows (PowerShell) の場合は `.venv\Scripts\Activate.ps1` で有効化します。

### 3. install dependencies

```bash
pip install -U transformers accelerate torch torchvision pillow jupyterlab
```

NVIDIA GPU を使う場合は、[PyTorch の公式サイト](https://pytorch.org/get-started/locally/) で環境に合ったインストールコマンドを確認してください。

### 4. start JupyterLab

```bash
jupyter lab Inkling_2_Mini.ipynb
```

### 5. edit notebook for local environment

エージェントの作業ディレクトリは Colab 向けのパスになっているため、次のように書き換えてください。

```python
# 変更前
WORKDIR = Path("/content/agent_workspace")

# 変更後
WORKDIR = Path("./agent_workspace")
```

`!nvidia-smi` は NVIDIA GPU がない環境ではエラーが表示されるので、削除して構いません。

## Notes ⚠️

### コーディングエージェントについて

保存されている実行結果では、**エージェントはタスクを完了していません。**

- モデルが指定の `<action>...</action>` 形式で出力できないことが多く、パースエラーが繰り返されました (ツールの実行に成功したのは `list_files` の 1 回です)。
- その後、`CUDA out of memory` で停止しました。

### コード実行の安全性

`run_python` ツールは、モデルが生成したコードをそのまま実行します。パスの制限はファイル操作の引数にかかるだけで、**実行されるコードは隔離されません。** ローカルで動かす場合は、コンテナや仮想マシンなどの隔離された環境を使ってください。

## License 📄

このリポジトリは [MIT License](./LICENSE) です。モデル本体は [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) で配布されており、利用時は [Model Acceptable Use Policy](https://thinkingmachines.ai/model-acceptable-use-policy/) も確認してください。
