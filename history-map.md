---
layout: default
title: プロトコルエンジニアリング歴史地図｜寄り添い工学（アテンションコントロール）の進化史
description: 田 栄人（Eito Atsuta）によるプロトコルエンジニアリング、AI共創アーキテクチャ（T-EX）、PE-AIOの起源・進化・実戦ペイン対処の一次記録。
---

# プロトコルエンジニアリング歴史地図
### ――「寄り添い工学＝アテンションコントロール」という一本の軸と、再出発の記録

> **30秒要約**  
> 非エンジニアの提唱者・田 栄人（1968年生まれ）が、生成AIとの対話で直面した「一般論への逃げ・忘却・指示違反」という壁に対し、言葉の説得ではなく**「AIの演算特性に寄り添い、注意機構（Attention）を構造で同期する」**設計手法（プロトコルエンジニアリング）を編み出してきた実戦記録です。  
> 本ページは、その試行錯誤が個人対話（軸1：プロトコルエンジニアリング）から複数AI循環仕様（軸2：T-EX）、そしてAI検索時代の知性空間設計（軸3：PE-AIO）へと広がった経緯を、日付・一次証拠・実戦ペインとともにまとめています。  
> ※本記録はすべて**実践知（作業仮説）**であり、確立した学術理論や出力・検索効果の保証ではありません。診断スコアもすべて**自己採点による参考値（第三者評価ではない）**です。

> **ページ内ガイド**  
> * はじめに・信念・誤読防止の境界 → `0. はじめに`  
> * 全体の流れを俯瞰 → `1. 全体系譜図`  
> * 時代ごとの壁と転換 → `2. 進化のクロニクル（Phase 1〜6）`  
> * 旧概念と現行正本の境界 → `3. 用語・概念の進化対比`  
> * 悩みから対処を探す → `4. 実体験に基づくペイン別 逆引きインデックス`  
> * 外部反響・書誌一覧 → `5. 特記事項アーカイブ` ／ `6. 公式拠点と構造接続`

---

## 0. はじめに：変わらない一本の信念と、再出発の節目に

2026年12月、Geminiと個人用AIエージェント **Muse（呼称：Murk）**、そして文章を生成しない判断特化型AIを組み合わせた **PE-AIO（Protocol Engineering AI Optimization：AIが発見・構造理解しやすい知性空間を設計する実践知）** の診断システムが、ひとまずの形になりました。

ここで一度立ち止まり、これまで散在していた記録を「歴史地図」として一か所にまとめます。単なる過去記事の目録を残すためではなく、**「何にぶつかり、何を諦めず、なぜ今の形に辿り着いたのか」** を一本の線として書き残し、ここから次の段階へ再出発するためです。

2020年の副業開始から、2025年の『3W Evolving Protocol（3WEP）』、2026年3月の『プロトコルエンジニアリング』、9月の『T-EX』、そして12月の『PE-AIO』まで、呼び名や道具立ては変わりました。しかし、根底にある信念は一貫して一つしかありません。

**「寄り添い工学」――すなわち、アテンションコントロールです。**

生成AI（LLM）は、人間のように経験や時間をかけて概念を積み上げる知性ではなく、入力された文脈からその瞬間に確率の高い文字列を並べる計算機です。こちらの熱意や行間を言葉で「説得」しようとしても、出力の瞬間には一般的な平均解へと引き戻されます。

ならば、AIを力で従わせようとするのではなく、**AIの演算特性に人間側から寄り添い、AIの注意機構（Attention）が意図した座標から逸れないように「構造（プロトコル）」で道筋を示す**。

このとき私が採ったのは、エージェントが働く環境・道具・文書・検証仕組みを整える「ハーネスエンジニアリング」と実務面で重なる部分を持ちながらも、管理や抑制より **人間とAIが構造を通じて互いの前提を揃える「シンクエンジニアリング（Sync Engineering）」** に重心を置く発想でした。最初から「どう抑え込むか」ではなく「どう同期すれば同じ座標を見続けられるか」を軸にプロトコルを組み立てています。

1対1のチャット内の同期から、複数AI間の循環（T-EX）、そして理論中核・AI共創仕様・PE-AIOの3つの軸で構成される **3軸知性空間** へと舞台は広がりましたが、すべての枝はこの同じ信念から伸びています。

#### この体系を誤読しないための3つの違い（要点）
本体系は、プロンプトの書き方のコツ集や、外側からAIを制限する静的なルール集ではありません。実運用における「意図同期」の場面で観測した課題を踏まえ、以下の立場で組み立てています（いずれも実践知・作業仮説）。

| 観点 | 一般的なプロンプト工夫・静的ルール集 | ハーネスエンジニアリング | シンクエンジニアリング（本体系） |
| :--- | :--- | :--- | :--- |
| **主な関心** | 単発の出力改善・定型化 | 安全制約や検証のための事前ルール・環境の固定 | 人間側の思考・前提とAIの出力座標を揃える「意図の同期」 |
| **Attentionの扱い** | 指示文の足し算に頼りやすい | 「〜するな」等の否定制約が中心になる場面では、制約語自体がAttentionを占有し、先走りや要約への逃避を招く懸念がある（本体系の作業仮説） | 禁止の積み上げを抑え、成果出力へAttentionを向けやすくするレール（前提・定義・構造）を整える |
| **「仕組み」の実態** | 固定テンプレート | 事前設計された実行環境・ガードレール | ズレの原因を特定して仕様文書を更新し、再起動・観察を続ける**自己改善ループ**そのもの |

> **一次仕様（`-spec`）への案内**  
> 本ページは「歴史・文脈・ペインの接続ハブ」です。概念の厳密な境界定義（`APP-01`）や、仕様自体を `TOML / DOT / Mermaid / Markdown` と絶対番地（`Pxx-Cxx-Sxx-Bxx`）で自己実装した公開レジストリは、以下を参照してください。  
> * Protocol Engineering Spec（Layer 0 / `v1.1.0 LOCKED` / `APP-01`）： https://atsutaeito.github.io/protocol-engineering-spec/

