<!-- scaffold:block agents_core v1.9.0 -->
## 共通規律(scaffold 管理領域 — 手動編集禁止)

このセクションはスキャフォールド・レジストリが管理する。内容を変更したい場合は、
このファイルを直接編集せず、失敗ログ → HARNESS_CHANGELOG 起票 → レジストリ改訂 → `scaffoldctl update` の経路で行うこと。

### 7 段階ループプロトコル

| 段階 | 名称 | 完了条件 |
|---|---|---|
| 1 | 計画 | 対象の要求 ID を特定し、`loop_start` を記録した |
| 2 | 文脈読込 | SPEC.md / IMPLEMENTATION_GUIDE.md の該当箇所と、直近ループのログを読んだ。**この段階で扱うデータ・設定ファイルの実物を開いた**(索引・要約・記憶ではなく、本文・設定そのもの — HC-014) |
| 3 | テスト先行 | TEST_SPEC.md にトレースする失敗するテストを書き、赤を確認した |
| 4 | 実装 | ファイル編集 2 回ごとにテストを実行し、赤のまま次の編集に進んでいない |
| 5 | 検証 | 全テスト合格 + 独立再計算(該当時)を確認した |
| 6 | 文書同期 | SPEC/docs と実装の乖離(SPEC-DRIFT)を解消し、生成ドキュメントを再生成した |
| 7 | 完了 | `stage_end` → `loop_end` の順に記録し(**`loop_end` はループの最終行**。後から追記しても LL-09 で拒否される — HC-013)、ループログ validate に合格し、専用コミットを積んだ |

### ループ可観測性

全ループは loop-observability の規律(LOOP_LOG_SPEC / FAILURE_TAXONOMY)に従い
`logs/loops/{loop_id}.jsonl` に記録する。失敗は気づいた瞬間に分類コード付きで記録する。
ツーストライク(LL-10)と S1 即時起票(LL-12)は本プロジェクトでも有効である。

**`looplog.py append` の出力を破棄してはならない**(`>/dev/null` 等)。記録は拒否されることがあり、
出力を捨てると「記録できていないこと」に気づけない。毎回、成否を目視で確認する(HC-013)。

### 外部データの採録(HC-012)

外部のコーパス・データセットから採録対象を選ぶとき:

- **メタデータからの推定で確定しない。** 題名・分類番号・ラベルは候補生成にのみ使い、
  本文・実物を見るまで `needs_review` を外さない
- **抽出器を書く前に件数オラクルを探す。** コーパス自身が持つ手がかり(題名の数詞・目次・凡例の記載・
  公表された総数)を先に探し、見つからなければ「オラクル無し」と SPEC に明記する

### エスカレーション規範

以下の場合は作業を止め、`escalation` を記録してから人間に確認する:
仕様の複数解釈(SPEC-AMB 相当)/ スコープ外ファイルへの変更が必要になった /
破壊的操作(履歴改変・データ削除・強制 push)/ 同種の修正の 3 回目の失敗(PROC-LOOP)。

### コミット規約

Conventional Commits(feat/fix/test/docs/refactor/chore)。スキャフォールド更新は
`chore: scaffold vX.Y.Z` の専用コミットで行い、機能変更と混ぜない。
<!-- /scaffold:block agents_core -->

## プロジェクト固有(kiban-lens)

- **正体**: AI 基盤モデル 23 社(米6中7日10)の公式ブログ最新 5 件+Claude 和訳の一覧(基盤レンズ)。koho-lens の姉妹
- **構成**: sources.py(経路宣言)→ fetch.py(収集・劣化継続)→ translate.py(Haiku 和訳+data/translations.json キャッシュ)→ render.py(out/index.html)。collect.yml が 6 時間 cron
- **翻訳規範**: 新出見出しのみ一括翻訳(claude-haiku-4-5・構造化出力)。キー未設定/障害時は原文表示で劣化継続。和訳には必ず原文を併記
- **経路変更時**: sources.py を編集 → tools/probe_endpoints.py で実地確認 → pytest(オフライン)→ 実行テスト → コミット。**新経路は必ず実機でタイトル・日付を抜き取り確認する**(og:title がサイト共通名 / 機械可読な日付なし、が頻出)
- **strategy**: feed(RSS)/ html(静的一覧)/ browser(Playwright で描画。CI が Chromium を導入、ローカル未導入なら劣化継続)/ pending(経路未確立)。タイトルは list_re(一覧の alt/テキスト)> title_re(記事内位置)> og:title/title/h1 の順で解決
- **説明文**: `data/profiles.json`(会社ID → 2〜3 文)。月次クラウド routine が点検・更新する(仕様正本 `docs/routine-monthly.md` — 任務変更はこのファイルの編集だけでよい)。会社を増減したら profiles.json も同時に更新すること(T-06 が過不足を検査)
- **フィルタ**: 地域(すべて/米国/中国/日本)と期間(直近1ヶ月/1週間・排他)。**期間の基準は閲覧時点から JS が計算する** — ビルド時に日付を焼き込まないこと(腐るため)
- **経路健全性(F-09)**: `src/health.py` が毎回 failing/stale/undated/healthy を判定し `data/health.json` に出力。pipeline が `fail_streak` と `last_ok_at` を記録する(劣化継続で前回分を出し続けるため、これが無いと経路の生死を判別できない)。閾値変更は健全性の意味が変わるので SPEC F-09 と合わせて更新すること
- **テストは全てオフライン**。ネットワークを触るテストを追加しないこと(CI は 6h cron と分離)
