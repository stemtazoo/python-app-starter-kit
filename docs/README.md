# docs の役割

このフォルダには、`AGENTS.md` から必要なときだけ参照する詳細手順を置きます。

## 基本ルール

- `AGENTS.md`：ほとんどの作業で必要な **MUST、優先順位、判断基準**
- `docs/`：特定の作業で必要になる **HOW、具体例、詳細手順**
- 同じ詳細ルールを複数の文書へコピーしない
- ルールを変更するときは、まず「どの文書が正本か」を決めてから更新する
- 1回だけ発生した問題を、すぐ全体ルールへ追加しない

## 文書一覧

| 文書 | 正本として扱う内容 |
|---|---|
| [beginner-support.md](beginner-support.md) | 初回相談、心理的負担を減らす対話、小さな成功体験、学習支援 |
| [development-principles.md](development-principles.md) | 開発思想、Quick / Standard / Careful、試作優先の進め方 |
| [project-structure.md](project-structure.md) | 標準配置、`main.py`、`src/`、`start.bat`、`check.bat`、Python環境 |
| [security-and-privacy.md](security-and-privacy.md) | 秘密情報、個人情報、業務データ、共有前の安全確認 |
| [copy-paste-guide.md](copy-paste-guide.md) | 手作業でコードを反映するときの具体的な案内方法 |
| [troubleshooting.md](troubleshooting.md) | エラー画面、スクリーンショット、Tracebackを使った切り分け |
| [offline-packages.md](offline-packages.md) | プロキシ・オフライン環境でのパッケージ準備 |

## 更新方針

例えば、手作業での貼り付け方法を変える場合は `copy-paste-guide.md` を更新し、`AGENTS.md` には「この文書に従う」という入口だけを残します。

同様に、`start.bat` や `check.bat` の具体的な実装ルールは `project-structure.md`、スクリーンショット共有時の細かな注意は `security-and-privacy.md` または `troubleshooting.md` を正本とします。
