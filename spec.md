# TinyTroupe World Studio 詳細仕様書

> **文書バージョン:** 1.0  
> **作成日:** 2026-06-19  
> **対象:** ローカル／セルフホストの単一作者向け創作支援アプリ  
> **基盤:** TinyTroupe `v0.7.0`、Streamlit `1.58.0`、Python `3.11`  
> **目的:** 架空世界の住民を生成・配置・相互作用させ、生活文化、制度の穴、対立、噂、俗語、事件の種を発見する

---

## 目次

1. [概要](#1-概要)
2. [固定する設計判断](#2-固定する設計判断)
3. [対象範囲と非対象](#3-対象範囲と非対象)
4. [TinyTroupe機能との対応](#4-tinytroupe機能との対応)
5. [概念モデル](#5-概念モデル)
6. [システム構成](#6-システム構成)
7. [プロジェクト構成](#7-プロジェクト構成)
8. [依存関係と設定](#8-依存関係と設定)
9. [永続化モデル](#9-永続化モデル)
10. [データ仕様](#10-データ仕様)
11. [住民生成仕様](#11-住民生成仕様)
12. [シナリオ実行仕様](#12-シナリオ実行仕様)
13. [イベントとIntervention](#13-イベントとintervention)
14. [チェックポイント・再開・分岐](#14-チェックポイント再開分岐)
15. [観測・抽出・物語化](#15-観測抽出物語化)
16. [正史レビュー](#16-正史レビュー)
17. [Streamlit UI仕様](#17-streamlit-ui仕様)
18. [ジョブ管理](#18-ジョブ管理)
19. [エラー処理と運用](#19-エラー処理と運用)
20. [セキュリティとデータ保護](#20-セキュリティとデータ保護)
21. [テスト仕様](#21-テスト仕様)
22. [実装順序](#22-実装順序)
23. [受け入れ条件](#23-受け入れ条件)
24. [既知の制約](#24-既知の制約)
25. [参照資料](#25-参照資料)

---

# 1. 概要

## 1.1 プロダクト名

**TinyTroupe World Studio**（仮称）

## 1.2 一文で表す目的

作者が定義した世界の規則と情報格差の中へ、異なる背景・欲望・偏見を持つ住民を配置し、住民同士の反応から、作者が最初から書き込んでいない社会の細部や物語の火種を発見する。

## 1.3 中核となる思想

このシステムは、小説本文を自動生成するエディタではない。中心機能は次の循環である。

```text
世界を定義する
  ↓
住民を生成・編集する
  ↓
場面と事件を与える
  ↓
TinyWorld内で住民を行動させる
  ↓
会話・対立・誤解・生活習慣を観測する
  ↓
面白い発見だけ作者が正史へ採用する
  ↓
次の実験へ分岐する
```

## 1.4 成功状態

作者が次を短時間で行えることを成功とする。

- 架空都市、村、船、学校、宮廷などの住民集団を生成する
- 住民ごとの知識・噂・誤解・秘密を分ける
- 事件前後の住民反応を複数回シミュレーションする
- 誰が何を知り、誰が誰を疑い、何が歪んで伝わったかを追う
- 世界設定の矛盾、制度上の抜け道、日常文化、俗語、職業倫理、派閥対立を抽出する
- 出力をそのまま正史にせず、証拠付き候補として作者が採否を決める
- 任意のチェックポイントから別の事件へ分岐する

---

# 2. 固定する設計判断

この章の内容は、実装中に安易に変更しない。

## 2.1 TinyTroupeは直接使う

アプリの処理コードから、TinyTroupeの公開クラスとメソッドを直接呼ぶ。

```python
import tinytroupe.control as control
from tinytroupe import config_manager
from tinytroupe.agent import TinyPerson
from tinytroupe.environment import TinyWorld
from tinytroupe.factory import TinyPersonFactory
from tinytroupe.steering import Intervention, TinyStory
from tinytroupe.extraction import ResultsExtractor, ResultsReducer
from tinytroupe.experimentation import Proposition
from tinytroupe.profiling import Profiler
```

### 禁止する構成

以下は作らない。

- `TinyTroupeAdapter`
- `TinyPersonAdapter`
- `TinyWorldFacade`
- TinyTroupeのAPIを写した独自インターフェースやProtocol
- TinyTroupeの代わりに動作するスタブ、フェイク、ダミークラス
- TinyTroupe本体のフォーク
- 公開APIを隠す汎用ラッパークラス
- monkey patch
- Streamlitセッション内への`TinyPerson`や`TinyWorld`オブジェクトの保存

### 許可する構成

次はアプリ固有の処理なので実装してよい。

- JSONやMarkdownの読み書き
- Pydanticによる入力検証
- シナリオJSONからTinyTroupeの直接呼び出しへ展開する手続き関数
- 実行順を管理する`run_simulation()`関数
- Streamlitから子プロセスを起動するジョブ処理
- チェックポイントファイルの保存
- 抽出結果を正史候補へ変換する処理

## 2.2 バージョンを固定する

TinyTroupeはAPI変更が多い研究プロジェクトなので、`main`を使わず`v0.7.0`へ固定する。

```text
tinytroupe @ git+https://github.com/microsoft/TinyTroupe.git@v0.7.0
streamlit==1.58.0
```

アップグレードは独立した作業として行い、統合テスト完了前にバージョンを変更しない。

## 2.3 UIプロセスとシミュレーションプロセスを分ける

Streamlitは操作のたびにスクリプトを再実行する。一方、TinyTroupe `control`はプロセス内で同時に一つのシミュレーションだけを扱う。したがって、次の構成を固定する。

- Streamlitプロセス: 編集、起動、進捗表示、結果閲覧
- 子プロセス: 1ジョブにつき1プロセスでTinyTroupeを直接実行
- 子プロセス間: オブジェクト共有なし
- 進捗共有: SQLiteと成果物ファイル
- 外部キュー: 使用しない
- Redis、Celery、RabbitMQ: 使用しない

## 2.4 正史とシミュレーション出力を分ける

情報は次のレイヤーで管理する。

| レイヤー | 意味 | 自動更新 |
|---|---|---|
| 正史 | 作者が事実として承認した世界設定 | しない |
| 劇中の主張 | 噂、伝承、政治宣伝、誤情報 | しない |
| 住民の信念 | 個人が信じること。正誤を問わない | しない |
| シミュレーション仮説 | 実行中に生まれた発見 | 生成する |
| 正史候補 | 仮説のうち作者へ提示するもの | 生成する |
| 採用済み正史 | 作者が明示的に承認したもの | 作者操作のみ |

TinyTroupeの発言や`ResultsExtractor`の出力は、どれほど自然でも自動的に正史へ入れない。

## 2.5 場面をTinyWorldの単位にする

- 一つの`TinyWorld`は、一つの場所・時間帯・場面を表す
- 同じ住民を複数の`TinyWorld`へ同時所属させない
- 場所を移るときは、場面を終了して住民状態を保存し、新しい`TinyWorld`を作る
- 都市全体を一つの巨大な`TinyWorld`として常時実行しない
- 1場面の推奨住民数は3〜12人、ハード上限は20人

## 2.6 住民に世界全体を教えない

作者用の世界聖典を、全住民のプロンプトへ一括投入しない。

住民が参照できる情報だけを住民別の知識パックへまとめ、`TinyPerson.read_document_from_file()`で読み込ませる。これにより、階級差、地域差、情報統制、噂、秘密、誤解を保つ。

---

# 3. 対象範囲と非対象

## 3.1 対象範囲

- 架空世界プロジェクトの管理
- 世界知識の編集と配布範囲設定
- TinyPerson用JSONの作成、編集、履歴管理
- TinyPersonFactoryによる人口生成
- Fragmentによる文化、職業、宗教、派閥特性の再利用
- TinyWorldによる場面シミュレーション
- Interventionによる時限・条件付き事件
- ResultsReducerによる構造化ログ
- ResultsExtractorによる創作観点の分析
- Propositionによる簡易品質監査
- TinyStoryによる観測記録の物語形式への変換
- 状態保存、再開、分岐
- 正史候補の採用・保留・却下
- プロジェクトと実行成果物のZIP出力

## 3.2 非対象

- 完成小説の章立て・執筆・校正を一括で行う機能
- 複数作者のリアルタイム共同編集
- 商用SaaS向けの認証、課金、テナント分離
- 現実社会の予測や政策判断
- ゲームエンジンのような常時稼働世界
- 3Dマップ、戦闘計算、物理シミュレーション
- TinyTroupeの内部プロンプト改変
- 独自LLMクライアントによるTinyTroupe機能の置き換え
- 自動正史化

---

# 4. TinyTroupe機能との対応

| 創作用途 | 使用するTinyTroupe機能 | 使用方法 |
|---|---|---|
| 一人の住民 | `TinyPerson` | `.agent.json`を直接ロード |
| 住民の大量生成 | `TinyPersonFactory` | サンプリング空間から生成 |
| 共通文化・職業特性 | Fragment | `import_fragment()` |
| 一つの場面 | `TinyWorld` | 住民を配置して`run()` |
| 公開事件 | `TinyWorld.broadcast()` | 全員へ伝達 |
| 環境変化 | `broadcast_context_change()` | 場面条件を更新 |
| 私信・密告 | `TinyPerson.listen()` | 対象者だけへ伝達 |
| 目撃情報 | `TinyPerson.see()` | 視覚・描写を伝達 |
| 内的欲求 | `internalize_goal()` | 行動目的を与える |
| 思い込み・内心 | `think()` | 個人の内側へ刺激 |
| 住民関係 | `related_to()` / accessibility | 関係と会話可能範囲を設定 |
| 時限・条件付き事件 | `Intervention` | 関数条件と文章条件を設定 |
| 実行キャッシュ | `tinytroupe.control` | セグメント単位で記録 |
| 行動品質 | `action_generator` | ペルソナ遵守の検査と再生成 |
| 人口分布確認 | `Profiler` | `plot=False`で結果を保存 |
| 構造化イベント | `ResultsReducer` | メモリをイベント行へ還元 |
| 世界観の発見 | `ResultsExtractor` | 固定フィールドで抽出 |
| 品質監査 | `Proposition` | 知識漏れ・整合性を検査 |
| シーン記録 | `TinyStory` | 観測結果から年代記を生成 |
| コスト監視 | `TinyWorld.get_cost_stats()` | ステップごとに保存 |

`TinySocialNetwork`は初版では使用しない。住民の所属環境を場所として明確に扱うため、`TinyWorld`と住民間accessibilityを直接使う。

---

# 5. 概念モデル

## 5.1 エンティティ

```text
Project
├── KnowledgeItem
├── Fragment
├── Resident
│   ├── Baseline Persona
│   └── State Snapshot
├── PopulationDefinition
├── Scenario
│   ├── Scene
│   ├── Residents
│   ├── Interaction Topology
│   ├── Opening Events
│   └── Interventions
└── Run
    ├── Input Snapshot
    ├── Steps
    ├── Checkpoints
    ├── Raw Transcript
    ├── Structured Events
    ├── Extractions
    ├── Quality Audits
    ├── Chronicle
    └── Canon Candidates
```

## 5.2 KnowledgeItem

世界知識の最小単位。事実か噂か、誰が知るかを分ける。

### truth_status

- `canon`: 作者が真実として確定
- `diegetic_claim`: 世界内で流通する主張。真偽未確定または偽
- `simulation_hypothesis`: 実行から生まれた仮説。住民へ配布不可

### visibility.mode

- `public`: 全住民
- `locations`: 指定地域に属する住民
- `factions`: 指定派閥に属する住民
- `residents`: 指定住民のみ
- `author_only`: 作者のみ

## 5.3 Resident

住民は次の二層を持つ。

### Baseline Persona

- 生い立ち
- 性格
- 価値観
- 欲望
- 恐怖
- 職業
- 生活習慣
- 話し方
- 秘密
- 誤解
- 長期目標

TinyTroupeの`TinyPerson`仕様ファイルをそのまま保存する。

### State Snapshot

シミュレーション後の記憶、精神状態、関係変化を含む。次の場面へ継続する場合だけ使用する。Baselineを自動上書きしない。

## 5.4 Scenario

再実行可能な実験定義。住民、場所、初期日時、時間刻み、関係、最初の刺激、途中事件、実行回数、抽出設定を含む。

## 5.5 Run

Scenarioを、特定時点の正史・住民・設定で実行した不変の記録。実行開始時に入力をコピーし、以後プロジェクト側の編集から切り離す。

---

# 6. システム構成

## 6.1 論理構成

```text
┌─────────────────────────────────────────────┐
│ Browser                                     │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│ Streamlit process                           │
│ - Project/Canon/Resident/Scenario editors   │
│ - Job launch and cancel                     │
│ - Run monitor                               │
│ - Observatory and Canon Review              │
└───────────────┬─────────────────┬───────────┘
                │                 │
                │ JSON/MD/JSONL   │ SQLite
                │                 │
┌───────────────▼───────┐  ┌──────▼──────────┐
│ Project filesystem    │  │ worldstudio.db  │
│ - source data         │  │ - job state     │
│ - run artifacts       │  │ - heartbeat     │
└───────────────▲───────┘  └──────▲──────────┘
                │                 │
                └────────┬────────┘
                         │
┌────────────────────────▼────────────────────┐
│ One child process per job                   │
│ - imports TinyTroupe directly               │
│ - TinyPersonFactory / TinyPerson             │
│ - TinyWorld / Intervention                  │
│ - ResultsReducer / ResultsExtractor         │
│ - Proposition / TinyStory                   │
│ - writes checkpoints and progress           │
└─────────────────────────────────────────────┘
```

## 6.2 子プロセス分離の理由

- Streamlitの再実行でシミュレーション状態を失わない
- TinyTroupeのプロセスグローバルな登録情報をジョブ間で隔離する
- `control`の同時一シミュレーション制約を回避する
- 実行中もUIを操作できる
- PID単位で停止できる
- ジョブごとに`config.ini`とLLMキャッシュを分離できる

## 6.3 プロセス間通信

メッセージブローカーは使わない。

- 指示: 実行ディレクトリ内の`job_request.json`
- 状態: SQLite `jobs`
- 心拍: SQLite `heartbeat_at`
- キャンセル: `cancel.requested`ファイル
- ログ: `worker.log`
- 成果物: JSON、JSONL、Markdown

---

# 7. プロジェクト構成

```text
tinytroupe-world-studio/
├── streamlit_app.py
├── requirements.txt
├── requirements-dev.txt
├── config.template.ini
├── .streamlit/
│   └── config.toml
├── ui/
│   ├── dashboard.py
│   ├── world_bible.py
│   ├── residents.py
│   ├── scenarios.py
│   ├── run_console.py
│   ├── observatory.py
│   ├── canon_review.py
│   └── settings.py
├── worldstudio/
│   ├── __init__.py
│   ├── schemas.py
│   ├── paths.py
│   ├── atomic_io.py
│   ├── project_store.py
│   ├── knowledge_packs.py
│   ├── jobs.py
│   ├── worker.py
│   ├── population.py
│   ├── simulation.py
│   ├── interventions.py
│   ├── checkpoints.py
│   ├── extraction.py
│   ├── canon_candidates.py
│   └── export.py
├── tests/
│   ├── test_schemas.py
│   ├── test_project_store.py
│   ├── test_knowledge_packs.py
│   ├── test_job_state.py
│   ├── test_tinytroupe_load_save.py
│   ├── test_tinyworld_no_llm.py
│   └── test_live_smoke.py
└── data/
    ├── worldstudio.sqlite3
    └── projects/
        └── <project_id>/
```

`worldstudio/simulation.py`などはTinyTroupeを隠す層ではない。アプリ固有の実行順を記述し、その中からTinyTroupeのクラスを直接呼ぶ。

## 7.1 プロジェクト内

```text
data/projects/<project_id>/
├── project.json
├── knowledge/
│   └── <knowledge_id>.json
├── fragments/
│   └── <fragment_id>.agent.fragment.json
├── residents/
│   └── <resident_id>/
│       ├── resident.json
│       ├── baseline.agent.json
│       └── snapshots/
│           └── <snapshot_id>.agent.json
├── populations/
│   └── <population_id>.json
├── scenarios/
│   └── <scenario_id>.json
├── canon_candidates/
│   └── <candidate_id>.json
└── runs/
    └── <run_id>/
        ├── job_request.json
        ├── run_manifest.json
        ├── config.ini
        ├── input/
        │   ├── scenario.json
        │   ├── project.json
        │   ├── residents/
        │   ├── knowledge_packs/
        │   └── input_manifest.json
        ├── segments/
        │   └── 001/
        │       └── tinytroupe.cache.json
        ├── steps/
        │   └── 0001/
        │       ├── actions.json
        │       ├── world_state.json
        │       ├── runtime_state.json
        │       ├── transcript.md
        │       └── cost.json
        ├── final/
        │   ├── world_state.json
        │   ├── residents/
        │   ├── events.jsonl
        │   ├── world_extraction.json
        │   ├── resident_extractions.json
        │   ├── quality_audits.json
        │   ├── chronicle.md
        │   └── canon_candidates.json
        ├── worker.log
        └── cancel.requested
```

---

# 8. 依存関係と設定

## 8.1 Python

- Python `3.11`
- サポート範囲は`>=3.11,<3.13`
- 初版の動作確認対象はLinuxとmacOS
- Windows対応は後付けせず、必要時に別タスクで検証する

## 8.2 requirements.txt

```text
streamlit==1.58.0
tinytroupe @ git+https://github.com/microsoft/TinyTroupe.git@v0.7.0
```

TinyTroupeがPandas、Pydantic、OpenAI SDK、LlamaIndexなどを依存関係として導入する。アプリ側で同じ依存を重複指定しない。

## 8.3 requirements-dev.txt

```text
-r requirements.txt
pytest>=8,<9
```

## 8.4 config.template.ini

```ini
[OpenAI]
API_TYPE=openai
MODEL=gpt-5-mini
MAX_COMPLETION_TOKENS=128000
TIMEOUT=480
MAX_ATTEMPTS=5
WAITING_TIME=0
EXPONENTIAL_BACKOFF_FACTOR=5
EMBEDDING_MODEL=text-embedding-3-small
CACHE_API_CALLS=True
CACHE_FILE_NAME=openai_api_cache.json
MAX_CONTENT_DISPLAY_LENGTH=4096

[Simulation]
PARALLEL_AGENT_GENERATION=True
PARALLEL_AGENT_ACTIONS=True
RAI_HARMFUL_CONTENT_PREVENTION=True
RAI_COPYRIGHT_INFRINGEMENT_PREVENTION=True

[Cognition]
ENABLE_MEMORY_CONSOLIDATION=True

[ActionGenerator]
ENABLE_QUALITY_CHECKS=True
QUALITY_THRESHOLD=5
MAX_ATTEMPTS=3
ENABLE_REGENERATION=True

[Logging]
LOGLEVEL=INFO
LOGLEVEL_CONSOLE=ERROR
```

TinyTroupeの設定名に合わない項目がある場合、`v0.7.0`同梱の`config.ini`を正とし、統合テストで確認してから調整する。設定画面はINIの既知項目だけを編集する。

## 8.5 APIキー

OpenAI利用時:

```bash
export OPENAI_API_KEY="..."
```

Azure OpenAI利用時:

```bash
export AZURE_OPENAI_KEY="..."
export AZURE_OPENAI_ENDPOINT="..."
```

キーは次へ保存しない。

- project.json
- SQLite
- runディレクトリ
- Streamlit session_state
- worker.log
- ZIP出力

## 8.6 実行ごとのconfig.ini

ジョブ起動時にテンプレートからrunディレクトリへコピーし、子プロセスの作業ディレクトリをrunディレクトリにする。これにより次を分離する。

- TinyTroupe設定
- API呼び出しキャッシュ
- ログ
- モデル設定の入力スナップショット

---

# 9. 永続化モデル

## 9.1 原則

- 世界データの正本: JSON／Markdown相当の文字列を含むJSON
- TinyPersonの正本: TinyTroupe形式の`.agent.json`
- 実行状態: runディレクトリ
- ジョブの現在状態: SQLite
- すべてUTF-8
- JSONは`indent=2`、`ensure_ascii=False`
- 上書きは一時ファイルへ書いて`os.replace()`する
- IDはUUIDv7相当またはULID。実装を増やさないため初版は`uuid.uuid4().hex`

## 9.2 SQLite

起動時に次を設定する。

```sql
PRAGMA journal_mode=WAL;
PRAGMA foreign_keys=ON;
PRAGMA busy_timeout=5000;
```

### projects

```sql
CREATE TABLE IF NOT EXISTS projects (
    project_id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    project_path TEXT NOT NULL UNIQUE,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);
```

### jobs

```sql
CREATE TABLE IF NOT EXISTS jobs (
    job_id TEXT PRIMARY KEY,
    project_id TEXT NOT NULL,
    kind TEXT NOT NULL CHECK (
        kind IN ('generate_population', 'run_simulation')
    ),
    target_id TEXT NOT NULL,
    status TEXT NOT NULL CHECK (
        status IN (
            'queued',
            'starting',
            'running',
            'extracting',
            'completed',
            'completed_with_warnings',
            'cancel_requested',
            'cancelled',
            'failed'
        )
    ),
    pid INTEGER,
    progress_current INTEGER NOT NULL DEFAULT 0,
    progress_total INTEGER NOT NULL DEFAULT 0,
    phase TEXT,
    job_dir TEXT NOT NULL,
    created_at TEXT NOT NULL,
    started_at TEXT,
    heartbeat_at TEXT,
    finished_at TEXT,
    error_type TEXT,
    error_message TEXT,
    FOREIGN KEY(project_id) REFERENCES projects(project_id)
);
```

### インデックス

```sql
CREATE INDEX IF NOT EXISTS idx_jobs_project_created
ON jobs(project_id, created_at DESC);

CREATE INDEX IF NOT EXISTS idx_jobs_status
ON jobs(status);
```

## 9.3 SQLiteとファイルの責務

| 情報 | 保存先 |
|---|---|
| 世界設定本文 | projectファイル |
| 住民Persona | `.agent.json` |
| シナリオ | projectファイル |
| ジョブの生存状態 | SQLite |
| 実行入力 | run/input |
| ステップ結果 | run/steps |
| 最終分析 | run/final |
| 正史候補 | project/canon_candidates |
| APIキー | 環境変数のみ |

---

# 10. データ仕様

## 10.1 project.json

```json
{
  "schema_version": 1,
  "project_id": "p_01...",
  "title": "灰灯市",
  "premise": "人々が記憶を燃料として売買する港湾都市。",
  "default_language": "ja",
  "genre_tags": ["幻想", "群像劇", "政治"],
  "canon_revision": 12,
  "created_at": "2026-06-19T10:00:00+09:00",
  "updated_at": "2026-06-19T10:00:00+09:00"
}
```

### 制約

- `title`: 1〜100文字
- `premise`: 1〜5000文字
- `default_language`: 初版は`ja`
- `canon_revision`: 正史採用ごとに1増加

## 10.2 KnowledgeItem

```json
{
  "schema_version": 1,
  "knowledge_id": "k_01...",
  "title": "記憶税",
  "truth_status": "canon",
  "knowledge_kind": "law",
  "content": "市民は毎月、幸福な記憶を三分間分納める。",
  "visibility": {
    "mode": "public",
    "ids": []
  },
  "location_ids": ["loc_haitou"],
  "faction_ids": [],
  "resident_ids": [],
  "tags": ["税制", "記憶", "生活"],
  "author_notes": "徴収時の抜け道は未決定。",
  "provenance": {
    "source": "author",
    "run_id": null,
    "candidate_id": null
  },
  "revision": 1,
  "created_at": "2026-06-19T10:00:00+09:00",
  "updated_at": "2026-06-19T10:00:00+09:00"
}
```

### knowledge_kind

初版で許可する値:

```text
world_rule
law
history
location
institution
economy
technology
magic
religion
custom
language
faction
rumor
secret
other
```

### 検証規則

- `simulation_hypothesis`は知識パックへ入れない
- `author_only`は知識パックへ入れない
- `visibility.mode != public`なら`ids`を1件以上必要とする
- `diegetic_claim`は知識パック内で「未確認の主張」と明示する
- 正史から劇中の主張へ降格するときは履歴を残す

## 10.3 Fragment

TinyTroupe形式をそのまま保存する。

```json
{
  "type": "Fragment",
  "persona": {
    "beliefs": [
      "幸福な記憶を税として差し出すことは、市民として当然だと考えている。"
    ],
    "behaviors": {
      "social": [
        "税を滞納した者との公的な交流を避ける。"
      ]
    },
    "style": "税制について話すとき、宗教的な言い回しを使う。"
  }
}
```

ファイル名:

```text
<fragment_id>.agent.fragment.json
```

想定用途:

- 地域文化
- 宗派
- 階級
- 職業倫理
- 派閥
- 世代
- 種族
- 言葉遣い

## 10.4 resident.json

```json
{
  "schema_version": 1,
  "resident_id": "r_01...",
  "display_name": "ミナ・セイ",
  "baseline_file": "baseline.agent.json",
  "location_ids": ["loc_haitou_market"],
  "faction_ids": ["fac_tax_office"],
  "knowledge_item_ids": ["k_tax", "k_market_rule"],
  "fragment_ids": ["frag_haitou_dialect", "frag_tax_clerk"],
  "tags": ["役人", "市場", "中間管理職"],
  "created_from": {
    "kind": "population",
    "population_id": "pop_01..."
  },
  "created_at": "2026-06-19T10:00:00+09:00",
  "updated_at": "2026-06-19T10:00:00+09:00"
}
```

## 10.5 baseline.agent.json

TinyTroupeの標準形を保つ。

```json
{
  "type": "TinyPerson",
  "persona": {
    "name": "ミナ・セイ",
    "age": 34,
    "gender": "女性",
    "nationality": "灰灯市民",
    "residence": "灰灯市・旧市場区",
    "education": "市立記憶会計学院を卒業。",
    "occupation": {
      "title": "記憶税徴収官",
      "organization": "灰灯市記憶税庁",
      "description": "市場区の小規模商店を担当する。"
    },
    "long_term_goals": [
      "家族の滞納記録を密かに消す。",
      "徴収官として昇進し、制度を内側から変える。"
    ],
    "style": "平静で事務的。追い詰められると古い市場方言が出る。",
    "personality": {
      "traits": [
        "規則を重んじるが、家族のためには規則を曲げる。",
        "対立を避けるが、観察力が高い。",
        "善意を借りとして記憶する。"
      ],
      "big_five": {
        "openness": "Medium",
        "conscientiousness": "High",
        "extraversion": "Low",
        "agreeableness": "Medium",
        "neuroticism": "High"
      }
    },
    "preferences": {
      "interests": ["古い帳簿", "市場の噂"],
      "likes": ["正確な記録", "薄い紅茶"],
      "dislikes": ["公開処罰", "無計画な英雄行為"]
    },
    "beliefs": [
      "制度は壊すより、記録を書き換えるほうが早い。",
      "市場の噂は半分嘘だが、嘘の方向には意味がある。"
    ],
    "behaviors": {
      "routines": [
        "毎朝、前日の徴税記録を手で写し直す。"
      ]
    },
    "worldview": {
      "public_position": "記憶税は都市存続に必要。",
      "private_position": "税率は貧民に不公平。",
      "misconceptions": [
        "市長は税収の使途をすべて把握していると思っている。"
      ]
    },
    "secrets": [
      "弟の滞納記録を一度だけ改ざんした。"
    ],
    "resources": [
      "市場区の徴税台帳への閲覧権限"
    ]
  }
}
```

TinyTroupeが任意Persona項目を許容する前提で、創作用項目を`persona`内へ置く。実際の`v0.7.0`ロード試験を必須とする。

## 10.6 PopulationDefinition

```json
{
  "schema_version": 1,
  "population_id": "pop_01...",
  "name": "旧市場区の住民",
  "context": "記憶を税として徴収する港湾都市・灰灯市の旧市場区。",
  "sampling_space_description": "年齢、職業、所得、家族構成、記憶税への態度、派閥、健康、犯罪歴、宗教、地域への愛着が異なる住民。各軸の肯定的・否定的・中間的な例を含める。現実世界の国や制度を勝手に混入しない。",
  "total_population_size": 12,
  "generate_count": 12,
  "enforce_usage_of_all_dimensions": true,
  "agent_particularities": "全員が旧市場区に生活上の具体的な利害を持つ。善良で協力的な人物だけに偏らせない。",
  "fragment_ids": ["frag_haitou_dialect"],
  "temperature": 1.0,
  "parallelize": true,
  "quality": {
    "enable_checks": true,
    "threshold": 5,
    "max_attempts": 3,
    "enable_regeneration": true
  }
}
```

## 10.7 Scenario

```json
{
  "schema_version": 1,
  "scenario_id": "s_01...",
  "name": "記憶税の倍増発表",
  "description": "旧市場区で臨時税率の発表直後に何が起きるかを見る。",
  "world": {
    "name": "旧市場区・朝市",
    "location_id": "loc_haitou_market",
    "scene_context": [
      "夜明け直後。市場は開店準備中。",
      "市庁舎の鐘が三回鳴り、臨時発表の合図となった。",
      "出口には徴税庁の検査官がいる。"
    ],
    "initial_datetime": "1897-04-03T06:00:00+09:00",
    "time_per_step": {
      "value": 10,
      "unit": "minutes"
    },
    "broadcast_if_no_target": true
  },
  "residents": [
    {
      "resident_id": "r_mina",
      "state_source": {
        "type": "baseline",
        "snapshot_id": null
      },
      "initial_goal": "混乱を抑えつつ、家族の露店を守る。"
    }
  ],
  "interaction_topology": {
    "mode": "open_room",
    "edges": []
  },
  "relationships": [
    {
      "from_resident_id": "r_mina",
      "to_resident_id": "r_toma",
      "description": "幼なじみだが、最近は徴税を巡って不仲。",
      "mutual": true,
      "reverse_description": "幼なじみ。役人になったミナを裏切り者だと思っている。"
    }
  ],
  "opening_events": [
    {
      "event_id": "e_announce",
      "type": "broadcast",
      "source": {
        "type": "world",
        "resident_id": null
      },
      "targets": {
        "type": "world",
        "resident_ids": []
      },
      "text": "本日より三か月間、記憶税を二倍とする。",
      "images": []
    }
  ],
  "interventions": [
    {
      "intervention_id": "i_guard_arrives",
      "name": "検査官の到着",
      "targets": {
        "type": "world",
        "resident_ids": []
      },
      "precondition": {
        "at_or_after_step": 3,
        "textual_condition": "市場の住民の少なくとも一人が、税率への反対を公然と表明した。"
      },
      "effect": {
        "type": "broadcast",
        "text": "武装した検査官が市場へ入り、反対者の名を尋ねている。",
        "images": []
      },
      "once": true
    }
  ],
  "run": {
    "steps": 8,
    "variants": 1,
    "parallelize_agents": true,
    "randomize_agents_order": true,
    "checkpoint_every_steps": 1,
    "generate_chronicle": true,
    "run_quality_audits": true
  },
  "extraction_profile": "worldbuilding_default",
  "created_at": "2026-06-19T10:00:00+09:00",
  "updated_at": "2026-06-19T10:00:00+09:00"
}
```

### time_per_step.unit

```text
minutes
hours
days
weeks
```

### 制限

- 住民数: 2〜20
- 推奨住民数: 3〜12
- steps: 1〜50
- variants: 1〜5
- イベント本文: 1〜10000文字
- 同一場面内のTinyPerson名: 重複不可

---

# 11. 住民生成仕様

## 11.1 実行フロー

```text
PopulationDefinitionを固定
  ↓
ジョブ用config.iniを作成
  ↓
control.reset()
  ↓
control.begin(cache_path=...)
  ↓
TinyPersonFactoryを直接生成
  ↓
generate_people()
  ↓
Fragmentを直接import
  ↓
行動品質設定
  ↓
各TinyPersonをsave_specification()
  ↓
Profiler.profile(plot=False)
  ↓
sampling planとprofileを保存
  ↓
control.checkpoint()
  ↓
control.end()
```

## 11.2 直接呼び出し

```python
import tinytroupe.control as control
from tinytroupe.factory import TinyPersonFactory
from tinytroupe.profiling import Profiler

control.reset()
control.begin(
    cache_path=str(job_dir / "tinytroupe.cache.json"),
    auto_checkpoint=False,
)

try:
    factory = TinyPersonFactory(
        sampling_space_description=definition.sampling_space_description,
        total_population_size=definition.total_population_size,
        enforce_usage_of_all_dimensions=definition.enforce_usage_of_all_dimensions,
        context=definition.context,
    )

    def post_process(person):
        for fragment_path in fragment_paths:
            person.import_fragment(str(fragment_path))

        person.action_generator.enable_quality_checks = (
            definition.quality.enable_checks
        )
        person.action_generator.quality_threshold = (
            definition.quality.threshold
        )
        person.action_generator.max_attempts = (
            definition.quality.max_attempts
        )
        person.action_generator.enable_regeneration = (
            definition.quality.enable_regeneration
        )

    people = factory.generate_people(
        number_of_people=definition.generate_count,
        agent_particularities=definition.agent_particularities,
        temperature=definition.temperature,
        attempts=10,
        post_processing_func=post_process,
        parallelize=definition.parallelize,
        verbose=False,
    )

    for person in people:
        person.save_specification(
            path=str(output_path_for(person)),
            include_mental_faculties=True,
            include_memory=False,
            include_mental_state=False,
        )

    profiler = Profiler(
        attributes=[
            "age",
            "occupation.title",
            "nationality",
            "residence",
        ]
    )
    profile = profiler.profile(
        people,
        plot=False,
        advanced_analysis=True,
    )

    save_json(job_dir / "sampling_dimensions.json", factory.sampling_dimensions)
    save_json(job_dir / "sampling_plan.json", factory.sampling_plan)
    save_json(job_dir / "generated_minibios.json", factory.generated_minibios)
    save_profiler_result(profile, profiler, job_dir)

    control.checkpoint()
finally:
    control.end()
```

## 11.3 生成後の検査

最低限、次を機械検査する。

- 生成数が要求数と一致する
- 名前がすべて一意
- `type == "TinyPerson"`
- `persona.name`が空でない
- 年齢、職業、目標、性格、信念が存在する
- 全員が同じ職業、同じ価値観になっていない
- Persona JSONを`TinyPerson.load_specification()`で再ロードできる
- Fragment適用後の保存ファイルを再ロードできる

不足した住民だけを再生成する。既存の成功分を捨てない。

## 11.4 人口プロファイル表示

Profilerの戻り値と`analysis_results`内のDataFrameをJSONへ変換する。

Streamlit側では次を表示する。

- 年齢分布
- 職業分布
- 居住地
- 性格・興味の上位項目
- 信念の偏り
- 派閥の偏り
- 多様性警告
- 欠落している人口軸

---

# 12. シナリオ実行仕様

## 12.1 実行前スナップショット

開始ボタンを押した時点で次をrun/inputへコピーする。

- project.json
- scenario.json
- 選択住民の`resident.json`
- 選択住民のBaselineまたはState Snapshot
- 参照されるKnowledgeItem
- 住民別に生成した知識パック
- 実行用config.ini
- TinyTroupeバージョン
- StreamlitアプリのGit commit SHA。取得できなければ`unknown`
- canon_revision

全ファイルをパス順に並べ、パス名と内容からSHA-256を計算して`input_manifest.json`へ保存する。

## 12.2 知識パック生成

住民ごとに、閲覧可能なKnowledgeItemだけを一つのMarkdownへまとめる。

```markdown
# ミナ・セイが場面開始時に知っていること

## 確実な事実として知っていること

### 記憶税
市民は毎月、幸福な記憶を三分間分納める。

## 聞いたことがあるが、真偽が保証されない主張

### 市長の地下金庫
市長は徴収した記憶を私的に保管している、という噂がある。

## 注意
この文書はこの人物が知っていることを表す。
世界のすべてではなく、噂は事実とは限らない。
```

### 選択規則

1. `simulation_hypothesis`を除外
2. `author_only`を除外
3. `public`を追加
4. 住民のlocation、faction、resident IDに一致するものを追加
5. 重複を除去
6. `canon`と`diegetic_claim`を見出しで分ける
7. 住民に知られない正史は入れない

## 12.3 初期化順

```python
control.reset()
control.begin(
    cache_path=str(segment_cache_path),
    auto_checkpoint=False,
)

TinyPerson.communication_display = False
TinyWorld.communication_display = False

agents = load_agents_directly()
apply_agent_quality_settings(agents)
load_knowledge_packs_directly(agents)
world = TinyWorld(...)
configure_locations_context_goals()
configure_relationships()
configure_accessibility()
add_interventions_directly()
apply_opening_events_directly()
run_steps()
extract_results()
save_final_state()
control.checkpoint()
control.end()
```

`control.begin()`の`id`は指定しない。`v0.7.0`ではプロセス内一実行とし、子プロセス分離で識別する。

## 12.4 住民ロード

Baselineの場合:

```python
agent = TinyPerson.load_specification(str(agent_file))
```

State Snapshotの場合も同じメソッドを使い、メモリと精神状態を抑制しない。

```python
agent = TinyPerson.load_specification(
    str(snapshot_file),
    suppress_mental_faculties=False,
    suppress_memory=False,
    suppress_mental_state=False,
)
```

## 12.5 行動品質

各住民へ直接設定する。

```python
agent.action_generator.enable_quality_checks = True
agent.action_generator.quality_threshold = 5
agent.action_generator.max_attempts = 3
agent.action_generator.enable_regeneration = True
```

品質検査はAPI呼び出しを増やす。UIで無効化可能だが、創作用の標準値は有効とする。

## 12.6 知識読み込み

```python
agent.read_document_from_file(str(knowledge_pack_path))
```

知識パックが空なら呼ばない。

## 12.7 場面設定

```python
agent.move_to(
    location=scenario.world.name,
    context=scenario.world.scene_context,
)

if resident.initial_goal:
    agent.internalize_goal(resident.initial_goal)
```

## 12.8 TinyWorld生成

```python
from datetime import datetime

world = TinyWorld(
    name=scenario.world.name,
    agents=agents,
    initial_datetime=datetime.fromisoformat(
        scenario.world.initial_datetime
    ),
    interventions=[],
    broadcast_if_no_target=scenario.world.broadcast_if_no_target,
)
```

## 12.9 関係と会話可能範囲

関係はIDで管理し、実行時にTinyPerson名へ解決する。

```python
source.related_to(target, relationship.description)

if relationship.mutual:
    target.related_to(
        source,
        relationship.reverse_description
        or relationship.description,
    )
```

### interaction_topology.mode

#### open_room

```python
world.make_everyone_accessible()
```

#### explicit

シナリオのedgeだけを設定する。

```python
source.make_agent_accessible(
    target,
    relation_description=edge.description,
)
```

住民が`REACH_OUT`を行った場合、TinyWorld自身の処理で新たに会話可能になる。

## 12.10 Opening Event

Interventionより前、最初の`world.run()`より前に適用する。適用順はJSON配列順。

## 12.11 ステップ実行

```python
for step_number in range(start_step, scenario.run.steps + 1):
    check_cancel_request()

    runtime_state["step_being_run"] = step_number
    update_job(
        status="running",
        phase=f"step:{step_number}",
        progress_current=step_number - 1,
        progress_total=scenario.run.steps,
    )

    result = world.run(
        steps=1,
        timedelta_per_step=to_timedelta(
            scenario.world.time_per_step
        ),
        return_actions=True,
        randomize_agents_order=scenario.run.randomize_agents_order,
        parallelize=scenario.run.parallelize_agents,
    )

    actions = result[0]
    save_step(step_number, actions, world, runtime_state)
    control.checkpoint()

    update_job(
        progress_current=step_number,
        heartbeat_at=now_iso(),
    )
```

### ステップ欠落検出

parallel実行時、特定住民のAPI呼び出しが失敗してactionsに現れない場合がある。次を検出する。

```python
missing = set(agent.name for agent in agents) - set(actions.keys())
```

- 欠落があればステップへwarningを保存
- 自動で一人だけ再実行しない
- 最終状態を`completed_with_warnings`にする
- 観測所で欠落を明示する

## 12.12 ステップ保存

各ステップで保存する。

- `actions.json`: `world.run()`の戻り値
- `world_state.json`: `world.encode_complete_state()`
- `runtime_state.json`: 発火済みIntervention等
- `transcript.md`: `world.pretty_current_interactions(max_content_length=None)`
- `cost.json`: `world.get_cost_stats()`

---

# 13. イベントとIntervention

## 13.1 Event Effect型

| type | TinyTroupe直接呼び出し |
|---|---|
| `broadcast` | `world.broadcast(text, source=...)` |
| `context_change` | `world.broadcast_context_change([text])` |
| `shared_thought` | `world.broadcast_thought(text)` |
| `shared_goal` | `world.broadcast_internal_goal(text)` |
| `private_message` | `agent.listen(text, source=...)` |
| `private_thought` | `agent.think(text)` |
| `private_goal` | `agent.internalize_goal(text)` |
| `visual` | `agent.see(images=..., description=text, source=...)` |
| `move` | `agent.move_to(location, context=[text])` |

## 13.2 source解決

```text
world     -> TinyWorld instance
resident  -> 指定TinyPerson
narrator  -> None
```

## 13.3 target解決

```text
world      -> TinyWorld
residents  -> TinyPersonのリスト
resident   -> 単一TinyPerson
```

## 13.4 Opening Event適用関数

```python
def apply_event_effect(effect, world, agents_by_id, source):
    if effect.type == "broadcast":
        world.broadcast(effect.text, source=source)

    elif effect.type == "context_change":
        world.broadcast_context_change([effect.text])

    elif effect.type == "shared_thought":
        world.broadcast_thought(effect.text, source=source)

    elif effect.type == "shared_goal":
        world.broadcast_internal_goal(effect.text)

    elif effect.type == "private_message":
        for agent in resolve_residents(effect, agents_by_id):
            agent.listen(effect.text, source=source)

    elif effect.type == "private_thought":
        for agent in resolve_residents(effect, agents_by_id):
            agent.think(effect.text)

    elif effect.type == "private_goal":
        for agent in resolve_residents(effect, agents_by_id):
            agent.internalize_goal(effect.text)

    elif effect.type == "visual":
        for agent in resolve_residents(effect, agents_by_id):
            agent.see(
                images=effect.images,
                description=effect.text,
                source=source,
            )

    elif effect.type == "move":
        for agent in resolve_residents(effect, agents_by_id):
            agent.move_to(
                location=effect.location,
                context=[effect.text],
            )

    else:
        raise ValueError(f"Unsupported effect type: {effect.type}")
```

これはTinyTroupeの代替層ではなく、シナリオ型から公開メソッドを選ぶアプリ固有処理である。

## 13.5 Intervention生成

InterventionはTinyTroupe実体を直接作る。

```python
from tinytroupe.steering import Intervention

runtime_state = {
    "fired_intervention_ids": [],
    "step_being_run": 0,
}

for item in scenario.interventions:
    targets = resolve_intervention_targets(
        item.targets,
        world,
        agents_by_id,
    )

    intervention = Intervention(
        targets=targets,
        name=item.name,
    )

    def functional_precondition(
        _targets,
        item=item,
        runtime_state=runtime_state,
    ):
        if (
            item.once
            and item.intervention_id
            in runtime_state["fired_intervention_ids"]
        ):
            return False

        required_step = item.precondition.at_or_after_step
        if required_step is not None:
            if runtime_state["step_being_run"] < required_step:
                return False

        return True

    def effect(
        _targets,
        item=item,
        world=world,
        agents_by_id=agents_by_id,
        runtime_state=runtime_state,
    ):
        source = resolve_source(
            item.effect.source,
            world,
            agents_by_id,
        )
        apply_event_effect(
            item.effect,
            world,
            agents_by_id,
            source,
        )
        runtime_state["fired_intervention_ids"].append(
            item.intervention_id
        )

    intervention.set_functional_precondition(
        functional_precondition
    )

    if item.precondition.textual_condition:
        intervention.set_textual_precondition(
            item.precondition.textual_condition
        )

    intervention.set_effect(effect)
    world.add_intervention(intervention)
```

## 13.6 発火順

TinyWorldは各ステップで次の順に処理する。

1. 時刻を進める
2. Interventionを配列順に確認・適用
3. 住民が行動する

したがって、「ステップ3で事件が起こったあと住民が反応する」という挙動になる。

## 13.7 一度だけ発火

TinyTroupeのIntervention自体にはアプリが必要とする永続的な`once`管理を持たせず、`runtime_state["fired_intervention_ids"]`で管理する。チェックポイントへ必ず保存する。

## 13.8 Proposition閾値の扱い

`v0.7.0`では`set_propositional_precondition(..., threshold=...)`の閾値分岐を初版で使用しない。

使用する条件:

- `set_functional_precondition()`
- `set_textual_precondition()`
- 閾値なしの`Proposition.check()`による実行後監査

---

# 14. チェックポイント・再開・分岐

## 14.1 二種類のキャッシュを混同しない

### TinyTroupe control cache

- 同じ呼び出し列の再実行を省略するためのもの
- `segments/<n>/tinytroupe.cache.json`
- アプリの自由な分岐保存形式としては使わない

### アプリチェックポイント

- `world.encode_complete_state()`の結果
- `runtime_state`
- ステップ番号
- 分岐・再開の正本

## 14.2 チェックポイント時点

初版は毎ステップ保存する。`checkpoint_every_steps`は将来拡張用として保持するが、初版UIは1固定。

## 14.3 同じ場面の再開

最新チェックポイントから住民とTinyWorldを復元する。

### 復元順

1. `control.reset()`
2. 新しいsegment cacheで`control.begin()`
3. world_state内の全住民名で空の`TinyPerson`を先に生成
4. 全住民が登録されたあと`decode_complete_state()`を行う
5. `TinyWorld`を同名で生成
6. `world.decode_complete_state(world_state)`
7. ScenarioからInterventionを再生成
8. `runtime_state`を復元
9. 次ステップから実行

Interventionは`TinyWorld.encode_complete_state()`へ含まれないため、必ずScenarioから再生成する。

### 住民二段階復元

```python
agent_states = world_state["agents"]

agents = {
    state["name"]: TinyPerson(state["name"])
    for state in agent_states
}

for state in agent_states:
    agents[state["name"]].decode_complete_state(state)
```

その後にTinyWorldを生成する。

## 14.4 新しい場面への分岐

- 親runとcheckpointを指定
- 親checkpointの住民状態を二段階復元
- 新しいScenarioの選択住民だけを採用
- 新しい`TinyWorld`を作る
- `move_to()`で場所と文脈を変更
- 新しいInterventionを登録
- run_manifestへ親run IDと親stepを保存

```json
{
  "branch": {
    "parent_run_id": "run_...",
    "parent_step": 8
  }
}
```

## 14.5 Resident State Snapshot

最終状態から、住民ごとに直接保存する。

```python
agent.save_specification(
    path=str(snapshot_path),
    include_mental_faculties=True,
    include_memory=True,
    include_mental_state=True,
)
```

UIで「この状態を住民スナップショットとして保存」を押したときだけproject側へコピーする。

---

# 15. 観測・抽出・物語化

## 15.1 証拠の優先順位

```text
1. world_state / episodic memory
2. actions.json
3. transcript.md
4. ResultsReducerイベント
5. ResultsExtractor分析
6. TinyStory年代記
```

下へ行くほど解釈・再構成が増える。正史候補には必ず上位の証拠へ戻れる情報を付ける。

## 15.2 ResultsReducer

標準イベント行:

```json
{
  "step": 3,
  "timestamp": "1897-04-03T06:30:00+09:00",
  "focus_agent": "ミナ・セイ",
  "source": "トーマ・リク",
  "target": "ミナ・セイ",
  "kind": "stimulus",
  "event": "CONVERSATION",
  "content": "役人の言葉なんて信じられるか。"
}
```

登録対象:

```text
CONVERSATION
SOCIAL
VISUAL
THOUGHT
INTERNAL_GOAL
CONTEXT_CHANGE
TALK
REACH_OUT
SHOW
DONE
```

実装例:

```python
reducer = ResultsReducer()

def reduce_event(
    focus_agent,
    source_agent,
    target_agent,
    kind,
    event,
    content,
    timestamp,
):
    return {
        "focus_agent": focus_agent.name,
        "source": (
            source_agent.name
            if source_agent is not None
            else None
        ),
        "target": (
            target_agent.name
            if target_agent is not None
            else None
        ),
        "kind": kind,
        "event": event,
        "content": content,
        "timestamp": (
            timestamp.isoformat()
            if hasattr(timestamp, "isoformat")
            else timestamp
        ),
    }

for trigger in [
    "CONVERSATION",
    "SOCIAL",
    "VISUAL",
    "THOUGHT",
    "INTERNAL_GOAL",
    "CONTEXT_CHANGE",
    "TALK",
    "REACH_OUT",
    "SHOW",
    "DONE",
]:
    reducer.add_reduction_rule(trigger, reduce_event)
```

住民ごとの還元結果を統合し、重複する送信・受信記録は次のキーでまとめる。

```text
timestamp + source + target + event + content
```

## 15.3 World ResultsExtractor

```python
world_extractor = ResultsExtractor(
    extraction_objective=(
        "架空世界の住民相互作用から、作者が世界設定や"
        "物語構築に使える具体的な発見を抽出する。"
        "発言を世界の事実と決めつけず、観測、推測、"
        "未確認の主張を区別する。"
    ),
    situation=scenario.description,
    fields=[
        "everyday_life",
        "social_norms",
        "power_relations",
        "economic_practices",
        "institutional_loopholes",
        "conflicts_and_tensions",
        "rumors_and_information_distortion",
        "language_and_slang",
        "unexpected_consequences",
        "world_rule_contradictions",
        "plot_hooks",
        "canon_candidates",
    ],
    fields_hints={
        "everyday_life": "食事、移動、仕事、儀礼、支払い、待ち時間など。",
        "social_norms": "明示されない礼儀、禁忌、恥、義務。",
        "power_relations": "誰が誰に命令でき、誰が制度外の力を持つか。",
        "economic_practices": "価格、交換、抜け道、闇市場、労働。",
        "institutional_loopholes": "制度を住民がどう回避・悪用するか。",
        "conflicts_and_tensions": "利害、価値観、階級、世代、派閥の衝突。",
        "rumors_and_information_distortion": "情報が誰から誰へどう歪んだか。",
        "language_and_slang": "作中で再利用できる語彙や言い回し。",
        "unexpected_consequences": "作者の初期想定外の因果。",
        "world_rule_contradictions": "既存設定と衝突する可能性。断定しない。",
        "plot_hooks": "事件、秘密、選択、対立として発展できる種。",
        "canon_candidates": (
            "候補ごとにclaim、category、reason、"
            "evidence_speaker、evidence_excerpt、confidenceを含める。"
        ),
    },
)

world_result = world_extractor.extract_results_from_world(world)
world_extractor.save_as_json(
    str(final_dir / "world_extraction.json")
)
```

## 15.4 Resident ResultsExtractor

抽出フィールド:

```text
goal_progress
belief_changes
relationship_changes
secrets_exposed
new_fears
new_desires
important_decisions
likely_next_action
continuity_notes
```

全住民へ`extract_results_from_agents()`を実行し、`resident_extractions.json`へ保存する。

## 15.5 Proposition監査

実行後に次を監査する。

- 住民が配布されていない秘密を知ったように振る舞っていない
- 主要行動がPersonaと明白に矛盾していない
- 場面外の現実世界知識が不自然に混入していない
- 会話が過度に全員協力的になっていない

```python
audit = Proposition(
    claim=(
        "The agent does not demonstrate knowledge of hidden facts "
        "that were not available to them in the simulation."
    ),
    target=agent,
    first_n=10,
    last_n=100,
)

passed = audit.check()
```

保存項目:

- claim
- target
- passed
- justification
- confidence

Proposition結果もヒューリスティックであり、真理判定として扱わない。

## 15.6 TinyStory

年代記は任意生成とする。

```python
story = TinyStory(
    environment=world,
    purpose=(
        "シミュレーションで実際に観測された出来事だけを使い、"
        "作者が後から読み返せる場面年代記を作る。"
        "観測されていない設定を追加しない。"
    ),
    context=scenario.description,
    first_n=20,
    last_n=100,
    include_omission_info=True,
)

chronicle = story.start_story(
    requirements=(
        "会話全文の要約ではなく、転機、誤解、対立、"
        "決定、未解決点が分かる日本語の年代記にする。"
    ),
    number_of_words=800,
    include_plot_twist=False,
)
```

`chronicle.md`には先頭に次を付ける。

```markdown
> これはシミュレーション記録から生成した二次的な文章であり、
> 正史でも小説本文でもない。
```

---

# 16. 正史レビュー

## 16.1 Canon Candidate

```json
{
  "schema_version": 1,
  "candidate_id": "cc_01...",
  "project_id": "p_01...",
  "run_id": "run_01...",
  "source_step_ids": [3, 4],
  "category": "institutional_loophole",
  "title": "記憶税は代理納付できる",
  "claim": "市場では、家族の幸福な記憶を代理で納付する非公式慣行がある。",
  "reason": "複数住民が当然の手段として言及し、制度上の対立を生んだ。",
  "evidence": [
    {
      "speaker": "ミナ・セイ",
      "event": "TALK",
      "excerpt": "弟の分なら、私の夏の記憶を出せば済む。"
    }
  ],
  "confidence": "medium",
  "status": "pending",
  "created_at": "2026-06-19T10:00:00+09:00",
  "reviewed_at": null,
  "review_notes": null
}
```

## 16.2 status

```text
pending
held
accepted
rejected
merged
```

## 16.3 採用フロー

```text
候補を開く
  ↓
元発言・ステップ・住民を確認
  ↓
作者が文面を編集
  ↓
truth_statusとvisibilityを指定
  ↓
新規KnowledgeItemまたは既存項目へ統合
  ↓
canon_revisionを+1
  ↓
candidate.statusをacceptedまたはmergedへ
```

## 16.4 自動採用禁止

次の操作は実装しない。

- 一括自動採用
- confidenceがhighなら自動採用
- 複数variantで一致したら自動採用
- TinyStory本文から自動採用

## 16.5 複数variant比較

同じScenarioの複数runを並べ、次を表示する。

- 各runで共通した候補
- 一回だけ現れた候補
- 反対方向の候補
- 欠落ステップや警告の有無
- 使用モデルとinput hash

共通性は「もっともらしさ」の参考であり、正史性の証明ではない。

---

# 17. Streamlit UI仕様

## 17.1 ナビゲーション

`st.navigation()`と`st.Page()`を使用する。

```python
pages = {
    "World": [
        st.Page("ui/dashboard.py", title="Dashboard"),
        st.Page("ui/world_bible.py", title="World Bible"),
        st.Page("ui/residents.py", title="Residents"),
    ],
    "Simulation": [
        st.Page("ui/scenarios.py", title="Scenario Lab"),
        st.Page("ui/run_console.py", title="Run Console"),
    ],
    "Analysis": [
        st.Page("ui/observatory.py", title="Observatory"),
        st.Page("ui/canon_review.py", title="Canon Review"),
    ],
    "System": [
        st.Page("ui/settings.py", title="Settings"),
    ],
}

page = st.navigation(pages, position="sidebar")
page.run()
```

## 17.2 共通サイドバー

常時表示:

- Project選択
- 新規Project
- canon_revision
- 住民数
- Scenario数
- 実行中ジョブ数
- モデル名
- APIキー存在チェック。値は表示しない
- Project ZIP出力

## 17.3 Session State

保持してよいもの:

```text
active_project_id
active_resident_id
active_scenario_id
active_run_id
draft_filter
selected_tab
```

保持しないもの:

```text
TinyPerson
TinyWorld
TinyPersonFactory
Intervention
ResultsExtractor
大量のrun transcript
API key
```

## 17.4 フォーム原則

編集画面は`st.form()`を使い、入力のたびにファイルへ書かない。

ボタン:

- Save
- Save as copy
- Revert
- Delete
- Validate

未保存変更はSession State内のdraftだけに保持し、ページ移動時に警告する。

---

## 17.5 Dashboard

### 目的

プロジェクトの現在状態と次の作業を一画面で把握する。

### レイアウト

```text
┌─────────────────────────────────────────────────────┐
│ Project title / premise / canon revision             │
├────────────┬────────────┬────────────┬──────────────┤
│ Knowledge  │ Residents  │ Scenarios  │ Running jobs │
├────────────┴────────────┴────────────┴──────────────┤
│ Recent runs                                         │
│ status | scenario | residents | steps | warnings    │
├─────────────────────────────────────────────────────┤
│ Pending canon candidates                            │
├─────────────────────────────────────────────────────┤
│ Quick actions                                       │
│ Add knowledge | Generate residents | New scenario   │
└─────────────────────────────────────────────────────┘
```

### 指標

- 正史項目数
- 劇中の主張数
- 住民数
- スナップショット数
- Scenario数
- pending候補数
- 直近runのトークン数
- failed job

---

## 17.6 World Bible

### タブ

1. Canon
2. Diegetic Claims
3. Locations
4. Factions
5. Timeline
6. Knowledge Distribution

### 左ペイン

- 検索
- kindフィルタ
- tagフィルタ
- visibilityフィルタ
- 項目一覧

### 右ペイン

- title
- truth_status
- knowledge_kind
- content
- visibility
- location/faction/resident選択
- author_notes
- provenance
- revision history
- Save

### Knowledge Distributionタブ

行を住民、列をKnowledgeItemとして表示する。大規模時はフィルタ必須。

表示:

- Known canon
- Heard claim
- Hidden
- Author only

ここで「全員が秘密を知っている」設定事故を発見する。

---

## 17.7 Residents

### タブ

1. Resident Library
2. Population Generator
3. Fragments
4. Relationships
5. State Snapshots

### Resident Library

一覧列:

```text
Name
Age
Occupation
Location
Faction
Source
Snapshots
Last updated
```

選択後の編集タブ:

- Identity
- Goals and fears
- Personality
- Beliefs
- Secrets and misconceptions
- Behavior and routines
- Speech style
- Resources
- Knowledge access
- Raw JSON

Raw JSON保存時は構文検査とTinyPerson実ロード検査を行う。

### Population Generator

上部:

- Name
- Context
- Generate count
- Total population size
- Parallelize
- Quality controls

中央:

- サンプリング軸の`st.data_editor`
- Population description
- Agent particularities
- 共通Fragment

下部:

- Initialize / Generate
- Job status
- Sampling dimensions
- Sampling plan
- Generated minibios
- Profiler結果
- Keep / Delete selected residents

### Fragments

- Fragment一覧
- Persona項目のフォーム編集
- Raw JSON
- 選択住民へ適用
- 適用前プレビュー
- 適用後にBaselineを新revisionとして保存

### Relationships

`st.data_editor`列:

```text
From
To
Description
Mutual
Reverse description
```

関係はプロジェクト共通の初期関係として保存し、Scenarioで上書き可能。

### State Snapshots

- run
- step
- resident
- timestamp
- memory included
- mental state included
- Use in scenario
- Delete

---

## 17.8 Scenario Lab

### 画面構成

```text
┌─────────────────────────────────────────────────────┐
│ Scenario name / description                         │
├───────────────────────┬─────────────────────────────┤
│ Scene                 │ Residents                   │
│ location              │ selected state source       │
│ datetime              │ initial goal                │
│ time per step         │ knowledge summary           │
│ context               │                             │
├───────────────────────┴─────────────────────────────┤
│ Interaction topology / relationships                │
├─────────────────────────────────────────────────────┤
│ Opening events                                      │
├─────────────────────────────────────────────────────┤
│ Interventions                                       │
├─────────────────────────────────────────────────────┤
│ Run settings / validation / launch                  │
└─────────────────────────────────────────────────────┘
```

### Scene

- World name
- Location
- Initial datetime
- Time value
- Unit
- Context list
- Broadcast if no target

### Residents

`st.data_editor`:

```text
Include
Resident
State source
Snapshot
Initial goal
Known item count
```

### Topology

- Open room
- Explicit edges

Explicit時は有向edgeを編集する。

### Opening Events

列:

```text
Order
Type
Source
Targets
Text
Images
```

### Interventions

列:

```text
Order
Name
At or after step
Textual condition
Target
Effect type
Effect text
Once
```

### Validation panel

Runボタンの前に次を表示する。

- Error
- Warning
- Estimated model callsの粗い目安
- Selected residents
- Knowledge pack sizes
- Duplicate TinyPerson names
- Missing files
- Branch source availability
- API key availability

### Launch

- Run once
- Run variants
- Save only
- Duplicate scenario

---

## 17.9 Run Console

### 自動更新

`@st.fragment(run_every="2s")`を使用する。

```python
@st.fragment(run_every="2s")
def render_job_monitor(job_id):
    job = get_job(job_id)
    render_status(job)
    render_latest_step(job)
    render_log_tail(job)
```

`parallel=False`を使用する。UI側から共有データを書き換えない。

### 表示

- status
- phase
- progress
- current datetime
- current step
- residents responded / missing
- token counts
- model calls
- cache hits
- warning count
- heartbeat age
- worker log tail
- latest transcript
- Cancel
- Force stop

### Cancel

通常Cancel:

1. `cancel.requested`を作る
2. statusを`cancel_requested`
3. workerがステップ境界で保存して終了
4. statusを`cancelled`

Force stop:

- PIDが対象jobのworkerであることを検証
- `SIGTERM`
- statusを`failed`ではなく`cancelled`
- 最終成功checkpointを保持

---

## 17.10 Observatory

### タブ

1. Timeline
2. Conversations
3. Resident Perspectives
4. Social Graph
5. Discoveries
6. Quality
7. Chronicle
8. Raw Artifacts

### Timeline

- step
- simulation time
- intervention
- source
- target
- event
- content
- warning

### Conversations

- speaker filter
- target filter
- event type
- full-text search
- surrounding context

### Resident Perspectives

住民ごとに表示:

- 受け取った情報
- 発言
- 目標変化
- 信念変化
- 関係変化
- 知らないはずの情報の監査
- final state snapshot作成

### Social Graph

初版はNetworkXを追加せず、表と簡易的な`st.graphviz_chart`を使う。

edge:

- TALK count
- REACH_OUT
- relationship description
- positive/negativeの自動断定はしない

### Discoveries

ResultsExtractorの固定フィールドを表示する。各項目に:

- Add as canon candidate
- Hold
- Dismiss
- Open evidence

### Quality

- Missing actions
- Proposition audits
- Persona quality settings
- Input hash
- TinyTroupe version
- model
- cache hit
- warnings

### Raw Artifacts

- actions.json
- world_state.json
- events.jsonl
- transcript.md
- extraction JSON
- chronicle.md
- Download run ZIP

---

## 17.11 Canon Review

### カード表示

```text
[Category] Candidate title
Claim
Reason
Confidence
Run / Scenario / Step
Evidence excerpts
Variants in which it appeared
```

操作:

- Accept as new KnowledgeItem
- Merge into existing KnowledgeItem
- Edit and accept
- Hold
- Reject

採用ダイアログ:

- title
- content
- truth_status
- kind
- visibility
- tags
- source provenance

採用後:

- canon_revision + 1
- candidate status更新
- KnowledgeItemにrun/candidate provenance
- Dashboard更新

---

## 17.12 Settings

### Application

- Data root
- Max concurrent jobs: default 2
- Hard resident limit: 20
- Hard step limit: 50
- Log retention
- Run retention

### TinyTroupe config

- API type
- Model
- Embedding model
- Timeout
- Max attempts
- API cache
- Parallel agent generation
- Parallel agent actions
- RAI flags
- Action quality settings

変更は新しいjobにだけ反映する。

### Diagnostics

- Python version
- TinyTroupe version
- Streamlit version
- Git available
- API key present
- TinyTroupe import test
- SQLite writable
- Project root writable

---

# 18. ジョブ管理

## 18.1 起動

```python
def launch_job(job_id, job_dir, repo_root, db_path):
    env = os.environ.copy()
    env["PYTHONPATH"] = str(repo_root)

    log_path = job_dir / "worker.log"
    log_file = open(log_path, "ab", buffering=0)

    process = subprocess.Popen(
        [
            sys.executable,
            "-m",
            "worldstudio.worker",
            "--job-id",
            job_id,
            "--db-path",
            str(db_path),
            "--job-dir",
            str(job_dir),
        ],
        cwd=str(job_dir),
        env=env,
        stdout=log_file,
        stderr=subprocess.STDOUT,
        start_new_session=True,
    )

    update_job(
        job_id,
        status="starting",
        pid=process.pid,
    )
```

## 18.2 worker CLI

```text
python -m worldstudio.worker \
  --job-id <id> \
  --db-path <absolute path> \
  --job-dir <absolute path>
```

`job_request.json.kind`を読み、次のどちらかを直接呼ぶ。

```python
if request.kind == "generate_population":
    generate_population(request, ...)
elif request.kind == "run_simulation":
    run_simulation(request, ...)
else:
    raise ValueError(...)
```

## 18.3 Heartbeat

workerは次の時点で`heartbeat_at`を更新する。

- 起動直後
- 人口一人生成ごと
- シミュレーション各step後
- extractionの各段階後
- 終了直前

UIはheartbeatが5分以上更新されずPIDも存在しない場合、`failed`へ修正する。

## 18.4 同時実行

- 初期値: 2 jobs
- 実行中が上限なら新規jobを`queued`へ置く
- Streamlit側が次の画面再実行時にqueuedを起動する
- 外部常駐schedulerは作らない
- 一つのrunのvariantsは別jobとして作る

## 18.5 状態遷移

```text
queued
  -> starting
  -> running
  -> extracting
  -> completed

running
  -> cancel_requested
  -> cancelled

starting/running/extracting
  -> failed

extracting
  -> completed_with_warnings
```

不正な遷移は例外にする。

---

# 19. エラー処理と運用

## 19.1 エラー分類

| 種類 | 例 | 処理 |
|---|---|---|
| InputError | JSON不正、住民重複 | 起動前に停止 |
| MissingAssetError | SnapshotやKnowledgeItemなし | 起動前に停止 |
| TinyTroupeLoadError | Personaロード不可 | failed |
| ProviderError | API失敗、rate limit | failedまたはwarning |
| PartialStepError | 一部住民のaction欠落 | 続行しwarning |
| ExtractionError | ResultsExtractor失敗 | run本体を保持しwarning |
| ChronicleError | TinyStory失敗 | run本体を保持しwarning |
| PersistenceError | checkpoint書込失敗 | 即failed |
| Cancellation | cancel.requested | checkpoint後cancelled |

## 19.2 原則

- シミュレーション本体が成功し、抽出だけ失敗した場合はrunを失敗扱いにしない
- checkpoint保存失敗は続行しない
- tracebackはworker.logへ保存
- UIにはエラー型、要約、ログ末尾を表示
- APIキーやAuthorization headerをログへ出さない
- 失敗runも入力スナップショットを削除しない

## 19.3 再試行

自動再試行:

- Provider SDKとTinyTroupe設定内のMAX_ATTEMPTSに任せる
- アプリ独自のステップ再試行はしない
- extractionだけはUIから再実行可能
- 失敗jobの「Resume from latest checkpoint」を提供する

## 19.4 ログ

形式:

```text
timestamp level job_id phase message
```

個人情報や秘密を扱う架空設定もログへ含まれるため、ログはプロジェクト成果物として扱う。

---

# 20. セキュリティとデータ保護

## 20.1 配置

初版はローカルまたは信頼されたネットワーク内だけで動かす。インターネットへ直接公開しない。

## 20.2 パストラバーサル対策

- IDは英数字と`_`、`-`だけ
- ユーザー入力をそのままパスへ連結しない
- `resolve()`後にproject root配下であることを検証
- ZIP展開機能を初版に含めない

## 20.3 プロセス停止

PID再利用事故を避ける。

- SQLiteのPIDだけでkillしない
- `/proc/<pid>/cmdline`が利用可能ならjob IDを確認
- 確認できない環境ではForce stop前に警告
- 通常Cancelを優先

## 20.4 APIキャッシュ

`CACHE_API_CALLS=True`ではプロンプトと応答がローカルファイルへ残る。SettingsとRun開始画面に明示する。

Project ZIPの標準出力から次を除外する。

- API call cache
- `.env`
- secrets
- worker PID情報

Run ZIPではAPI cacheを含めるか選択させ、標準は除外。

## 20.5 内容上の注意

- 実在人物を本人同意なく精密に模倣する用途を標準UIで促さない
- 現実の民族、病気、政治集団を扱う場合、出力を実証データと見なさない
- 暴力・差別・性的内容を含む創作ではプロバイダのcontent filterを維持する
- TinyTroupe出力は研究・シミュレーション結果であり、現実の人間予測ではない

---

# 21. テスト仕様

## 21.1 方針

TinyTroupeの代替スタブやフェイクは作らない。

テストを次へ分ける。

1. アプリ固有の純粋ロジック
2. 実TinyTroupeを使う非LLM統合テスト
3. 実APIを使うlive smoke test
4. Streamlit UI test

## 21.2 純粋ロジック

- Pydantic schema
- KnowledgeItem visibility
- 知識パック生成
- 正史候補採用
- パス検証
- atomic write
- SHA-256 input manifest
- SQLite state transition
- cancel file

## 21.3 非LLM統合テスト

実TinyTroupe `v0.7.0`を使用する。

### TinyPerson load/save

- サンプル`.agent.json`をロード
- `import_fragment()`
- `save_specification()`
- 再ロード
- Persona項目一致

### TinyWorld

- 2人を作成
- `TinyWorld`へ追加
- `make_everyone_accessible()`
- `broadcast()`を実行
- state encode/decode
- API呼び出しは行わない

### Intervention

- functional preconditionだけを使用
- effectで`broadcast_context_change()`
- 発火済みIDを確認

### ResultsReducer

- 手動で与えたstimulusを還元
- JSONL形式を確認

## 21.4 Live API smoke

環境変数`RUN_LIVE_API_TESTS=1`の場合だけ実行する。

- TinyPersonFactoryで2人生成
- 2人、1stepのTinyWorld
- ResultsExtractor 1回
- TinyStory 1回
- checkpoint作成
- token stats取得

CIの標準実行には含めない。

## 21.5 Streamlit

`streamlit.testing.v1.AppTest`を使い、最低限次を確認する。

- navigationが表示される
- Project作成
- KnowledgeItem保存
- Persona JSON保存
- Scenario validation
- job一覧表示
- completed run表示
- candidate採用

TinyTroupeオブジェクトはUIテストへ注入しない。

## 21.6 回帰テスト

TinyTroupeのversion変更時に必ず実行する。

- 全非LLM統合テスト
- Live smoke
- 既存fixture Personaのload/save差分
- world state restore
- Intervention順序
- ResultsExtractor JSON形
- Profiler戻り値
- control cacheの再実行

---

# 22. 実装順序

## Phase 0: Bootstrap

成果物:

- repository構成
- requirements
- config template
- SQLite初期化
- atomic IO
- Pydantic schema
- Streamlit navigation

完了条件:

- アプリ起動
- Diagnosticsが全項目を表示
- TinyTroupe `v0.7.0`をimport可能

## Phase 1: Project / World Bible

成果物:

- Project CRUD
- KnowledgeItem CRUD
- visibility検証
- canon_revision
- ZIP export
- World Bible UI

完了条件:

- 正史、劇中の主張、秘密を分けて保存
- 住民ごとの知識パックをプレビュー可能

## Phase 2: Residents / Fragments

成果物:

- Resident CRUD
- TinyPerson load/save検査
- Fragment CRUDと適用
- Relationship編集
- Snapshot一覧

完了条件:

- 作成したBaselineを実TinyTroupeで再ロード可能
- Fragment適用前後の差分を表示

## Phase 3: Population Generation

成果物:

- PopulationDefinition
- child worker
- TinyPersonFactory直接生成
- progress
- Profiler保存
- 生成住民の採用・削除

完了条件:

- 12人生成jobがUIを塞がない
- Sampling planとprofileを確認可能
- 失敗分だけ再生成可能

## Phase 4: Scenario / TinyWorld

成果物:

- Scenario editor
- opening events
- topology
- relationships
- Intervention生成
- step loop
- checkpoint
- cancel

完了条件:

- 3人、3stepを実行
- 進捗を2秒ごとに表示
- 各stepのworld stateを保存
- cancel後に最後のcheckpointが残る

## Phase 5: Observatory

成果物:

- ResultsReducer
- Timeline
- ResultsExtractor
- resident extraction
- Proposition audits
- TinyStory
- run ZIP

完了条件:

- raw evidenceから抽出結果へ移動可能
- extraction失敗時もraw runを閲覧可能
- chronicleが正史と明確に区別される

## Phase 6: Canon Review / Branch

成果物:

- candidate CRUD
- evidence link
- accept/merge/reject
- canon revision
- checkpoint branch
- State Snapshot保存

完了条件:

- 候補を作者操作だけで正史化
- 親run stepから新Scenarioを開始
- 継続住民が前場面の状態を保持

## Phase 7: Hardening

成果物:

- live smoke
- stale job recovery
- PID安全確認
- path security
- retention
- documentation

完了条件:

- 受け入れ条件をすべて満たす

---

# 23. 受け入れ条件

## 23.1 TinyTroupe直接利用

- [ ] `TinyTroupeAdapter`等が存在しない
- [ ] worker内でTinyPersonFactoryを直接生成している
- [ ] TinyPersonを`.agent.json`から直接ロードしている
- [ ] TinyWorldを直接生成している
- [ ] Interventionを直接生成している
- [ ] ResultsReducerとResultsExtractorを直接使用している
- [ ] TinyStoryを直接使用している
- [ ] control.begin/checkpoint/endを直接使用している
- [ ] TinyTroupeのスタブやフェイクが存在しない
- [ ] TinyTroupeをforkしていない

## 23.2 世界情報

- [ ] 正史と劇中の主張を別管理できる
- [ ] visibilityをpublic/location/faction/resident/author_onlyから選べる
- [ ] 住民別知識パックを確認できる
- [ ] author_onlyとsimulation_hypothesisが住民へ渡らない
- [ ] 噂に未確認表示が付く

## 23.3 住民

- [ ] BaselineがTinyTroupe形式
- [ ] Personaの創作用項目を保存可能
- [ ] Fragmentを直接適用可能
- [ ] 名前重複を起動前に検出
- [ ] State Snapshotを保存可能
- [ ] Snapshotから次の場面へ継続可能

## 23.4 人口生成

- [ ] TinyPersonFactoryのsampling dimensionsを保存
- [ ] sampling planを表示
- [ ] minibioを表示
- [ ] Profiler結果を表示
- [ ] 生成失敗が全体損失にならない
- [ ] 生成中もStreamlitが応答する

## 23.5 シミュレーション

- [ ] SceneをTinyWorld一つとして生成
- [ ] opening eventを順番どおり適用
- [ ] functionalとtextualのIntervention条件を併用
- [ ] onceイベントが一回だけ発火
- [ ] 各stepでcheckpoint保存
- [ ] missing actionを警告
- [ ] cancel可能
- [ ] input snapshotとhashを保存

## 23.6 分析

- [ ] Raw actionsを閲覧可能
- [ ] Transcriptを閲覧可能
- [ ] ResultsReducerイベントを検索可能
- [ ] World extractionを固定フィールドで表示
- [ ] Resident extractionを表示
- [ ] Proposition監査を表示
- [ ] Chronicleを二次生成物として表示
- [ ] 抽出失敗でもrun本体を保持

## 23.7 正史

- [ ] シミュレーション出力が自動正史化されない
- [ ] 候補にrunとevidenceが付く
- [ ] Accept、Merge、Hold、Rejectが動作
- [ ] 採用時だけcanon_revisionが増える
- [ ] 採用後も出典を追跡可能

## 23.8 UI

- [ ] 8ページのnavigationが動作
- [ ] run monitorだけが2秒ごとにfragment rerun
- [ ] TinyTroupeオブジェクトをsession_stateへ入れない
- [ ] DiagnosticsでversionとAPI key有無を確認可能
- [ ] ProjectとRunをZIP出力可能

---

# 24. 既知の制約

## 24.1 TinyTroupeは研究段階

API変更が多いため、直接利用方針と両立させるにはversion pinが必須である。アップグレード時はアプリのTinyTroupe呼び出し箇所を直接修正する。

## 24.2 LLM出力は再現性が完全ではない

同じ入力でも異なる結果が出る。input hash、モデル、設定、キャッシュ、時刻、住民仕様を保存して比較可能にする。

## 24.3 世界の真実を判定しない

住民の発言、Extractor、Proposition、Storyはいずれも世界の真実を自動決定しない。

## 24.4 大人数を一場面へ入れない

住民数の増加は次を増大させる。

- API呼び出し
- コンテキスト
- 会話の散漫さ
- 誰も反応しない可能性
- 分析量

都市は複数の場面と代表住民へ分割する。

## 24.5 control cacheは自由分岐用ではない

呼び出し列が変わる分岐は、アプリチェックポイントから新しいsegmentとして開始する。

## 24.6 Interventionは再構築が必要

TinyWorldのstate encodeにはInterventionが含まれないため、再開時にScenarioから作り直す。

## 24.7 semantic memoryの読み込みコスト

知識パック読込にはembedding処理が関わる。全正史を全員へ読ませず、住民別に小さく保つ。

## 24.8 並列stepの部分失敗

TinyWorldのparallel実行では、一部agent例外がログ化され、他agentが続行する場合がある。actions欠落検出を必須にする。

---

# 25. 参照資料

参照時点: 2026-06-19

- TinyTroupe repository  
  https://github.com/microsoft/TinyTroupe
- TinyTroupe tag `v0.7.0`  
  https://github.com/microsoft/TinyTroupe/releases/tag/v0.7.0
- TinyTroupe paper  
  https://arxiv.org/abs/2507.09788
- TinyTroupe `TinyWorld` source at `v0.7.0`  
  https://github.com/microsoft/TinyTroupe/blob/v0.7.0/tinytroupe/environment/tiny_world.py
- TinyTroupe `TinyPersonFactory` source at `v0.7.0`  
  https://github.com/microsoft/TinyTroupe/blob/v0.7.0/tinytroupe/factory/tiny_person_factory.py
- TinyTroupe `Intervention` source at `v0.7.0`  
  https://github.com/microsoft/TinyTroupe/blob/v0.7.0/tinytroupe/steering/intervention.py
- TinyTroupe `ResultsExtractor` source at `v0.7.0`  
  https://github.com/microsoft/TinyTroupe/blob/v0.7.0/tinytroupe/extraction/results_extractor.py
- TinyTroupe `TinyStory` source at `v0.7.0`  
  https://github.com/microsoft/TinyTroupe/blob/v0.7.0/tinytroupe/steering/tiny_story.py
- Streamlit `st.navigation`  
  https://docs.streamlit.io/develop/api-reference/navigation/st.navigation
- Streamlit `st.fragment`  
  https://docs.streamlit.io/develop/api-reference/execution-flow/st.fragment
- Streamlit 1.58.0  
  https://pypi.org/project/streamlit/1.58.0/

---

# 付録A: 最小実行シーケンス

```python
import json
from datetime import datetime, timedelta
from pathlib import Path

import tinytroupe.control as control
from tinytroupe.agent import TinyPerson
from tinytroupe.environment import TinyWorld
from tinytroupe.steering import Intervention
from tinytroupe.extraction import ResultsExtractor, ResultsReducer

run_dir = Path("data/projects/p/runs/run_1")

control.reset()
control.begin(
    cache_path=str(
        run_dir / "segments/001/tinytroupe.cache.json"
    ),
    auto_checkpoint=False,
)

TinyPerson.communication_display = False
TinyWorld.communication_display = False

try:
    mina = TinyPerson.load_specification(
        str(run_dir / "input/residents/mina.agent.json")
    )
    toma = TinyPerson.load_specification(
        str(run_dir / "input/residents/toma.agent.json")
    )

    for agent in [mina, toma]:
        agent.action_generator.enable_quality_checks = True
        agent.action_generator.quality_threshold = 5
        agent.action_generator.max_attempts = 3
        agent.action_generator.enable_regeneration = True

    mina.read_document_from_file(
        str(run_dir / "input/knowledge_packs/mina.md")
    )
    toma.read_document_from_file(
        str(run_dir / "input/knowledge_packs/toma.md")
    )

    world = TinyWorld(
        name="旧市場区・朝市",
        agents=[mina, toma],
        initial_datetime=datetime.fromisoformat(
            "1897-04-03T06:00:00+09:00"
        ),
        broadcast_if_no_target=True,
    )
    world.make_everyone_accessible()

    mina.related_to(
        toma,
        "幼なじみだが、記憶税を巡って不仲。",
    )
    toma.related_to(
        mina,
        "幼なじみ。役人になったミナへ怒っている。",
    )

    mina.move_to(
        "旧市場区・朝市",
        context=["夜明け直後。市場は開店準備中。"],
    )
    toma.move_to(
        "旧市場区・朝市",
        context=["夜明け直後。市場は開店準備中。"],
    )

    world.broadcast(
        "本日より三か月間、記憶税を二倍とする。",
        source=world,
    )

    runtime = {
        "step_being_run": 0,
        "fired_intervention_ids": [],
    }

    intervention = Intervention(
        targets=world,
        name="検査官の到着",
    )

    intervention.set_functional_precondition(
        lambda _target: (
            runtime["step_being_run"] >= 3
            and "guard_arrives"
            not in runtime["fired_intervention_ids"]
        )
    )

    intervention.set_textual_precondition(
        "少なくとも一人が記憶税への反対を公然と表明した。"
    )

    def guard_arrives(_target):
        world.broadcast(
            "武装した検査官が市場へ入り、反対者の名を尋ねている。",
            source=world,
        )
        runtime["fired_intervention_ids"].append(
            "guard_arrives"
        )

    intervention.set_effect(guard_arrives)
    world.add_intervention(intervention)

    for step in range(1, 9):
        runtime["step_being_run"] = step

        actions = world.run(
            steps=1,
            timedelta_per_step=timedelta(minutes=10),
            return_actions=True,
            randomize_agents_order=True,
            parallelize=True,
        )[0]

        step_dir = run_dir / "steps" / f"{step:04d}"
        step_dir.mkdir(parents=True, exist_ok=True)

        with open(
            step_dir / "actions.json",
            "w",
            encoding="utf-8",
        ) as file:
            json.dump(
                actions,
                file,
                ensure_ascii=False,
                indent=2,
            )

        with open(
            step_dir / "world_state.json",
            "w",
            encoding="utf-8",
        ) as file:
            json.dump(
                world.encode_complete_state(),
                file,
                ensure_ascii=False,
                indent=2,
            )

        with open(
            step_dir / "transcript.md",
            "w",
            encoding="utf-8",
        ) as file:
            file.write(
                world.pretty_current_interactions(
                    max_content_length=None
                )
            )

        control.checkpoint()

    extractor = ResultsExtractor(
        extraction_objective=(
            "世界設定に使える生活、制度、対立、噂、"
            "言葉、物語の種を、事実と推測を区別して抽出する。"
        ),
        fields=[
            "everyday_life",
            "social_norms",
            "power_relations",
            "institutional_loopholes",
            "conflicts_and_tensions",
            "rumors_and_information_distortion",
            "language_and_slang",
            "plot_hooks",
            "canon_candidates",
        ],
    )

    result = extractor.extract_results_from_world(world)
    extractor.save_as_json(
        str(run_dir / "final/world_extraction.json")
    )

finally:
    control.end()
```

---

# 付録B: 開発中の判断基準

機能追加を検討するときは、次の順で判断する。

1. その機能は住民同士の相互作用を豊かにするか
2. 作者が正史と仮説を区別しやすくなるか
3. TinyTroupeの既存機能を直接使えるか
4. 実行結果から元証拠へ戻れるか
5. Streamlitの再実行で状態事故を起こさないか
6. プロセスとファイルを増やす価値があるか
7. 自動化しすぎて作者の判断を奪わないか

この順序で価値が認められない機能は初版へ入れない。
