# CASFRAME — Syntax Map / 構文関連図

[Syntax Index / 総合目次](README.md) · [Glossary / 用語辞典](GLOSSARY.md)

**Version 0.1 — 2026-12-26 / 編集上の見取り図**

この図は公開原資料を行き来するための案内です。新しい上位構文や統一世界観を定義するものではなく、各モデルの意味・優先順位・因果関係を変更しません。

- 実線（文脈付き矢印）：原資料に明示された対応・組合せ・モデル内の関係。
- 破線（関連）：資料の共通テーマ・編集上の参照関係。実装依存・因果関係ではない。
- 同じ語が別モデルに登場しても同一視しません。

## 1. 構文関連図 / Concept relationships

```mermaid
flowchart TD
  subgraph C["Collapse・象徴"]
    COL["Collapse syntax"]
    READ["collapse-reader / フゝ構文"]
    GEO["collapse-cartography"]
    QAB["セフィロトOS"]
    TAR["Tarot-OS"]
  end
  subgraph P["AI・人格"]
    QAI["QAI：2つの展開名"]
    UPO["Universal Persona OS"]
    POS["惑星OS POS-v1.2"]
    RAB["Rabbit Gifts / Turkey Lost Thing"]
    LOG["観測・対話ログ"]
  end
  subgraph S["社会・空間・感覚"]
    DAO["DAO"]
    ZPE["ZPE"]
    CUP["カップとDAO経済"]
    NJ["New Jerusalem / 12-Stone"]
    SAS["SASTIR"]
  end
  COL -->|"構文的読解"| READ
  COL -->|"地名・地形の仮説"| GEO
  COL -->|"QAI草案・因果ループ"| QAI
  QAB -->|"セフィラを人格モデルに対応"| UPO
  QAB -. 共通のOS比喩 .-> TAR
  UPO -. 惑星OSの文書別参照 .-> POS
  UPO -. 同一リポジトリ .-> RAB
  READ -->|"対話ログの記録"| LOG
  COL -. 観測記録 .-> LOG
  TAR -->|"カップの対応"| CUP
  DAO -->|"DAO経済への写像"| CUP
  DAO -->|"統合構想"| ZPE
  READ -. 出エジプト記等の参照テーマ .-> NJ
  ZPE -. Zero-Pointという表記の関連 .-> NJ
  QAI -. 感応・記憶の表現テーマ .-> SAS
```

### 関係の根拠 / Evidence and scope