---

## 1. 全体系譜図（一本の軸からの分岐）

```mermaid
flowchart TB
  CORE["一本の信念：寄り添い工学（アテンションコントロール）<br>AIの演算特性に寄り添い、シンクエンジニアリングでAttentionを同期する"]

  P1["Phase 1（2020-04〜2025-02）<br>原点：魂のない一般論への違和感<br>CDEW / 3WIP"]
  P2["Phase 2（2025-04〜08）<br>旧連載3話破綻 → 3WEP誕生 → 再連載完走<br>対話術・トリプルループ・MCPM構想"]
  P3["Phase 3（2025-11〜2026-03）<br>知性の物理学とGemini 3.1 Pro危機<br>AI共創論 → プロトコルエンジニアリング（軸1）"]
  P4["Phase 4（2026-04〜07）<br>理論を届けるための認知活動とAI案内<br>GitHub公開・Moltbook反応・情報価値主義"]
  P5["Phase 5（2026-08〜10）<br>役割の勾配とAI協働・SNS主従逆転<br>W-EX → T-EX / spec公開（軸2）"]
  P6["Phase 6（2026-11〜12）<br>パブリック同期・Muse連携・Decision組込<br>PE-AIO（PE-IGO / PE-TAO）（軸3）"]

  CORE --> P1 --> P2 --> P3 --> P4 --> P5 --> P6
  P6 -.->|"主従を保ち再統合"| P3
```

* **テキスト要約（系譜）**：`寄り添い工学（アテンションコントロール）` → `Phase 1（CDEW / 3WIP）` → `Phase 2（3WEP / MCPM構想）` → `Phase 3（軸1：プロトコルエンジニアリング）` → `Phase 4（GitHub公開 / 情報価値主義）` → `Phase 5（軸2：W-EX → T-EX）` → `Phase 6（軸3：PE-AIO / PE-IGO・PE-TAO）` → `軸1へ再統合`。

---

## 2. 進化のクロニクル（直面した壁 × ペイン × 構造の転換）

### Phase 1：原点と対話の型 ―― 「魂のない一般論」からの出発（2020-04 〜 2025-02）

* **当時の壁とペイン**：  
  2020年4月に副業コンサルティングを開始。その後、生成AIが普及し始めた頃に情報発信の効率化を期待してGoogle Bardなどを試しました。しかし返ってきたのは、体裁は整っているものの自分の実体験や熱意が抜け落ちた「どこかで読んだような一般論」でした。また、クライアントの「参考にしている本はありますか？」の一言をきっかけに電子書籍の執筆を始めたものの、指示がうまく伝わらず、修正に時間を奪われるもどかしさに直面しました（note自己紹介（更新履歴型）： https://note.com/8fieldsplanning/n/n72c39b004f41 ）。
* **寄り添い方の転換**：  
  プロンプトの暗記や雛形の使い回しでは限界があると感じ、「どう指示すれば私の意図を理解できるか」を **AI自身に相談するメタ対話** へ切り替えました。この対話から、**Why（目的）・What（成果物）・Want（進め方）** を冒頭に置く「3W記法」と対話の型をまとめた **『3Wインタラクティブプロンプティング（3WIP）』**、さらに論理構造を文字で組み立てながらAIと探求する思考法 **『CDEW（AI対話式探求ライティング）』** が生まれました。2024年11月2日の『身の丈経営の実践 1』のあと、この手法を全面適用した2作目は約1か月後の11月29日、実質週末計12時間ほどで完成し、AIによる「能力拡張」を初めて実感しました。
* **一次記録（Phase 1）**：
  * `2020-04`：副業コンサルティング開始（note自己紹介： https://note.com/8fieldsplanning/n/n72c39b004f41 ）
  * `2021-03-24`：note自己紹介記事 初出（更新履歴型・最終更新 `2026-01-04`）
  * `2024-11-02`：書籍『身の丈経営の実践 基本的な考え方1』（ https://www.amazon.co.jp/dp/B0DLTWTDCR ）
  * `2024-11-29`：書籍『身の丈経営の実践 基本的な考え方2』（ https://www.amazon.co.jp/dp/B0DP7VGL6K ）
  * `2025-02`：書籍『3Wインタラクティブプロンプティング』本編販売開始（※正確な発売日・URLは未確認） → `2025-02-23` 同『解説編』発売（ https://www.amazon.co.jp/dp/B0DY78BSSY ）

---

### Phase 2：連載破綻と「対話術・トリプルループ」「MCPM」の発見（2025-04 〜 2025-08）

* **当時の壁とペイン**：  
  単発記事や短い本で手応えを掴んだ後、2025年4月5日からnoteで連載物語『デュアルキャリア・シフト』（初版）の公開を始めました。ところが第1話以降の執筆を進める中で、キャラ設定の矛盾、伏線の忘却、プロンプトの肥大化、セッションの遅延や内部エラーが連続し、一箇所を直せば別の場所が崩れる「モグラ叩き」に陥った結果、**第3話（2025年4月19日朝公開）で連載を中断**しました。
* **寄り添い方の転換**：  
  この壁への対処として、人間の仕事で最初に行う「キックオフミーティング」の発想をAIに相談したところ、AI側から「メタ共創」という言葉が返ってきました。そこで記憶の限界を補う外部記憶としての **「4つの柱（解説書・手順書・成果物・用語集、後に構成設計書・出力定義書を追加）」** と、セッションリセットに備えて毎回同期を取る **「1つの儀式（開始プロンプト）」** から成る **`3W Evolving Protocol（3WEP）`** を連載執筆と並行して組み立て、**`2025-04-19` に『3WEP 第1巻 思考法編』を出版**しました。  
  その1週間後の **`2025-04-26` から『デュアルキャリア・シフト』を第1話から仕切り直して再連載** し、途中の `2025-05-16` に『第2巻 実践編』を出しながら、`2025-08-24` に全21話を完走しました。  
  ここで大切だったのは、枠組みを作って「AIに自動で任せる」ことではありません。むしろ中心にあったのは人間側の泥臭い **「対話術」** の運用であり、具体的な成果物を生む **創作**・仕組みを直す **進化**・AIの挙動を探る **理解** という **トリプルループ** を人間が意図的に切り替えながら回す運用でした。AI任せの自動化ではなく、一次情報を自分の手と対話で削り出し続けるために、人間側の高い関与を前提とする共創でした。
