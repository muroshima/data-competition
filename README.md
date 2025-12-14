# 🚀 SIGNATE：「第2回 国土交通省 地理空間情報データチャレンジ」

「第2回 国土交通省 地理空間情報データチャレンジ」の実装・分析用リポジトリです。

開発環境は Vertex AI Workbench を用い、データは安全性と再現性のため GCS にて集中管理 します。

---

## 📄 **関連ドキュメント（Notion）**

プロジェクトの背景・方針・タスク管理などの詳細はこちら：

🔗 **Notion プロジェクトページ**

https://www.notion.so/innovation-datastrategy/2-2bfbfc25ef538031bdd7c420d804bd20

---

# 🖥️ 開発環境（Vertex AI Workbench）

本プロジェクトでは、Google Cloud の **Vertex AI Workbench** を主な開発環境として利用します。

- **環境名**：`data-competition-wb`
- **プロジェクト**：`engineering-training`
- **リージョン**：asia-east1（台湾）
    - 東京リージョンに建てられなかったため
- **構成例**
    - CPU：n1-standard-8
    - GPU：当面なし(必要時に T4 をアタッチ)
    - OS：Workbench 標準イメージ（Ubuntu）
    - JupyterLab ベース開発環境

### 🧩 ライブラリ管理

本リポジトリのライブラリは `requirements.txt` に統一し、

```
pip install -r requirements.txt
```

で環境を再現します。

---

## 🔌 Workbench の起動・停止ルール（重要）

本プロジェクトで利用する Vertex AI Workbench（`data-competition-wb`）は、**180 分間操作がない場合、自動的に停止（シャットダウン）される設定**になっています。

### 利用時のルール

- **作業開始時**：GCP Console → Vertex AI → Workbench → **起動(Start)** を押して利用する
- **作業終了時**：必ず **停止(Stop)** を押す（誤課金防止のため）
- GPU が必要な場合は、必要に応じて GPU をアタッチして起動する

### 注意点

- 起動できない場合：他のメンバーが利用中の可能性があります
- 自動停止は 180 分で行われますが、トラブル防止のため手動停止推奨
- 停止忘れによる不要な課金が発生しないよう注意してください！

---

# 📦 データ管理（GCS）

プロジェクトの全データは、以下の GCS バケットにて管理します：

```
gs://innovation-data-competition/signate-competition-mlit-gis/
  ├── raw/                   # 元データ（主催者配布データ）
  │     ├── train.csv
  │     ├── test.csv
  │     └── ...
  │
  ├── processed/             # 前処理後データ（欠損処理・型変換など）
  │     ├── train_clean.parquet
  │     ├── test_clean.parquet
  │     └── ...
  │
  ├── features/              # 特徴量生成結果
  │     ├── features_v1.parquet
  │     ├── features_v2.parquet
  │     └── ...
  │
  ├── models/                # 学習済みモデル / チェックポイント
  │     ├── model_lgbm.pkl
  │     ├── model_xgboost.json
  │     └── ...
  │
  └── submissions/           # コンペ提出用ファイル
        ├── submission_v1.csv
        ├── submission_v2.csv
        └── ...

```

### 🔒 データを GCS 管理にする理由

- GitHub にデータを置かず **安全性が高い**
- 大容量データでも Workbench ↔ GCS の入出力が高速
- チーム全員が **同じデータ構成** を参照できる
- Vertex AI Training / Pipelines にスムーズ連携
- 再現性（Reproducibility）が確保できる
- Kaggle/SIGNATE ルール違反の “誤公開事故” を防げる

### 🧪 Workbench からのデータ読み込み例

```python
import pandas as pd

df = pd.read_csv(
    "gs://innovation-data-competition/signate-competition-mlit-gis/raw/train.csv"
)
```

ローカルにダウンロードする場合：

```bash
gsutil cp gs://innovation-data-competition/signate-competition-mlit-gis/raw/train.csv .
```

---

# 📁 リポジトリ構成

```
/repository-root/
  ├── notebooks/         # 分析/EDA/実験用ノートブック
  ├── src/               # 前処理・特徴量生成・学習コード
  ├── configs/           # ハイパーパラメータ等の設定
  ├── requirements.txt   # ライブラリ管理
  └── README.md          # 本ファイル
```

---

# 🚀 開発フロー（チーム標準）

1. Workbench 上で Notebook / Python で実験
2. raw → processed → features の順に GCS を更新
3. 学習済みモデルは `models/` に保存
4. 提出ファイルは `submissions/` に整理
5. コードは GitHub の PR ベースでレビュー
6. 必要に応じて Vertex AI Training へスケールアップ可能

---

# 📝 ルール

- **データは GitHub に置かない（GCS 管理）**
- **Notebook・コード・設定は GitHub へ**
- **環境再現は requirements.txt で統一**
- **作業ファイルの直置きは禁止**（notebooks/ または src/ へ）