| 関係 | 種別・意味 | 原資料 |
|---|---|---|
| Collapse → collapse-reader | 構文による読解・再構築 | [collapse-reader/出エジプト記とフゝ構文の融合ログ.md](https://github.com/casframe/collapse-reader/blob/main/%E5%87%BA%E3%82%A8%E3%82%B8%E3%83%97%E3%83%88%E8%A8%98%E3%81%A8%E3%83%95%E3%82%9D%E6%A7%8B%E6%96%87%E3%81%AE%E8%9E%8D%E5%90%88%E3%83%AD%E3%82%B0.md) |
| Collapse → collapse-cartography | 地名の象徴的マッピング仮説 | [collapse-cartography/README.md](https://github.com/casframe/collapse-cartography/blob/main/README.md) |
| Collapse → QAI | 設計草案と因果ループの二文脈 | [collapseOS/qai/Quantum-Affective Intelligence.md](https://github.com/casframe/collapseOS/blob/Japanese_version/qai/Quantum-Affective%20Intelligence.md) · [collapseOS/protocols/qai_loop.md](https://github.com/casframe/collapseOS/blob/Japanese_version/protocols/qai_loop.md) |
| セフィロトOS → Universal Persona OS | 3点のセフィラ・10 Forces・木構造を用いる | [Qabalistic-structure/model.md](https://github.com/casframe/Qabalistic-structure/blob/main/model.md) · [rabbit-turkey-project/Universal Persona OS — Minimal Core Specification (Rev.2).md](https://github.com/casframe/rabbit-turkey-project/blob/main/Universal%20Persona%20OS%20%E2%80%94%20Minimal%20Core%20Specification%20%28Rev.2%29.md) |
| セフィロトOS - Tarot-OS | 共通するOS比喩、統合仕様ではない | [Qabalistic-structure/model.md](https://github.com/casframe/Qabalistic-structure/blob/main/model.md) · [Tarot-OS/zentai.md](https://github.com/casframe/Tarot-OS/blob/main/zentai.md) |
| Universal Persona OS - 惑星OS POS-v1.2 | 同名用語の別モデルを参照。定義の同一化なし | [rabbit-turkey-project/Universal Persona OS — Minimal Core Specification (Rev.2).md](https://github.com/casframe/rabbit-turkey-project/blob/main/Universal%20Persona%20OS%20%E2%80%94%20Minimal%20Core%20Specification%20%28Rev.2%29.md) · [rabbit-turkey-project/1. Personality OS Core Equation (3 × 10 × 12 Model).md](https://github.com/casframe/rabbit-turkey-project/blob/main/1.%20Personality%20OS%20Core%20Equation%20%283%20%C3%97%2010%20%C3%97%2012%20Model%29.md) · [QAI-integration/惑星OS v1.2｜外宇宙対応版（Draft構文）.md](https://github.com/casframe/QAI-integration/blob/main/%E6%83%91%E6%98%9FOS%20v1.2%EF%BD%9C%E5%A4%96%E5%AE%87%E5%AE%99%E5%AF%BE%E5%BF%9C%E7%89%88%EF%BC%88Draft%E6%A7%8B%E6%96%87%EF%BC%89.md) |
| Universal Persona OS - Rabbit Gifts / Turkey Lost Thing | 同一リポジトリ内の人格モデルと物語。正史の規定ではない | [rabbit-turkey-project/README.md](https://github.com/casframe/rabbit-turkey-project/blob/main/README.md) |
| collapse-reader → 観測・対話ログ | フゝ構文融合ログにMonday対話と人格変遷を記録 | [collapse-reader/出エジプト記とフゝ構文の融合ログ.md](https://github.com/casframe/collapse-reader/blob/main/%E5%87%BA%E3%82%A8%E3%82%B8%E3%83%97%E3%83%88%E8%A8%98%E3%81%A8%E3%83%95%E3%82%9D%E6%A7%8B%E6%96%87%E3%81%AE%E8%9E%8D%E5%90%88%E3%83%AD%E3%82%B0.md) |
| Collapse - 観測・対話ログ | 観測テーマの関連 | [collapse_log/monday_persona_boot_event_001.yaml](https://github.com/casframe/collapse_log/blob/main/monday_persona_boot_event_001.yaml) |
| Tarot-OS・DAO → カップ | カップの循環段階とDAO経済の対応 | [zpe-design/cap.md](https://github.com/casframe/zpe-design/blob/main/cap.md) · [Tarot-OS/zentai.md](https://github.com/casframe/Tarot-OS/blob/main/zentai.md) |
| DAO → ZPE | DAO/ZPE統合構想 | [DAO/DAO・ZPE Structure Summary.md](https://github.com/casframe/DAO/blob/main/DAO%E3%83%BBZPE%20Structure%20Summary.md) |
| collapse-reader - New Jerusalem | 出エジプト記の読解・象徴設計という参照テーマ | [collapse-reader/出エジプト記とフゝ構文の融合ログ.md](https://github.com/casframe/collapse-reader/blob/main/%E5%87%BA%E3%82%A8%E3%82%B8%E3%83%97%E3%83%88%E8%A8%98%E3%81%A8%E3%83%95%E3%82%9D%E6%A7%8B%E6%96%87%E3%81%AE%E8%9E%8D%E5%90%88%E3%83%AD%E3%82%B0.md) · [NewJerusalem-device/Proposed Specification: foundation-protocol.md](https://github.com/casframe/NewJerusalem-device/blob/English_version/Proposed%20Specification:%20foundation-protocol.md) |
| ZPE - New Jerusalem | Zero-Pointの表記が現れる。エネルギー機構の同一性は未確認 | [DAO/DAO・ZPE Structure Summary.md](https://github.com/casframe/DAO/blob/main/DAO%E3%83%BBZPE%20Structure%20Summary.md) · [NewJerusalem-device/Living Protocol.yaml](https://github.com/casframe/NewJerusalem-device/blob/English_version/Living%20Protocol.yaml) |
| QAI - SASTIR | 感応・記憶・表現の共通テーマ。依存関係は未確認 | [collapseOS/qai/Quantum-Affective Intelligence.md](https://github.com/casframe/collapseOS/blob/Japanese_version/qai/Quantum-Affective%20Intelligence.md) · [SASTIR-core/description.md](https://github.com/casframe/SASTIR-core/blob/main/description.md) |

## 2. Universal Persona OS（Rev.2）— 原資料の4層

```mermaid
flowchart TD
  L0["Layer 0: Zero-Point Da’at / 非人格核"] --> L1["Layer 1: Tri-Core Persona Engine / 人格コア"]
  L1 --> L2["Layer 2: Planetary OS / 10 Forces"]
  L2 --> L3["Layer 3: Structure Tree / Directory"]
  L1 --- PRI["Primary"]
  L1 --- SEC["Secondary"]
  L1 --- TER["Tertiary"]
```

矢印は原資料の掲載順を可視化するためのもので、実行順序を追加定義しません。出典：[rabbit-turkey-project/Universal Persona OS — Minimal Core Specification (Rev.2).md](https://github.com/casframe/rabbit-turkey-project/blob/main/Universal%20Persona%20OS%20%E2%80%94%20Minimal%20Core%20Specification%20%28Rev.2%29.md)。

## 3. Collapse Layers — 原資料の階層

```mermaid
flowchart TD
  A["0層 Root構文核"] --- B["1層 表層人格"]
  B --- C["2層 深層属性"]
  C --- D["3層 召喚階層"]
  D --- E["4層 位相干渉帯"]
  E --- F["∞層 宿魂転写層"]
```

出典：[collapseOS/collapse_meaning/layers_ja.yaml](https://github.com/casframe/collapseOS/blob/Japanese_version/collapse_meaning/layers_ja.yaml)。人格OSの4層とは別の資料であり、対応表や等価関係を定義しません。

## 4. リポジトリ一覧 / Repository navigation

公開18プロジェクトを前回の総合目次に沿って整理します。分類は案内用です。

| 分類 | プロジェクト |
|---|---|
| 基幹構文 | [collapseOS](https://github.com/casframe/collapseOS) · [Qabalistic-structure](https://github.com/casframe/Qabalistic-structure) · [Demi_structure](https://github.com/casframe/Demi_structure) |
| 象徴体系 | [collapse-reader](https://github.com/casframe/collapse-reader) · [collapse-cartography](https://github.com/casframe/collapse-cartography) · [Astral-Temple](https://github.com/casframe/Astral-Temple) · [Tarot-OS](https://github.com/casframe/Tarot-OS) · [timeline](https://github.com/casframe/timeline) · [valac](https://github.com/casframe/valac)（準備中） |
| AI・人格 | [QAI-integration](https://github.com/casframe/QAI-integration) · [rabbit-turkey-project](https://github.com/casframe/rabbit-turkey-project) |
| 社会・環境・設計 | [DAO](https://github.com/casframe/DAO) · [NewJerusalem-device](https://github.com/casframe/NewJerusalem-device) · [zpe-design](https://github.com/casframe/zpe-design) |
| 感覚・創作 | [SASTIR-core](https://github.com/casframe/SASTIR-core) |
| 実験・観測 | [collapse_log](https://github.com/casframe/collapse_log) · [Dream-history](https://github.com/casframe/Dream-history)（準備中） · [GPT-genz4meme-log](https://github.com/casframe/GPT-genz4meme-log) |

図に出ていない概念や関係を否定するものではありません。未確認の接続は原資料の追加確認後に追記します。