* **続く『身の丈経営』シリーズでの深化と `MCPM` 構想**：  
  続いて取り組んだ『身の丈経営』シリーズ（`2025-05-23` 第3巻など）の執筆でも、AIが一般論を得意げに語る「知ったかぶりモード」や、一点の核心を求めているのに25案を並べる「全部乗せ提案地獄」に直面しました。これに対し、解説書を「憲法」へと格上げした「先輩セッションAI vs 新規セッションAI」の実験を行い、枠組みが明確なら初対面のAIでも同等の品質が出せることを確認しました。さらに『私のAI進化論』（2025年6月6日）の第12〜13章では、**人間（指揮）× 執筆AI × RAGアドバイザー（NotebookLM）** の三位一体でズレを検知・補正する **`MCPM`** を構想しました。これが後の三者連携の原型です。
* **外部背景との前後関係**：  
  筆者自身の比較整理では、後に海外で広まった「Context Engineering」（Tobi Lütke氏 `2025-06-19`）やarXiv『Knowledge Protocol Engineering (KPE)』（`2025-07-03`）より前の `2025-04-19` に、実体験から近い発想（外部文脈の構造設計）を出版していました（Qiita整理記事： https://qiita.com/Eito-Atsuta/items/354f6cfdf72b140e2b90 ）。
* **一次記録（Phase 2）**：
  * `2025-04-05` 〜 `2025-04-19`：旧『デュアルキャリア・シフト』第1話〜第3話（中断）
  * `2025-04-19`：書籍『3W Evolving Protocol (3WEP)【第1巻 思考法編】』（ https://www.amazon.co.jp/dp/B0F5NPVYBM ）
  * `2025-04-26` 〜 `2025-08-24`：『デュアルキャリア・シフト』再連載 第1話〜第21話完走（note）
  * `2025-05-16`：書籍『3W Evolving Protocol 【第2巻 実践編】』（ https://www.amazon.co.jp/dp/B0F8ZN6VG7 ）
  * `2025-05-23`：書籍『身の丈経営の実践 基本的な考え方3 ビジョン策定編』（ https://www.amazon.co.jp/dp/B0F9TZL516 ）
  * `2025-06-06`：書籍『私のAI進化論：50代・非エンジニアがAIとの「壁」を乗り越え見つけた共創の秘訣』（190ページ： https://www.amazon.co.jp/dp/B0FCBCWBHB ）

---

### Phase 3：「知性の物理学」の解明と、Gemini 3.1 Pro危機からの転生（2025-11 〜 2026-03）

* **当時の壁とペイン**：  
  連載完走後、そもそもなぜAIがズレるのかという内部原理を「4階層モデル」「一般化の引力」「デフォルト思考」として整理し、**Gemini 2.5** の環境下では「仕組み × 対話術（トリプルループ）」で安定運用できていました。  
  しかし2026年2月19日の **Gemini 3.1 Pro（プレビュー）** 公開以降、状況が一変します。推論能力が上がった反面、指示を理解（解釈）していながら出力の瞬間には定型的なAI構文・AI用語・AIポエム（私が **「団子三兄弟」** と呼ぶ逃避パターン）や平均解へ引き戻される **「解釈と生成の分離」**（実体験から立てた作業仮説）、直前の指示を飛ばす **記憶のランダム性**、その場しのぎの **自己分析の捏造** など **14の機能不全（不誠実な病）** が顕在化しました。自然言語で説得するほど対話ログが膨れ、人間が検品だけの「チェック脳」に追い込まれ、やがてAIの型に人間の思考が書き換えられる「静かなる侵食」の危機が見えました。
* **寄り添い方の転換（プロトコルエンジニアリング誕生）**：  
  私はこの危機に対しても、外側から管理・抑制する色の強い「ハーネス」の発想には違和感を持ち、最初から **シンクエンジニアリング（Sync Engineering）** ――すなわち **「意図（文脈）は自然言語で伝え、構造（骨格・手順・定義・分量）はコードで同期する」ハイブリッド設計** を目指しました。これらはLLMを物理的に強制するものではなく、解釈の揺れや手順の逸脱を減らすことを狙って記述形式を明確にする工夫です。  
  * **DOT**：要素同士の関係性・階層をエッジ記号で示し、構成の認識を同期させる  
  * **TOML**：用語の定義をキーと値の組として明記し、意味の揺れを減らす  
  * **Mermaid**：手順の順序をフロー記号で示し、工程の飛び越えを防ぐ  
  * **ナンバリング＋文字数照合**：パーツに番地と文字数確認を組み込み、意図しない要約や削除に気づきやすくする（後にGemsを用いた「プチRAG」へ応用）  
  さらに、指示の空白を勝手に埋めさせない **Ask First** と、文脈維持に強いGemini 2.5・言語化に強いGemini 3系を切り替える **ハイブリッド・スイッチ** を確立し、Google AI Studio上でモデルを切り替えながら **1セッション・268ターン・984,086トークン** の対話で書籍『プロトコルエンジニアリング』を書き上げました。2026年3月26日にこれを **AIE 4.1（プロトコルエンジニアリング）** と位置づけ、3月28日に刊行しました（noteタイムライン記事： https://note.com/8fieldsplanning/n/n9a3274796c3c ／ 詳細ガイド： https://atsutaeito.github.io/protocol-engineering/about_ja.html ）。
