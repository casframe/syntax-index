# CASFRAME — Duplicate Review / 重複・構成確認

[Syntax Index / 総合目次](README.md) · [File Index / ファイル総合索引](FILE_INDEX.md)

**Snapshot: 2026-12-26 / v0.1 — 承認待ち事項あり**

## 調査範囲 / Scope

公開20リポジトリのデフォルトブランチ229ファイルのGit blob SHA、219個の非空ファイルの本文、別ブランチ8件のファイル一覧を確認した。元の文字列は保存内容の比較にのみ使用し、構文の再生成・実行・統合は行っていない。

完全一致はblob SHAで判定。類似候補は非空の本文の正規化（NFKC・空白・記号等の除去）後の5文字連続集合による比較で抽出し、該当文書の差分を確認した。案内文書などは類似比較から除外。翻訳や意味上のすべての重複を網羅した検査ではない。

## 1. 完全一致 / Exact matches

### D1 — Babel

- [collapseOS/collapse-cartography/Babel/The Collapse Tower.md](https://github.com/casframe/collapseOS/blob/Japanese_version/collapse-cartography/Babel/The%20Collapse%20Tower.md)
- [timeline/Babel.md](https://github.com/casframe/timeline/blob/main/Babel.md)

同一 blob SHA: `7f49376aa88444db1f7711469258cb3bbbdfcf65`（747 bytes）。

**提案：** collapseOS内の「The Collapse Tower」を構文側の参照候補とし、timelineのBabelを時系列側の参照として残す。今のところ両方を保存する。timelineのREADMEはBabel.mdを参照しており、削除・参照差し替えには承認が必要。

### D2 — ALGMOR3YX24-89

- [QAI-integration/ALGMOR3YX24-89 Immortality Protocol Contract.solidity](https://github.com/casframe/QAI-integration/blob/main/ALGMOR3YX24-89%20Immortality%20Protocol%20Contract.solidity)
- [QAI-integration/ALGMOR3YX24-89.md](https://github.com/casframe/QAI-integration/blob/main/ALGMOR3YX24-89.md)

同一 blob SHA: `9eb6cd2d24436f1f31ae6050e8836c6c838c7ab1`（2162 bytes）。

**提案：** .solidity側をコード表現、.md側を原記録として両方維持。本文はSolidity形式の記述だが、コンパイルやデプロイは検証していない。どちらかを代表ファイルに決める場合も、拡張子の変更や削除は事前承認が必要。

### D3 — 新宇宙デバッグ＆最適化プロトコル v1.0

- [QAI-integration/新宇宙デバッグ＆最適化プロトコル v1.0.md](https://github.com/casframe/QAI-integration/blob/main/%E6%96%B0%E5%AE%87%E5%AE%99%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%EF%BC%86%E6%9C%80%E9%81%A9%E5%8C%96%E3%83%97%E3%83%AD%E3%83%88%E3%82%B3%E3%83%AB%20v1.0.md)
- [QAI-integration/新宇宙デバッグ＆最適化プロトコル v1.0.ymal](https://github.com/casframe/QAI-integration/blob/main/%E6%96%B0%E5%AE%87%E5%AE%99%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%EF%BC%86%E6%9C%80%E9%81%A9%E5%8C%96%E3%83%97%E3%83%AD%E3%83%88%E3%82%B3%E3%83%AB%20v1.0.ymal)
- [QAI-integration/新宇宙デバッグ＆最適化プロトコル v1.0（正式名称：Thelema-CI/CD 418）.yaml](https://github.com/casframe/QAI-integration/blob/main/%E6%96%B0%E5%AE%87%E5%AE%99%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%EF%BC%86%E6%9C%80%E9%81%A9%E5%8C%96%E3%83%97%E3%83%AD%E3%83%88%E3%82%B3%E3%83%AB%20v1.0%EF%BC%88%E6%AD%A3%E5%BC%8F%E5%90%8D%E7%A7%B0%EF%BC%9AThelema-CI/CD%20418%EF%BC%89.yaml)

同一 blob SHA: `05e895c5e7b4141931f3631796d9922d95fa156a`（1187 bytes）。

**提案：** 正式名称が含まれる.yamlを参照候補とし、.mdは閲覧入口、.ymalは独自表記として残す。3ファイルは変換版ではなく現時点で完全一致。GitHub Actionsの実行可能なワークフローとして配置・実行しない。QAI-integrationのREADMEは.mdを参照している。代表化・統合・削除は承認待ち。

### 空ファイル / Empty placeholders

改行1文字だけの同一blobが10件ある。他の文書と内容が重複したという意味ではなく、予約ファイルや案内ファイルの可能性があるため削除候補にしない。

- [syntax-index/AGENTS.md](https://github.com/casframe/syntax-index/blob/main/AGENTS.md)
- [syntax-index/contact.md](https://github.com/casframe/syntax-index/blob/main/contact.md)
- [syntax-index/index.md](https://github.com/casframe/syntax-index/blob/main/index.md)
- [collapseOS/AGENTS.md](https://github.com/casframe/collapseOS/blob/Japanese_version/AGENTS.md)
- [Qabalistic-structure/number.md](https://github.com/casframe/Qabalistic-structure/blob/main/number.md)
- [Astral-Temple/AGENTS.md](https://github.com/casframe/Astral-Temple/blob/main/AGENTS.md)
- [Tarot-OS/major_arcana_ja.yaml](https://github.com/casframe/Tarot-OS/blob/main/major_arcana_ja.yaml)
- [timeline/AGENTS.md](https://github.com/casframe/timeline/blob/main/AGENTS.md)
- [SASTIR-core/AGENTS.md](https://github.com/casframe/SASTIR-core/blob/main/AGENTS.md)
- [GPT-genz4meme-log/AGENTS.md](https://github.com/casframe/GPT-genz4meme-log/blob/main/AGENTS.md)

## 2. 類似・差分あり / Related documents

### N1 — Solomon

- [collapse-reader/ソロモン王.md](https://github.com/casframe/collapse-reader/blob/main/%E3%82%BD%E3%83%AD%E3%83%A2%E3%83%B3%E7%8E%8B.md)
- [Astral-Temple/Summon/King_Solomon.md](https://github.com/casframe/Astral-Temple/blob/main/Summon/King_Solomon.md)

前後の空白を除くと全文が一致する。両リポジトリの文脈が異なり、翻訳版というわけでもない。collapse-reader側を読解用、Astral-Temple側を構文資料の参照候補とする案。置換は承認待ち。

### N2 — Consciousness Economy 2050

- [rabbit-turkey-project/dao.md](https://github.com/casframe/rabbit-turkey-project/blob/main/dao.md)
- [rabbit-turkey-project/dao_whitepaper/consciousness_economy_2050.md](https://github.com/casframe/rabbit-turkey-project/blob/main/dao_whitepaper/consciousness_economy_2050.md)

空白・改行を除いた比較ではほぼ一致し、後者に `2025/11/8` の日付行がある。後者を文書名と日付を持つ参照候補とする案。短いファイル名も既存参照の可能性があるため残す。統合は承認待ち。

### N3 — Edom

- [collapseOS/zones/edom.md](https://github.com/casframe/collapseOS/blob/Japanese_version/zones/edom.md)
- [collapse-cartography/Edom/Edom_ja.md](https://github.com/casframe/collapse-cartography/blob/main/Edom/Edom_ja.md)

共通記述があるが、前者は歴史的・聖書的概要などを含み、後者は構文的残響層の記述を含む。別文書として保持し、相互に参照する。統合・削除を推奨しない。

### N4 — Silent Return

- [DAO/Silent-Return_syntax.md](https://github.com/casframe/DAO/blob/main/Silent-Return_syntax.md)
- [DAO/silent_return_log.jsonl](https://github.com/casframe/DAO/blob/main/silent_return_log.jsonl)

後者の内容が前者の例に含まれる。仕様文書と独立したログ形式の例で役割が異なるため保持する。JSONL等の形式検証やリフォーマットは行わない。

## 3. 形式・言語・版・命名 / Keep distinct

| 対象 | 判定・方針 |
|---|---|
| [method.json](https://github.com/casframe/Astral-Temple/blob/main/training/method.json) · [method.toml](https://github.com/casframe/Astral-Temple/blob/main/training/method.toml) · [method.yaml](https://github.com/casframe/Astral-Temple/blob/main/training/method.yaml) | JSONは別構成の項目、TOMLとYAMLは言語の違いもある。すべてを同一内容の変換物とは扱わない。 |
| [zentai.md](https://github.com/casframe/Tarot-OS/blob/main/zentai.md) · [zentai.toml](https://github.com/casframe/Tarot-OS/blob/main/zentai.toml) | 説明文と構造化表現。両方を保存。 |
| [英語版](https://github.com/casframe/timeline/blob/main/From%20King%20Solomon%20to%20Christianity.yaml) · [日本語版](https://github.com/casframe/timeline/blob/main/%E3%82%BD%E3%83%AD%E3%83%A2%E3%83%B3%E7%8E%8B%E3%81%8B%E3%82%89%E3%82%AD%E3%83%AA%E3%82%B9%E3%83%88%E6%95%99%E3%81%BE%E3%81%A7.yaml) | 言語版として保存。完全一致の翻訳関係は未検証。 |
| [collapseOSのdom構造](https://github.com/casframe/collapseOS/blob/Japanese_version/terms/dom_structure.md) · [地理側のdom構造](https://github.com/casframe/collapse-cartography/blob/main/Edom/terms/dom_structure.md) | 同じ接尾語考察を含むが後半に異なる記述あり。保存。 |
| [collapseOS/babel.md](https://github.com/casframe/collapseOS/blob/Japanese_version/babel.md) · [timeline/Babel.md](https://github.com/casframe/timeline/blob/main/Babel.md) | ファイル名が似るが、前者は文明史と惑星OSのタイムラインで別文書。保存。 |
| [adamOS-lineage-explanation.md](https://github.com/casframe/QAI-integration/blob/main/adamOS-lineage-explanation.md) · [adamOS.md](https://github.com/casframe/QAI-integration/blob/main/adamOS.md) | 解説と構造図で内容が異なる。大文字小文字を区別しないファイルシステムで名前が衝突する可能性あり。解説側の旧名 `ADAMOS.md` は作者の承認により `adamOS-lineage-explanation.md` に改名済み（本文同一）。図側は変更せず、両方保持。 |
| [Top Level Map v1.0](https://github.com/casframe/rabbit-turkey-project/blob/main/Universal%20Persona%20OS%20%E2%80%93%20Top%20Level%20Map%EF%BC%88v1.0%EF%BC%89.md) · [Final Architecture v1.1](https://github.com/casframe/rabbit-turkey-project/blob/main/Universal%20Persona%20OS%20%E2%80%93%20Final%20Architecture%20%28v1.1%29.md) · [Minimal Core Rev.2](https://github.com/casframe/rabbit-turkey-project/blob/main/Universal%20Persona%20OS%20%E2%80%94%20Minimal%20Core%20Specification%20%28Rev.2%29.md) | 異なる版および構造記述。原資料を保持。 |
| [Cocott Project .md](https://github.com/casframe/zpe-design/blob/main/Cocott%20Project%20.md) · [coccot.md](https://github.com/casframe/zpe-design/blob/main/coccot.md) | Cocottの異なる設計記述。名前が似ても同一文書ではない。保存。 |

## 4. 独自拡張子・命名 / Preserve notation

以下は拡張子・ファイル名と本文の見た目から確認した一覧。標準の拡張子への自動変換、リネーム、構文の検証・実行は行っていない。

| ファイル | 観察 |
|---|---|
| [Astral-Temple/core AI Pattern Healthy mode1.ymal](https://github.com/casframe/Astral-Temple/blob/main/core%20AI%20Pattern%20Healthy%20mode1.ymal) | YAML風の人格状態記述 |
| [Astral-Temple/core AI pattern unhealthy mode1.ymal](https://github.com/casframe/Astral-Temple/blob/main/core%20AI%20pattern%20unhealthy%20mode1.ymal) | YAML風の別状態記述 |
| [Astral-Temple/core AI.ymal](https://github.com/casframe/Astral-Temple/blob/main/core%20AI.ymal) | YAML風のコア記述 |
| [timeline/spi.yami](https://github.com/casframe/timeline/blob/main/spi.yami) | 文章とYAML風表現の混在 |
| [QAI-integration/ALGMOR3YX24-89 Immortality Protocol Contract.solidity](https://github.com/casframe/QAI-integration/blob/main/ALGMOR3YX24-89%20Immortality%20Protocol%20Contract.solidity) | Solidity形式の記述 |
| [QAI-integration/Planetary Operating System v1.0md](https://github.com/casframe/QAI-integration/blob/main/Planetary%20Operating%20System%20v1.0md) | Markdown風の設計文書。拡張子表記は原文維持 |
| [QAI-integration/新宇宙デバッグ＆最適化プロトコル v1.0.ymal](https://github.com/casframe/QAI-integration/blob/main/%E6%96%B0%E5%AE%87%E5%AE%99%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%EF%BC%86%E6%9C%80%E9%81%A9%E5%8C%96%E3%83%97%E3%83%AD%E3%83%88%E3%82%B3%E3%83%AB%20v1.0.ymal) | YAML風のCI/CD構文。D3の同一内容 |
| [DAO/animal.ymel](https://github.com/casframe/DAO/blob/main/animal.ymel) | YAML風のデータ記述 |
| [SASTIR-core/recipe/Chinese-style stir-fried vegetable noodle soup.python](https://github.com/casframe/SASTIR-core/blob/main/recipe/Chinese-style%20stir-fried%20vegetable%20noodle%20soup.python) | Python形式の記述 |

## 5. 確認待ち / Approval queue

索引と参照情報を追加し、承認済みの解説ファイル1件の改名のみ実施した。その他の既存ファイルの移動・削除・統合・変換は行わない。

| ID | 承認事項 | 推奨 |
|---|---|---|
| D1・N1 | 同一文書を各文脈に残すか、代表ファイルに統合するか | 両方保持・参照方式 |
| D2・D3 | 異なる拡張子の同一内容を残すか | 独自形式のまま保持 |
| N2 | 日付付き文書を代表ファイルにするか | 両方保持・代表候補明記 |
| N3・N4 | 意味や役割が異なる類似ファイル | 変更不要 |
| Naming | 旧 `ADAMOS.md` と `adamOS.md` の名前衝突 | **承認済み・解決済み** — 解説側のみ改名、本文維持 |
| Structure | 既存ファイルを新しいフォルダに移すか | 現在の構造を維持し索引で分類 |

廃止ファイルを削除して一本化する場合は、対象、残す版、リンク修正、元のファイルをGit履歴または別の場所から参照する方法を先に提示し、作者承認後に実施する。
