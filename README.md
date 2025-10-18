# P4_Sample

P4プログラミングのサンプルプロジェクトです。p4appを使用してP4プログラムを簡単に開発・テストできます。

## 必要な環境

- Docker
- p4app (このリポジトリの親ディレクトリに配置)

## セットアップ

1. このリポジトリをクローンまたはダウンロード
2. 設定ファイルを作成して、あなたの環境に合わせて設定

```bash
# 設定ファイルのテンプレートをコピー
cp config.env.template config.env

# 設定ファイルを編集
nano config.env
```

### 設定ファイルの例

```bash
# config.env
USERNAME=your_username
P4APP_DIR=../p4app
LOG_DIR=/tmp/p4app_logs
P4APP_IMAGE=p4lang/p4app:latest
```

**注意**: `config.env`ファイルは個人設定ファイルのため、リポジトリには含まれません。必ず`config.env.template`をコピーして設定してください。

## 使用方法

### 基本的な実行

```bash
# 独自のP4プログラムを実行
./run_p4app.sh my_router

# 例のプログラムを実行
./run_p4app.sh simple_router
./run_p4app.sh simple_counter
```

### 利用可能なコマンド

```bash
# ヘルプを表示
./run_p4app.sh --help

# 利用可能なパッケージを一覧表示
./run_p4app.sh --list

# ビルドのみ実行（Mininetは起動しない）
./run_p4app.sh --build my_router

# ログディレクトリをクリーンアップ
./run_p4app.sh --clean
```

## プロジェクト構造

```
src/
├── README.md                    # このファイル
├── config.env                   # 環境設定ファイル
├── run_p4app.sh                 # 実行スクリプト
├── my_router.p4                 # 独自のP4プログラム
└── my_router.p4app/             # p4appパッケージ
    ├── p4app.json              # パッケージマニフェスト
    ├── my_router.config        # スイッチ設定
    └── my_router.p4            # P4プログラム（コピー）
```

## 独自のP4プログラムを作成する

1. 新しいP4ファイルを作成（例: `my_program.p4`）
2. 対応するp4appパッケージを作成
   ```bash
   mkdir my_program.p4app
   cp my_program.p4 my_program.p4app/
   # p4app.jsonと設定ファイルを作成
   ```
3. 実行
   ```bash
   ./run_p4app.sh my_program
   ```

## トラブルシューティング

- `p4appスクリプトが見つかりません`エラー: `config.env`で`P4APP_DIR`を正しく設定してください
- パッケージが見つからない: `./run_p4app.sh --list`で利用可能なパッケージを確認してください
- ログをクリアしたい: `./run_p4app.sh --clean`を実行してください

## ライセンス

このプロジェクトはMITライセンスの下で公開されています。
# P4_Practice