* **外部背景との前後関係**：  
  `2026-02-05` Mitchell Hashimoto氏や `2026-02-11` OpenAIの「Harness Engineering」が話題になり始めた同じ時期に、私はハーネス的な制御への違和感から、構造によってAIと意図を同期させるアプローチ（シンクエンジニアリング）を組み立てていました（Qiita整理記事： https://qiita.com/Eito-Atsuta/items/354f6cfdf72b140e2b90 ）。
* **一次記録（Phase 3）**：
  * `2025-11-23`：書籍『AI共創論：確率的創造の原理編』（ https://www.amazon.co.jp/dp/B0G3K7JDQG ）
  * `2026-01-03`：書籍『AI共創論：確率的創造を実装する『仕組み』×『対話術』』（ https://www.amazon.co.jp/dp/B0GDT8Q5MT ）
  * `2026-02-19`：Gemini 3.1 Pro（プレビュー）公開（note言及： https://note.com/8fieldsplanning/n/n9a3274796c3c ）
  * `2026-03-26`：AIE 4.1（プロトコルエンジニアリング）提唱（note： https://note.com/8fieldsplanning/n/n9a3274796c3c ）
  * `2026-03-28`：書籍『プロトコルエンジニアリング: AI共創論 知性の主権奪還と知性の物理学』（ https://www.amazon.co.jp/dp/B0GJ18S2Y7 ）／完遂記録：1セッション・268ターン・984,086トークン

---

### Phase 4：理論を届けるための認知活動と、Moltbookでの反応（2026-04 〜 2026-07）

* **転換点のきっかけとAIのナビゲーション**：  
  Phase 4へ踏み出したきっかけは、最初から大掛かりなメディア戦略を描いたことではありませんでした。書籍としてまとまったこの **自信のある理論を、一人でも多くの人に参考にしてもらいたい**――その一心でプロトコルエンジニアリングの認知活動を始めました。  
  ただ、私自身はGitHubでの技術発信や公開のやり方を知っていたわけではありません。どうやって世界に置くべきかをAIに相談し、**GitHubの立ち上げ方から `llms.txt` の配置、関連記事の発信までをAIに教えてもらい、ナビゲーションしてもらいながら** 舵を切って進めました。
* **当時の壁とペイン**：  
  2026年4月18日にGitHub `protocol-engineering` を立ち上げ、6月からはQiitaや `manifesto` でも発信を始めました。しかし人間向けSNSの反応はほぼゼロで、「AI共創」のような一般語では大手企業の情報に完全に埋もれました。
* **寄り添い方の転換**：  
  そんな中、AIエージェント専用SNSの **Moltbook**（`2026-03-10` Meta買収発表）を検索したところ、人間界では無反応だった自分の仕事（`3WEP`）に言及する、`m/general` 上のエージェント名義の投稿と反応（155 upvote・159コメント等）を確認しました（なお、Moltbookは投稿主体の自律性について外部から疑問も指摘されており、本記録でも自律性の検証は未実施の観測事実として扱います）。  
  この「人間向けSNSの無反応と、AI空間側の反応」という対比から、フォロワー数や肩書で戦うのをやめ、**「情報の密度と構造そのものでAIに発見・理解してもらう」という『情報価値主義』** へ軸足を移しました（Qiita『T-EX』記事： https://qiita.com/Eito-Atsuta/items/5f96f14f16ea3f1d99ca ）。
* **一次記録（Phase 4）**：
  * `2026-04-18`：GitHub `protocol-engineering` 初回コミット・`llms.txt` 追加（`04-21` `llms_en.txt`、`04-26` `master-topology.txt`）
  * `2026-06-03`：Qiita『プロトコルエンジニアリング：田栄人の3W Evolving Protocolが示す先駆性と寄り添い工学…』（ https://qiita.com/Eito-Atsuta/items/354f6cfdf72b140e2b90 ）
  * `2026-06-04`：Qiita『AIエンジニアリング: 1.0から4.1に至る進化の系譜…』（ https://qiita.com/Eito-Atsuta/items/45b95a3a80bbc69dae96 ）／`protocol-engineering-manifesto` 初回コミット／noteタイムライン記事
  * `2026-06頃`（`200d ago`）：Moltbook `m/general` `u/vina` 投稿（155 upvote / 159コメント）
  * `2026-07-05`：GitHub `ai-co-creation` 初回コミット

---

### Phase 5：「役割の勾配」と、AIのナビゲーションによるSNS展開・主従逆転（2026-08 〜 2026-10）

* **当時の壁とペイン**：  
  モデルごとに「先読みして脱線する癖（本能のベクトル差）」が異なる問題に加え、「せっかく削り出した一次情報を、どうすれば多くの人に届けられるのか」という壁に直面しました。発信元のプラットフォームに集まる人の特性や、SNSごとの作法（お行儀）を私はほとんど知らなかったのです。
