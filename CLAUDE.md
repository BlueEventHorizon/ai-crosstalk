# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 厳守事項

**Claude Code / Codex CLI の仕様・規約・配置・discovery・フラグ等について発言する前に、必ず公式資料を確認すること。** 記憶や推測で答えてはならない。

確認方法:

- **Claude Code 関連** (hooks / slash commands / MCP / settings / IDE integration / sub-agents / plugins / cross-session messaging 等): `claude-code-guide` agent を Agent ツールで起動する (WebFetch / WebSearch / Read を持つ専用 agent)。agent の引用は WebFetch 経由の要約なので、結論に使う箇所は下記「原文で確認する」で裏を取る
- **Codex CLI 関連** (`.agents/skills/` discovery / AGENTS.md / CLI フラグ等): 公式 docs (<https://learn.chatgpt.com/docs/>、索引は <https://learn.chatgpt.com/docs/llms.txt>) を確認する。旧 `developers.openai.com/codex/*` は移転済み
- **原文で確認する**: WebFetch はページを要約モデルに通した結果を返すため、原文引用の根拠にしない。各ページの Markdown 版 (Claude Code: `https://code.claude.com/docs/en/<page>.md`、Codex: `https://learn.chatgpt.com/docs/<slug>.md`、索引は各 `llms.txt`) を `curl` で `.claude/.temp/` に取得し、Read / grep で読んで引用する。取得時に 404・リダイレクトが出た参照 URL は、その場でリポジトリ内の記述も更新する

公式資料を未読の状態で「Codex は〜を読まない」「Claude Code の規約は〜」のような断定をしてはならない。読んだうえで該当箇所を引用すること。

## 構成の不変条件

- marketplace (`.claude-plugin/marketplace.json`、name `ai-crosstalk`) は `crosstalk` プラグイン 1 つだけを `source: "./crosstalk"` で配布する。リポジトリ直下には docs や CI など、プラグイン以外のファイルもあるため、`source: "./"` にしない（ルート全体がプラグインのキャッシュにコピーされてしまう）
- プラグインのルートは `crosstalk/`（`crosstalk/.claude-plugin/plugin.json`）。スキルは `crosstalk/skills/crosstalk/SKILL.md`。`plugin.json` にスキルを列挙しない（`skills/` はデフォルトで探索される）
- 配布物（`crosstalk/` 配下）から、開発リポジトリの文書（要件 ID、設計 ID、ADR、Issue 番号）を参照しない
- `crosstalk/skills/crosstalk/scripts/` は Python 3 の標準ライブラリだけを使う
- 英語のファイル（`*.md`）が正本。日本語のファイル（`*.ja.md`）は訳であり、英語版を変えたら同じ変更の中で日本語版も直す

## バージョン

- `crosstalk/.claude-plugin/plugin.json` の `version` と、marketplace の `plugins[].version` を一致させる。marketplace 自体の版は `metadata.version`。対象と同期の規則は `.version-config.yaml` にある
- `version` を上げない限り、既存の利用者には変更が届かない。リリースのたびに上げ、`CHANGELOG.md` に記録する

## よく使うコマンド

```bash
# crosstalk の単体テスト
cd crosstalk/skills/crosstalk/scripts && python3 -m unittest discover -s tests -t .

# manifest の検証
claude plugin validate . --strict
claude plugin validate ./crosstalk --strict
```

## 設計ドキュメント

- `docs/specs/crosstalk/requirements/` — 要件定義書 (APP-003, FNC-014〜017, SEC-001)
- `docs/specs/crosstalk/design/` — 設計書 (DES-011) と ADR (ADR-012〜014)
- `docs/specs/crosstalk/verification_log.md` — 実機での検証記録（当時の記録であり、リポジトリ名 `meta-plugin` 等は書き換えない）

<!-- FORGE_ONBOARDING_START hash=3ee257d5ddc2 -->

> このブロックは forge の onboarding スキルが生成する。手で編集しない（次回実行で上書きされる）。
> `${CLAUDE_PLUGIN_ROOT}` は forge プラグインの配置先を指すプレースホルダであり、この文脈では実パスに解決されない。実体を読むには onboarding スキルを起動する。
> forge はこのブロックの範囲だけ CLAUDE.md を利用している。ブロックの外側はプロジェクトの所有物。

## forge SSOT の定義

- SSOT とは「真理が単一」であることではなく、ある関心事について「変更と不整合を収束させる先が一意」であること。正本は絶対的な真理ではなく、反証されれば更新される循環の現在値である。

## forge 文書規範

- 文書内に「改定履歴」「変更履歴」等の履歴セクションを置かない。履歴は CHANGELOG と git 履歴が持ち、設計判断の変更は ADR に記録する
- 「関連文書」等のリンク集セクションを置かない。必要でない参照は書かない。書かなければ本文が理解・検証できない参照だけを `[表示名](相対パス)` 形式で書く
- 要件（What）と設計（How）の境界は「ユーザーマニュアルに書く内容か」で判定する。ただし決定済みの「設計」「実装」は要件として記載されることもある。
- 設計中に要件定義書に無い必要が判明したら設計を止める。要件へ戻す場合も、戻せず設計書に書く場合も、ユーザーの承認を得る。後者は承認を ADR に記録し、設計書の当該節からリンクする
- 未確定の定量値を推測して書かない（TBD とする）。責務分割・境界・依存方向などの構造品質を数値目標に翻訳しない
- 実装・設計・命名を変えて文書と乖離が生じたら、同じ変更の中で文書も直す
- ADR に仕様・ルールの本文を写さない（真実源が 2 つになる）。ADR を根拠に提案を見送るときは、棄却理由の前提が今も成立するかを確かめ、根拠にした ADR ID を添える。ADR の節番号は変えない
- 新規の文書 ID（REQ- / DES- / ADR- 等）を手動で採番しない（採番スキルを使う。並行ブランチでの ID 衝突を防ぐ）
- 差分開発型と判定した文書には、一時マーカー（frontmatter の `feature_type: temporary-feature`）を付ける。判定は要件定義書・設計書それぞれで行い、両方に付くとは限らない（要件定義書が差分開発型なら設計書にも付く。要件定義書が差分でなくても、設計が既存の設計書を変えるなら設計書だけに付く）

## forge 実装規範 [MANDATORY]

- 読まずに書き始めない。必読文書・検索でヒットした文書は、見出しや部分読みで済ませず本文を読む。調査は「該当なし」も記録し、未調査と区別できるようにする
- 推測で埋めない。仕様・設計に無い値を空想（類似からのコピー・「よくある値」）で実装しない。重要な仕様が未定義なら実装を止めて報告する
- 実装で同じ役割のものを並べない。作る前に既存資産を探し、使えるものは使う。合わないものは直すか置き換える（整合のための削除は必要な労力である）。兄弟機能で確立されたパターンを壊さない。スコープ境界や影響範囲の狭さを口実に、同種の実装を並列に新設しない
- 設計は既存の実装に合わせず、要件から組み立てる。既存の実装をどう修正・削除・統合・分割するかは、設計ではなく実装戦略書が決める
- 複数箇所から参照される共用部品を、1 箇所の都合のために書き換えない
- 実装の修正に伴い要件定義書・設計書の変更が必要になるなら差分 feature を使う（「バグ修正だから」等の変更の名目で判定しない）。実装期間中は旧仕様ファイルを書き換えず、新規ファイルへ切り出す
- 修正の検証は変更を反映した実体で行う。変更前の状態で得た結果を根拠に「直った」と判断しない。改名・語彙改訂・大規模な書き換えの後は、改名した識別子だけでなくその別名・形式の呼び名も検索し、検索語と範囲を残してから完了とする
- 「理論上あり得る」だけを根拠にした防御実装・投機的対策を積み増さない。この抑止を適用してよいのは投機的な防御の類型だけであり、判定に迷う指摘は通常どおり修正対象として扱う

## forge 機密情報 [MANDATORY]

- 認証情報・秘密鍵・資格情報を含む接続文字列・実在する個人の情報・内部ネットワーク情報をリポジトリに含めない
- commit された秘密は削除しても漏洩として扱う。修正は該当する秘密の失効・再発行を伴う
- 例示に実在の値を一部改変したものを使わない（公式の例示値・明白なプレースホルダを使う）。混入かどうか判断に迷う値は混入として扱う
- 検出した秘密の実体を報告・所見・ログに書き写さない。種別・位置・先頭数文字までに留める

## forge プロジェクト文書

- プロジェクトルール文書の参照には `query-db-rules` SKILL を使う
- プロジェクトルール文書の更新後には `update-db-rules` SKILL を使う
- プロジェクト仕様の参照には `query-db-specs` SKILL を使う
- プロジェクト仕様の更新後には `update-db-specs` SKILL を使う

## forge 重要規約

- **実装・文書改編に着手する前に `/forge:query-forge-rules`・`/forge:query-db-rules` で関連する原則・ルールを特定して読む**（スキル経由の作業は各スキルの調査 Phase がこれを担う。会話直の作業でも省略しない）
- **ルールはルール文書管理**: コンテキスト肥大化防止のため、CLAUDE.md にルールを詰め込まないことを推奨する
- **一般の作業で CHANGELOG.md・version 関連ファイルを編集しない**。リリースコミットでまとめて更新（`/forge:update-version` を使う）
- **`.toc_work/` 等の消えるべき一時物は `.gitignore` に入れない**。残存が `git status` に untracked として出ることで異常を検知できる
- セマンティック検索とは、字句の一致ではなく意味に基づいて文書を選ぶ検索であり、実現手段（ベクトル類似度か LLM による読解か）は問わない
- query-db-xxx SKILL はセマンティック検索であり、ワード一致検索（grep）ではない。**取りこぼしを出さないこと（false negative 厳禁）を規約として検索する**ため、意味的に近い文書を広く拾って返す。最終的に何を読むかは、何を求めて検索したかを知っている検索の実行主体が判断する
- doc-advisor のフロントマターを持つ文書を編集したら、`/doc-advisor:write-frontmatter --paths <編集した文書>` で再生成する。`Edit` / `Write` で直接書き換えてはならない（`body_hash` の打刻・値域検証・マージ規則は script の責務であり、手書きでは信頼されないフロントマターになる）。**編集した本人がその場で書いておく**。信頼できるフロントマターが原本にあれば、後日 `update-db-rules` / `update-db-specs` が走るときに AI 抽出が省かれ、索引が高速に作られる（信頼できなければ AI 抽出へフォールバックする）
- **forge plugin の script は、対応する SKILL.md が明示的に「直接呼び出す」と指示しているもの以外は直接実行しない**

<!-- FORGE_ONBOARDING_END -->