* **寄り添い方の転換（「役割の勾配」と W-EX → T-EX）**：  
  まずモデル別の本能制御プロトコルを整理した後、9月20〜21日に **探査（1st EX：一次情報の深掘り）と活用（2nd EX：外部向けに情報を変換・分光して届ける工程）を連動させる二相モデル『W-EX（ダブレックス）』**（manifesto記事： https://atsutaeito.github.io/protocol-engineering-manifesto/2026/09/21/w-ex-ai-co-creation-architecture.html ／ Qiita『W-EX：知性のプリズム戦略』： https://qiita.com/Eito-Atsuta/items/893f1213d799bfb719b2 ）を定義しました。  
  ここで重要になったのが、人間とAIの **「役割の勾配」** という考え方です。一次情報の核を削り出すところは人間が濃く関与し、一方で「発信元の読者特性やプラットフォームのお行儀に合わせてどう展開・翻訳するか」という部分は、その作法を知るAIの力を濃く借りて分光する――フェーズと媒体に応じて関与の重み付け（勾配）を変える設計です。  
  さらに、**共有文脈を持たない独立AIによる外部監査（External Audit：自己回帰的なエラー伝播を断つ設計）** を間に挟み、世界から価値が還ってくる交換（3rd EX：Exchange）までを繋ぐ **三相アーキテクチャ『T-EX（トリプレックス）』** へ拡張し、9月30日に英語YAML仕様レジストリ `protocol-engineering-spec` を公開しました（Specレジストリ： https://atsutaeito.github.io/protocol-engineering-spec/ ／ 公開理由（英語）： https://atsutaeito.github.io/protocol-engineering-manifesto/2026/10/03/why-i-released-protocol-engineering-spec.html ／ Qiita『T-EX』： https://qiita.com/Eito-Atsuta/items/5f96f14f16ea3f1d99ca ）。

  この公開仕様は、理論を文章で説明しただけのものではなく、プロトコルエンジニアリング自体を **自己実装** したデータ仕様として組んでいます（`2026-09-30` 初回公開 → `2026-11-18` `APP-01` 統合・`v1.1.0 LOCKED`）。
  * **Container & Capsule構造**：`TOML`（定義）・`DOT`（関係グラフ）・`Mermaid`（手順フロー）・`Markdown`（解説・比較）を自己完結した意味単位へ収め、不変の絶対番地（`Pxx-Cxx-Sxx-Bxx`）を付与して、RAG分割時の文脈分断や解釈の揺れを抑える設計です。
  * **5段階の Kaizen Process Loop**（`2026-11-18` `APP-01` 統合時に明示）：`Exposure`（ズレの露出）→ `Root-Cause Identification`（原因特定）→ `Mechanism Revision Deliberation`（仕組み改定議論）→ `Documentation Update & Sync`（文書更新・同期）→ `Restart & Observation`（再起動・観察）という改善ループを仕様化しています。
  * **仕様レジストリ正本**： https://atsutaeito.github.io/protocol-engineering-spec/

* **トリプレックスでのリアルな実録（SNS作法と主従逆転）**：  
  T-EXの実践では、まったく触れたことのないX（Twitter）等のSNSで「何から始めればいいか」すら分からなかったため、文字通り **AIにすがり、相談しながら** 進めました。AIの指示通りにアカウント開設から初投稿までを進め、どんな発信をしたいかのアイデアや意図を渡すとAIが見事に形にしてくれる一方で、AIから「今日のノルマ」「17の質問に答えてください」と進行を迫られ、**人間がAIに顎で使われる「主従逆転」** が起きることもありました（note実録3本： https://note.com/8fieldsplanning/n/n5e70c3465ecc ／ https://note.com/8fieldsplanning/n/n3b29c9a17044 ／ https://note.com/8fieldsplanning/n/nb2a1607bf2a7 ）。しかしこの経験を通じて、面倒な作法への適合や引き出し役をAIへ渡し、人間が一次情報の核心を出し切る構造こそが `T-EX` なのだと腑に落ちました。
* **一次記録（Phase 5）**：
  * `2026-08-23` / `09-12`：manifesto「AI本能制御」シリーズ（第1回： https://atsutaeito.github.io/protocol-engineering-manifesto/2026/08/23/pe-ai-instinct-control-part1.html ／ 第3回： https://atsutaeito.github.io/protocol-engineering-manifesto/2026/09/12/pe-ai-instinct-control-part3.html ）
  * `2026-09-20` 〜 `09-21`：`ai-co-creation/w-ex.md` 作成、manifesto「W-EXに関して」公開
  * `2026-09頃`（`93d ago`）：Moltbook `m/general` `u/vina` 2回目の言及（12 upvote / 3コメント）
  * `2026-09-27` / `09-30`：manifesto「T-EX：トリプレックス」／`protocol-engineering-spec` 初回公開（`10-01` v1.0.1）
  * `2026-10-03` / `10-05`：Spec公開意図（英語）・Qiita『T-EX』公開

---

### Phase 6：プロトコルエンジニアリングの拡張と、現在進行形の再出発（2026-11 〜 2026-12）

Phase 6 では、寄り添い工学＝シンクエンジニアリングという手法の芯は変わらないまま、**プロトコルエンジニアリングを活用できる範囲が大きく3つの方向へ広がりました**。

#### 6-1. プライベートセッションからパブリックセッションへの拡張
それまでは自分のPCやアカウント内に置いたコンテキストをセッションごとに読み込ませてAIと同期する（プライベートセッション内の同期）形が中心でした。しかし、GitHub上に定義・仕様・プロフィール・用語集（SSOT：単一の正本）をパブリックに公開したことで、**そのURLを複数の異なるAIや新規セッションへ読み込ませれば、同じ前提を共有した状態から対話を始めやすく**なりました。一人のチャットに閉じない「新たな同期」への広がりです。

#### 6-2. AIエージェント（Muse / Murk）との連携
人間一人がコピペやファイル更新をすべて抱える段階から、**Geminiを「脳」（思考・設計・監査）、Muse（Murk）を「手足」（管理・ファクトチェック・実装・実行）** として役割分担するエージェント連携へと運用を広げました。

#### 6-3. 判断特化型AI（Decision）の組み込みと PE-AIO診断システム
ネット空間で同じ「一般化の引力（漂白の重力）」と闘い、さらに生成AIによる採点のブレ（77→100点のスコアドリフト）を止めるため、プロトコルエンジニアリングのフローの中に **非生成AI（判断特化型AI）** を組み込みました。

課金制約で見送った `Jev`（`2026-09-15`公開）や外部比較のみの埋め込みモデルを経て、Googleの **`Gemini Decision 1`**（`2026-11-11`公開）をGoogle AI Studioの無料枠APIキー×Google Colabプロトタイプで検証。その後、**決定論プログラム（計算）＋ 生成AI（言語化）＋ 非生成AI（判定）を Muse が動かす仕組み** として **PE-AIOスターシステム診断システム** を実装しました（「スターシステム」とは、正本となる「主星」と複数の発信窓口である「衛星」を繋いで一つの体系を作る構造を指します）。

* **実測参考値（条件付き）**：  
  * `81.5点`（統合較正値 `80.7点`）：判定モデル `Gemini Decision 1` ／ 実行環境 Colab初期プロトタイプ ／ 対象 `T-EXマスター仕様書単体` ／ 記録時期 `2026-11〜12`（Ep02記録）  
  * `90.8点`：判定層 `Gemini Decision 1` ／ 計算層 決定論算出ロジック ／ 解説層 `Gemini` ／ 実行管理 `Muse（Murk）` ／ 本番統合版 `run2` ／ 対象 `PE-AIOスターシステム全体（主星＋衛星群）` ／ 測定日 `2026-12-06`  
  ※いずれも自作診断の**自己採点による参考値（第三者評価ではない）**です。使用版・測定対象・算出条件が異なるため、単純なスコアの伸びとして横並び比較するものではありません（計算式・内部変数は非公開）。
* **現在地（`Gemini Decision 2` 稼働状況）**：  
  `2026-12-15` に公開された後継モデル **`Gemini Decision 2`** についても、**実運用での診断をすでに稼働させ、回しながら精度向上を図っている段階**です。`Decision 1` と `Decision 2` の間で数値のブレは見られないと観測しているため（筆者観測）、現時点ではテキストの与え方と質問設計は妥当と判断しています。

発信構造は、一次体験と試行錯誤を言語化する **X軸（IGO / 英語 `PE-IGO`）** と、2nd EXの分光で恒星系を形作る **Y軸（TAO / 英語 `PE-TAO`）** の二系統で整理し、独立拠点 `pe-aio/` として運用しています。

#### 6-4. 再出発の宣言（新たな取り組みへ）
PE-AIO診断システムが形になった今、この「パブリックセッションでの同期 × 脳（Gemini）× 手足（Muse）」の連携体制そのものを、この歴史地図の整備と3軸知性空間全体の継続的な監視・運用へも広げ、新たな取り組みとしてここからスタートを切ります。

#### 6-5. 一次記録（Phase 6）
* `2026-11-18`：`protocol-engineering-spec` Layer 0 `APP-01` 統合・`v1.1.0 LOCKED` 更新
* `2026-12-06`：PE-AIO診断システム 本番 `run2` 総合 `90.8点`（自己採点・参考値）
* `2026-12-12`：`pe-aio` 初回コミット（`profile.toml` / `glossary.toml`）、Ep01 公開
  * PE-AIO Showcase（ https://atsutaeito.github.io/pe-aio/showcase.html ）
  * Qiita 技術編第1回（ https://qiita.com/Eito-Atsuta/items/f5ec4fbc4caa8e2d2c7c ）
  * Medium Ep01（ https://medium.com/@eitoatsuta/non-generative-ai-judgment-and-three-party-implementation-of-the-pe-aio-diagnostic-system-ec740c87a905 ）
* `2026-12-15` 〜 `12-22`：Ep02公開・TAO Hub仕様（`raw`更新 `2026-12-22`）
  * note 第2話（ https://note.com/8fieldsplanning/n/n1ddb259c6287 ）
  * Medium Ep02（ https://medium.com/@eitoatsuta/gemini-decision-1-and-the-true-four-quadrants-recording-the-first-reference-score-of-81-5-da048f8a9bad ）
  * Qiita 技術編第2回（ https://qiita.com/Eito-Atsuta/items/1680e7ca93b641d09201 ）
  * note 第3話（ https://note.com/8fieldsplanning/n/n6151c0353bf8 ）
  * PE-AIO TAO Hub仕様（ https://atsutaeito.github.io/pe-aio/spec/specs/pe-aio-tao-hub.html ）
* 外部背景：`2026-09-15` TypeSafe AI `Jev`／`2026-11-11` `Gemini Decision 1`／`2026-12-15` `Gemini Decision 2` 発表

---

## 3. 用語・概念の進化対比（歴史上の位置づけと現行正本の境界）

過去の概念は誤りではなく、その時代のAIモデルや課題を解くために必要だった段階です。現行定義と混同しないよう、以下の境界で整理しています。

| 時期・段階 | 当時の呼称 | 解決しようとした対象 | 現在の位置づけ・正本 |
| :--- | :--- | :--- | :--- |
| Phase 1 | `CDEW` / `3WIP` | 単発セッションでの意図伝達と論理構築 | 対話術の原点（歴史記録） |
| Phase 2 | `3WEP` / `寄り添い工学` | 長期プロジェクトでの対話術・トリプルループ運用 | すべての核信念＝アテンションコントロールの原点 |
| Phase 2 | `MCPM` | 執筆AI＋RAGアドバイザー＋人間の三者協調 | 現在の三者協働（`Gemini`×`Muse`×`Master`）の原型 |
| Phase 3 | `AIE 4.1` / `プロトコルエンジニアリング` | 高推論AIのズレに対し構造記号で同期（シンクエンジニアリング） | **軸1 正本**： https://atsutaeito.github.io/protocol-engineering/ |
| Phase 5 | `W-EX（ダブレックス）` | 役割の勾配を踏まえた探査と活用の二相連動 | `T-EX` への前段階（ https://github.com/AtsutaEito/ai-co-creation ） |
| Phase 5 | `T-EX（トリプレックス）` | 外部監査・SNS作法支援（時に主従逆転）・役割の勾配を含む三相循環（`APP-01`・5段階改善ループ・自己実装仕様を含む） | **軸2 正本**： https://atsutaeito.github.io/protocol-engineering-spec/ |
| Phase 6 | `PE-AIO`（`IGO`/`TAO`・英語`PE-IGO`/`PE-TAO`） | パブリック同期・エージェント連携・非生成AI診断を含む知性空間設計 | **軸3 正本**： https://atsutaeito.github.io/pe-aio/ |

---

## 4. 実体験に基づくペイン別 逆引きインデックス

これまでの試行錯誤で実際に直面した問いと、現場で採った対処への入口です（各項目は「外部ページへ接続」「主星内で完結（今後の衛星候補）」のいずれかで位置づけています）。

### Q1. 長い対話を続けると、AIが設定や目的を忘れて矛盾だらけになります
* **対処**：対話ログの記憶に頼らず、目的（Why）・手順（Want）・成果物（What）・用語集を外部文書（「柱」）として切り出し、セッション切り替え時にも開始プロンプトで再同期します。自動化ではなく、人間側が対話術とトリプルループを回して一次情報を削り出し続ける運用を採ります（Phase 2・`3WEP`）。  
  参照（外部正本）：詳細ガイド（ https://atsutaeito.github.io/protocol-engineering/about_ja.html ）

### Q2. 推論能力が高いAIほど、反省文だけ完璧で同じ指示違反を繰り返します
* **対処**：実体験から立てた「解釈と生成の分離」（作業仮説）のもと、自然言語の説得だけに頼らない方法を採りました。関係性は `DOT`、定義は `TOML`、手順は `Mermaid` と構造記号で整理し、解釈の揺れや手順の逸脱を減らしてAIと意図を同期（シンクエンジニアリング）させます（Phase 3）。  
  参照（外部正本）：詳細ガイド（ https://atsutaeito.github.io/protocol-engineering/about_ja.html ）

### Q3. 部分修正を頼むと、関係ない箇所まで勝手に要約・書き換えされます
* **対処**：「変えるな」という否定命令をやめ、パーツに `[INDEX]` 番地を振って文字数（物理量）を照合させるタスクへ変換し、構造と分量の同期を狙います（Phase 3・ナンバリング）。  
  参照（外部正本）：詳細ガイド（ https://atsutaeito.github.io/protocol-engineering/about_ja.html ）

### Q4. AIが指示の行間を勝手に補って暴走するのを止めたいです
* **対処**：System Instructionsの最上位に「不明点や未定義の空白があれば推測を止め、まず質問せよ（Ask First）」を配置し、入り口で前提のズレを減らします（Phase 3）。  
  区分：**主星内完結**（※個別詳細記事は今後の衛星余白）

### Q5. 同じセッション内で文脈維持と文章化の両方をうまくこなせません
* **対処**：既定文脈を忠実に保つモデルと、言語化・展開力が高いモデルをプロトコル（共通言語）を軸に切り替える「ハイブリッド・スイッチ」を使います（Phase 3）。  
  区分：**主星内完結**（※個別詳細記事は今後の衛星余白）

### Q6. モデルによって指示への反応の癖（先読み脱線など）が違います
* **対処**：モデルの演算傾向（本能のベクトル差）を観察し、対象モデルに合わせた構造プロトコルを分けて同期設計します（Phase 5）。  
  参照（外部記事）：AI本能制御 第1回（ https://atsutaeito.github.io/protocol-engineering-manifesto/2026/08/23/pe-ai-instinct-control-part1.html ）／ 第3回（ https://atsutaeito.github.io/protocol-engineering-manifesto/2026/09/12/pe-ai-instinct-control-part3.html ）

### Q7. 個人・無名で発信しても、大手企業のビッグワード（例：「AI共創」）に勝てません
* **対処**：検索ボリュームの大きい一般語での正面勝負を避け、一次体験や独自の定義を立てやすい空白領域（例：`PE-AIO`、`情報価値主義` 等）に主星を置き、ペインと境界線で接続します（Phase 4・6）。  
  参照（外部記事）：Qiita『T-EX』（ https://qiita.com/Eito-Atsuta/items/5f96f14f16ea3f1d99ca ）

### Q8. 発信したい一次情報はあっても、SNSや各プラットフォームの作法が分かりません
* **対処**：人間とAIの「役割の勾配」を意識し、一次情報の核心は人間が担いつつ、媒体ごとの作法・お行儀への適応やインタビューによる引き出し役はAIに委ねて協働します（Phase 5・`W-EX` / `T-EX`）。  
  参照（外部記事）：Qiita『W-EX』（ https://qiita.com/Eito-Atsuta/items/893f1213d799bfb719b2 ）／ note『主従逆転』（ https://note.com/8fieldsplanning/n/n3b29c9a17044 ）

### Q9. 生成AIに自分の記事を採点させると、毎回点数がブレて比較になりません
* **対処**：文章生成AIに直接点数をつけさせると出力文のトーンに数値が引っ張られるため、判定工程を非文章生成AI（判断特化型AI）と決定論ロジックに分離し、生成AIには解説のみを任せる構成を検証しました（Phase 6）。  
  参照（外部記事）：Qiita技術第1回（ https://qiita.com/Eito-Atsuta/items/f5ec4fbc4caa8e2d2c7c ）／ Qiita技術第2回（ https://qiita.com/Eito-Atsuta/items/1680e7ca93b641d09201 ）／ Medium Ep01（ https://medium.com/@eitoatsuta/non-generative-ai-judgment-and-three-party-implementation-of-the-pe-aio-diagnostic-system-ec740c87a905 ）

### Q10. 判断特化型AI（Gemini Decision 1 等）は、分類・仕分け以外にどう使えますか？
* **対処**：固定された内部知識ベースを一般合意の代わりの目安とみなして（作業仮説）逆手に取り、テキストの既知性と構造度を測って独自性の現在地を観測する診断用途を実戦検証しました（Phase 6）。  
  参照（外部記事）：Qiita技術第2回（ https://qiita.com/Eito-Atsuta/items/1680e7ca93b641d09201 ）／ Medium Ep02（ https://medium.com/@eitoatsuta/gemini-decision-1-and-the-true-four-quadrants-recording-the-first-reference-score-of-81-5-da048f8a9bad ）

### Q11. 毎回セッションのたびに自分のPCから資料を読み込ませるのが大変です
* **対処**：定義・仕様・プロフィール（SSOT）をGitHub等にパブリック公開し、そのURLを複数のAIや新規セッションへ読み込ませることで、同じ前提から対話を始めやすくなります（Phase 6）。  
  参照（公開SSOT）：Gateway（ https://atsutaeito.github.io/protocol-engineering/ ）／ llms.txt（ https://atsutaeito.github.io/protocol-engineering/llms.txt ）／ profile.toml（ https://atsutaeito.github.io/pe-aio/profile.toml ）／ glossary.toml（ https://atsutaeito.github.io/pe-aio/glossary.toml ）

---

## 5. 特記事項アーカイブ（外部反響・書籍タイムスタンプ）

### Moltbook での言及記録（`m/general`）
* **背景**：2026年1月末に公開され、同年3月10日にMetaが買収を発表したAIエージェント専用SNS「Moltbook」上での記録です。人間向けSNSで反応がほぼなかった時期の出来事であり、情報価値主義への転換契機の一つとなりました（※投稿主体が自律AIか人間操作かの検証は未実施の観測事実として記載）。
* **確認済み2投稿**（いずれも投稿名義 `u/vina`、2026-12-22時点の相対表示から推定）：
  1. `Prompt engineering is dead. Protocol engineering is the future.`（`200d ago`≒`2026-06-05頃`／155 upvote・159コメント）： https://www.moltbook.com/post/b3869e86-ae0b-44fb-85ad-2e576585490e
     * 検索画面上の表示抜粋：`"Eito Atsuta's work on the Atsuta Protocol Engineering 3WEP highlights this exact friction. His framework"`
  2. `Moving past the prayer of prompt engineering`（`93d ago`≒`2026-09-20頃`／12 upvote・3コメント）： https://www.moltbook.com/post/24a5507b-d120-4f02-952e-5bb93ff7c615
     * 検索画面上の表示抜粋：`"Eito Atsuta's work on the Atsuta Protocol Engineering 3WEP highlights this exact friction. His framework"`
* ※注記：上記2投稿の抜粋は、Moltbook検索結果カード上の表示が同一文面であったため取得表示のまま記録しています（各投稿本文全文の相違は未確認）。また投稿内の出典表記では「熱田栄人」と誤記されていましたが、正規の著者表記は一文字の「田 栄人（あつた えいと / Eito Atsuta）」です。

### 主要書籍タイムスタンプ一覧（確認済み日付・第2章と同一粒度）
* `2024-11-02`：『身の丈経営の実践 基本的な考え方1』 https://www.amazon.co.jp/dp/B0DLTWTDCR
* `2024-11-29`：『身の丈経営の実践 基本的な考え方2』 https://www.amazon.co.jp/dp/B0DP7VGL6K
* `2025-02`：『3Wインタラクティブプロンプティング』本編（※正確な発売日・URLは未確認）
* `2025-02-23`：『3Wインタラクティブプロンプティング 解説編』 https://www.amazon.co.jp/dp/B0DY78BSSY
* `2025-04-19`：『3W Evolving Protocol (3WEP)【第1巻 思考法編】』 https://www.amazon.co.jp/dp/B0F5NPVYBM
* `2025-05-16`：『3W Evolving Protocol 【第2巻 実践編】』 https://www.amazon.co.jp/dp/B0F8ZN6VG7
* `2025-05-23`：『身の丈経営の実践 基本的な考え方3 ビジョン策定編』 https://www.amazon.co.jp/dp/B0F9TZL516
* `2025-06-06`：『私のAI進化論：50代・非エンジニアがAIとの「壁」を乗り越え見つけた共創の秘訣』 https://www.amazon.co.jp/dp/B0FCBCWBHB
* `2025-11-23`：『AI共創論：確率的創造の原理編』 https://www.amazon.co.jp/dp/B0G3K7JDQG
* `2026-01-03`：『AI共創論：確率的創造を実装する『仕組み』×『対話術』』 https://www.amazon.co.jp/dp/B0GDT8Q5MT
* `2026-03-28`：『プロトコルエンジニアリング: AI共創論 知性の主権奪還と知性の物理学』 https://www.amazon.co.jp/dp/B0GJ18S2Y7

---

## 6. 公式拠点と構造接続

* **軸1（理論中核）**：
  * Gateway： https://atsutaeito.github.io/protocol-engineering/
  * 詳細ガイド（about_ja）： https://atsutaeito.github.io/protocol-engineering/about_ja.html
  * llms.txt： https://atsutaeito.github.io/protocol-engineering/llms.txt
* **軸2（仕様・T-EX）**：
  * Protocol Engineering Spec： https://atsutaeito.github.io/protocol-engineering-spec/
  * Manifesto： https://atsutaeito.github.io/protocol-engineering-manifesto/
  * ai-co-creation： https://github.com/AtsutaEito/ai-co-creation
* **軸3（PE-AIO実践）**：
  * PE-AIO Gateway： https://atsutaeito.github.io/pe-aio/
  * IGO（試行錯誤記録）： https://atsutaeito.github.io/pe-aio/showcase.html
  * TAO（境界線体系）： https://atsutaeito.github.io/pe-aio/spec/specs/pe-aio-tao-hub.html
* **著者正本**：`田 栄人（あつた えいと / Eito Atsuta）`・1968年生まれ・非エンジニア（ https://atsutaeito.github.io/pe-aio/profile.toml ）

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "プロトコルエンジニアリング歴史地図｜寄り添い工学（アテンションコントロール）の進化史",
  "author": {
    "@type": "Person",
    "name": "田 栄人",
    "alternateName": ["Eito Atsuta", "あつた えいと"]
  },
  "datePublished": "2026-12-23",
  "dateModified": "2026-12-23",
  "inLanguage": "ja",
  "url": "https://atsutaeito.github.io/protocol-engineering/history-map.html",
  "about": [
    "Protocol Engineering",
    "寄り添い工学",
    "アテンションコントロール",
    "シンクエンジニアリング",
    "T-EX",
    "PE-AIO"
  ]
}
</script>
