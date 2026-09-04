pgRouting Workshop（"FOSS4G routing with pgRouting"）の日本語翻訳を 7.7% から 100% にし、
upstream にマージされるまでの作業記録です。**対象期間: 2026-07-14 〜 2026-08-31**。

## 目次

1. [30 秒サマリ](#1-30-秒サマリ)
2. [タイムライン](#2-タイムライン)
3. [出発点で分かっていたこと](#3-出発点で分かっていたこと)
4. [翻訳方針（2026-08-02 確定・ユーザー承認済み）](#4-翻訳方針2026-08-02-確定ユーザー承認済み)
5. [実行体制](#5-実行体制)
6. [自動検証ツール（tmp/ に自作）](#6-自動検証ツールtmp-に自作)
7. [技術的に効いた発見](#7-技術的に効いた発見)
8. [章別の実績](#8-章別の実績)
9. [レビュー（CL-7）の裁定統計](#9-レビューcl-7の裁定統計)
10. [最終検証（Task 23 / 24）](#10-最終検証task-23--24)
11. [upstream への提出（2026-08-21）](#11-upstream-への提出2026-08-21)
12. [公開と Weblate 同期](#12-公開と-weblate-同期)
13. [副産物 — 英語原文側の欠陥](#13-副産物--英語原文側の欠陥)
14. [残課題](#14-残課題)
15. [成果物マップ](#15-成果物マップ)
16. [振り返り — 効いた判断](#16-振り返り--効いた判断)


- 対象: [pgRouting/workshop](https://github.com/pgRouting/workshop)（"FOSS4G routing with pgRouting" 教材、Sphinx + CMake）
- 成果: **全 26 カタログ 1,461 メッセージを日本語 100%（fuzzy 0 / 未翻訳 0）**
- 反映: upstream PR [#284](https://github.com/pgRouting/workshop/pull/284) が `develop` にマージ（2026-08-20）
- 公開: https://workshop.pgrouting.org/dev/ja/index.html
- 作業者: Ko Nagase（`sanak`） / 実装補助: Claude Opus 5（全コミットに `Assisted-by:` トレーラ）

---

## 1. 30 秒サマリ

| 指標 | 着手前（2026-07-14） | 完了後（2026-08-05） |
|---|---|---|
| 全メッセージ数 | 1,461 | 1,461 |
| 翻訳済 | 113（7.7%） | **1,461（100%）** |
| fuzzy | 14 | **0** |
| 未翻訳 | 1,334 | **0** |
| `locale/ja` に存在するカタログ | 10 / 26 | **26 / 26** |

Phase 2 で新規に訳したのは **1,171 ユニット・25 カタログ**。残りは既訳 113 件（用語是正のみ）＋ fuzzy 14 件（解消）＋ `basic/graphs` 163 件（先行して完訳済み）。

---

## 2. タイムライン

| 日付 | 出来事 |
|---|---|
| 2026-07-14 | 現状調査。`tmp/` にハンドオフパッケージ（README / plan / targets / glossary / progress）を作成。**「翻訳精度と glossary の方針が未確定」を理由に中断** |
| 2026-07-16 | 試行的に `basic/graphs`（163 件）を翻訳。ただし成果は `tmp/` 内のみで Git にも Weblate にも未反映（消失リスク） |
| **2026-08-02** | **方針確定日**。訳語・表記ルール 6 件をユーザー承認。`tmp/glossary-ja.md` 改訂、`tmp/check_terms.py` 実装、`basic/graphs.po` の用語違反 23 件を是正 |
| 2026-08-03 | 実装計画（Task 1〜24）を策定し承認。Phase 1（Task 1〜5）実行、フォーク内 PR #1 作成 |
| 2026-08-03〜05 | Phase 2（Task 6〜22）= 章ごとの逐次翻訳。1 章 = 1 コミット |
| 2026-08-05 | Task 23（全 25 ページの視覚・構造検証）→ Task 24（最終検証）→ **フォーク内 PR #2 作成。翻訳 100% 到達** |
| 2026-08-05 深夜 | フォークの GitHub Pages でプレビュー公開（レビュー用） |
| **2026-08-21**（JST） | `develop` 直上へリベース → **upstream `pgRouting/workshop` へ PR #284 を提出 → CodeRabbit 指摘 5 件を検証 → マージ → 本番サイトに日本語版が公開** |
| 2026-08-21 | Weblate 側の翻訳率が古いままの原因を特定し、PR #277 でメンテナに `[Update]` 実行を依頼 |
| 2026-08-31 | 英語コンテンツをローカル（pgRouting 4.0.1）でフルビルド検証し、**原文側の欠陥 3 件 + 4.x 非互換 1 章**を記録 |

---

## 3. 出発点で分かっていたこと

1. **既存の日本語は 7.7% しかなく、しかも 8 ヶ月間止まっていた。** 翻訳の source of truth は OSGeo Weblate だが、`locale/ja` への Weblate コミットは 2025-12-16 が最後だった。
2. **26 章中 16 章は Weblate 上で ja が未定義（404）。** 当初はこれが最大のブロッカーで、「メンテナに ja を有効化してもらう」ことがクリティカルパスだった。
3. **最新 POT を取り込むと既訳が一部失効する。** Weblate 上の「翻訳済 118」は最新 POT では 113 に減り、fuzzy は 12 → 14 に増えた（＝原文ドリフト）。既訳章も再レビューが必要だった。

### 反映経路の判断（2026-08-03）

Weblate 経由の反映は **Cloudflare による匿名アクセス遮断 + 権限 2 種（`translation.upload` と ja 有効化）** が必要で、こちらの努力だけでは前に進まない。そこで **「Git 上で 100% にしてから PR で入れる」** 方式に切り替えた。この判断で「Weblate の ja 有効化」がクリティカルパスから外れ、作業が動き出した。

---

## 4. 翻訳方針（2026-08-02 確定・ユーザー承認済み）

すべて **「workshop の既訳を踏襲する」** という一貫した基準で選んだ。

| # | ルール |
|---|---|
| 1 | `routing` → **ルート検索**（「経路探索」「ルーティング」は不可） |
| 2 | カタカナ語末尾の**長音は省略**（レイヤ / サーバ / パラメータ / ユーザ / ベクタ / フィーチャ / クエリ）。例外＝トポロジー・メモリー・データ・キー |
| 3 | 既訳の扱いは **fuzzy 修正 + 用語統一まで**。訳文の良し悪しには踏み込まない |
| 4 | 国連 SDGs の目標名は**外務省・国連広報センターの公式訳**（17 件の対訳表を作成） |
| 5 | GUI の UI ラベル（`:menuselection:` の中身、`*Login*` 等）は**原文維持** |
| 6 | `column` / `row` / `field` → **列 / 行 / フィールド** |

加えて **マークアップ保持ルール**（散文だけ訳し、RST 参照・インラインコード・置換参照 `|place_1|`・CMake プレースホルダ `@PGR_WORKSHOP_CITY@`・SQL・URL は 1 文字も変えない）を最重要ルールとした。崩すと Weblate の checks が落ち、Sphinx ビルドも壊れるため。

同一 `msgid` はカタログを跨いでも同じ訳にする（後述の「splits チェック」で機械的に担保）。

---

## 5. 実行体制

計画を 24 タスクに分解し、2 フェーズで進めた。

### Phase 1（Task 1〜5）— 土台づくり。サブエージェントに委譲

| Task | 内容 | 結果 |
|---|---|---|
| 1 | ビルド環境の確認とビルド時間ゲート | `html-ja` フルビルド 17.5 秒。`py-env` が壊れていたため再構築 |
| 2 | 26 カタログを `locale/ja` に配置（`locale-ja` ブランチ） | 翻訳済 276 / fuzzy 14 / 未翻訳 1,171。**`basic/graphs` 163 件を Git に保全**（消失リスク解消） |
| 3 | 既知の用語・markup 違反 5 件を修正 | 2 ファイル・5 行のみの変更 |
| 4 | fuzzy 14 件を解消 | 5 ファイル・14 挿入 28 削除 |
| 5 | 視覚確認 + フォーク内 PR #1 作成 | 25 ページを en と突き合わせ |

各タスクの後に **task-reviewer サブエージェントによるレビュー**を挟み、Critical / Important は 0 件で通過。

### Phase 2（Task 6〜22）— 章ごとの翻訳。**コントローラ（メイン会話）が逐次実行**

ユーザーの明示指示により、**下訳をサブエージェントにさせなかった**。理由は訳の一貫性 — 章をまたぐ用語のブレは、後から機械的に直せないため。サブエージェントに任せたのは以下 2 つだけ。

- **CL-7（HTML レビュー）**: Sonnet の読み取り専用エージェントが、ビルド済み HTML を en と比較して指摘を上げる
- **機械工程**（JSON 生成 → 適用 → 検証 → ビルド）: 訳文が確定した後の定型作業のみ。専用の指示書 `mech-brief-generic.md` を作り「訳文を 1 文字も変えるな / `.po` を手編集するな / `git clean` 厳禁」を明記

### 章ループ手順（CL-1 〜 CL-8）

1 章あたり以下を回し、**1 章 = 1 コミット**とした。

```
CL-1  glossary + term-decisions.md を読む（先行章の裁定を必ず引き継ぐ）
CL-2  未翻訳 msgid を抽出、先行章と共有する msgid を洗い出す
CL-3  章ファイル tmp/chapters/ch_<name>.py に訳文を書く
      → polib で msgid を実ファイルから抽出し、訳文リストと zip して JSON 生成
        （手書き JSON は msgid の写し間違いを生むため Task 7 で方式変更）
CL-4  apply_translations.py で .po に適用（msgid 不変・fuzzy 除去）
CL-5  機械検証 4 本 + splits チェック
CL-6  make html-ja でビルド（Sphinx WARNING 0 が条件）
CL-7  Sonnet サブエージェントが HTML をレビュー → コントローラが採否を裁定
CL-8  裁定を term-decisions.md に記録してコミット
```

---

## 6. 自動検証ツール（`tmp/` に自作）

`msgfmt -c` は **構文しか見ない**ため、`` ``ways`` `` → `` ``way`` `` の書き間違いや `|place_1|` の欠落を素通りさせる。そこで検査を 4 本立てにした。

| ツール | 検出するもの |
|---|---|
| `msgfmt -c` | `.po` の構文エラー |
| `tmp/check_terms.py` | 用語規則違反（禁止表記 15 組）+ markup トークンの保全（msgid と msgstr でトークン集合が一致するか） |
| `tmp/check_rst.py` | msgstr を docutils でパースし、**msgfmt を通ってしまう壊れた markup** を検出 |
| `tmp/check_spacing.py` | 日本語とラテン文字の間の半角スペース欠落 |

補助ツール:
- `tmp/gen.py` — 章ファイル → 訳文 JSON（件数 assert + スポットチェック付き）
- `tmp/apply_translations.py` — msgid 不変で msgstr のみ充填。fuzzy と偽 `python-format` フラグを除去
- `tmp/rescue-check.py` — カタログ差し替え時に既訳が落ちていないかの救済チェック

さらに **全 26 カタログ総当たりの splits チェック**（同一 msgid が 2 通りに訳されていないか）を毎章実行した。期待値は **1**（後述の意図的な例外のみ）。

### 恒常的な偽陽性（0 にはできない — これが期待値）

- `check_terms.py` の markup 違反 **2 件** — `general-intro/overview` の原文先頭に余分なバッククォートがある
- `check_rst.py` の警告 **4 件** — `osgeolive` の `::` で終わる msgid（リテラルブロック本体が別 msgid にあるため docutils が必ず警告を出す）

Task 24 では計画の「exit 0」という期待値の側を修正して合格とした。

---

## 7. 技術的に効いた発見

### 7-1. reST インライン markup と日本語の隣接（Task 9 で決着 — 全章共通ルール）

reST は、インライン markup の**終了文字列の直後**が空白か句読点類でないと markup として認識しない。日本語の助詞はどちらにも該当しないため、`**一方通行**の道路` と書くと **生の `**` が表示される**。

```
NG:  **一方通行**の道路          → <strong> にならず ** が生表示
OK:  **一方通行**\ の道路        → エスケープ空白（表示されない）
```

半角スペースでも markup は成立するが、日本語として不要な空白が見えるため `\ ` を採用。原文側にも `CO\ :sub:`2`\  emissions` という同じ手法の前例があった。

### 7-2. 全角開き括弧 `（` は markup の直後に置けない（Task 10 で発見）

docutils の判定は非対称で、終了文字列の直後に許されるのは**閉じ**括弧類・句読点のみ。`（` は開き括弧（Ps）なので使えない。

```
NG:  ``length``（メートル単位）   → 生の ``length`` が HTML に出る
OK:  無向 (``undirected``) です    ← 標準形として採用
```

**`msgfmt -c` も `check_terms.py` もこの崩れを検出できない**（構文もトークン数も正しいまま、Sphinx も警告なしで通る）。検出できるのはビルド後 HTML の grep だけ。そこで毎章のビルド後に以下を必須化した。

```bash
H=build/docs/_build/html/ja/<cat>/<name>.html
grep -o '\*\*[^*]*\*\*' "$H" | wc -l   # 0 が正常
grep -o '``[^`]*``'     "$H" | wc -l   # 0 が正常
grep -c 'system-message' "$H"          # 0 が正常
```

### 7-3. 章内相互参照は英語のまま維持する（全章共通ルール）

`` `Exercise 1: Get the nearest edge`_ `` のような章内参照は msgstr でも英語のまま残す。実験で「訳すと不可能」と実証した:

1. `check_terms.py` が参照トークンを**文字列一致**で照合するため、中身を訳すと違反になる
2. 既訳・レビュー済みの `basic/graphs.po` も英語のまま残している
3. Sphinx は**原文ラベル**でリンクを解決する。目次・バックリンク側は訳された見出しを表示するので、読者が見る主要な導線は日本語になる

### 7-4. `git diff | grep '^[-+]msgid'` は msgid 不変チェックに使えない

polib が保存時に長い msgid を `msgid ""` + 継続行へ**再ラップ**するため、内容が同一でも行差分に現れる（Task 7 で実際に 4 行検出 → 論理的には完全一致）。gettext は隣接文字列リテラルを連結するので両形式は同じ文字列。**polib で msgid 集合を比較する**方式に是正した。

### 7-5. `general-intro/osgeolive.po` は死んだカタログだった（Task 18）

計画の前提が崩れた例。このカタログは独立ページとして描画されず、実体は `appendix/osgeolive` 側。Task 20 から前倒しで appendix 版を訳し、general-intro 版へ verbatim コピーする形に組み替えた。

### 7-6. その他の環境事実

- **Playwright MCP は `file://` をブロックする** → `python3 -m http.server 8791` 経由で配信して確認
- `grep -o '<h1>[^<]*'` は常に空を返す（`<h1>` 直後が `<a>` タグ）→ 「未翻訳」と誤診する
- ビルド中の psql `already exists` 系 ERROR は無害
- **言語バーは生成されていない** — `CMakeLists.txt` の `INSERT_INTO_MAP` が定義する `LangMap_<code>` を読む側がリポジトリ内に存在しない（旧レイアウトの残骸）

---

## 8. 章別の実績

Phase 2 で新規に訳した 1,171 ユニットの内訳。

| カテゴリ | カタログ | 件数 |
|---|---|---|
| basic | data 28 / withPoints 114 / sql_function 98 / vehicle 90 / pedestrian 88 | **418** |
| un_sdg | introduction 86 / sdg3-health 158 / sdg11-cities 71 / data 66 / sdg7-energy 52 | **433** |
| general-intro | osgeolive 46 / introduction 29 / overview 19 | **94** |
| interactions | chapter-9 40 / chapter-10 13 / chapter-11 14 | **67** |
| appendix | osgeolive 55 / appendix-3 14 / appendix-2 11 / appendix-4 5 | **85** |
| advanced | chapter-12 46 | **46** |
| examples | hanoslav 11 / boost_dijkstra 7 / wiki_example 4 | **22** |
| index | index 6 | **6** |
| **合計** | **25 カタログ** | **1,171** |

最大は `un_sdg/sdg3-health`（158 件）、`basic/graphs`（163 件）は Phase 1 以前に完了済み。

---

## 9. レビュー（CL-7）の裁定統計

Sonnet サブエージェントによる HTML レビューを全章で実施。裁定内訳は **採用 8 / 不採用 12 / 指摘なし 8 章**。

不採用の主な理由は 3 つに集約される。

1. **psql 実行結果が日本語に見える件** — ローカル macOS の psql が `ja_JP` ロケールで動いた副産物。en 版 HTML にも同じ日本語が入っていることを grep で確認済み。en/ja とも同一の `data.txt` を literalinclude しており、CI（Ubuntu / C ロケール）は無影響。**JA 固有でも翻訳の欠陥でもない**
2. **単一バッククォートの参照トークン** — verbatim 保持が恒久ルール（7-3）
3. **既訳の訳文品質** — 方針 3 により踏み込まない

採用した代表例:
- `extension` の既訳「拡張」→「拡張機能」（`check_terms.py` にルールが無く機械検出できなかった真の抜け）
- 「`departure` 地点の緯度。」→「出発地点 (`departure`) の緯度。」（トークンを保ったまま自然な日本語にできる）

裁定の根拠はすべて `tmp/term-decisions.md`（916 行）に記録した。**不採用にした指摘とその理由も記録している**ため、後続章で同じ指摘が来ても即座に裁定できる。

### 意図的に許容した唯一の「訳の割れ」

`Prepare the database` のみ 2 通りの訳を許容（ユーザー裁定: 節見出しは章内の文体一貫性を優先）。

- `basic/data.po` → **データベースの準備**（この章は名詞句の見出し）
- `un_sdg/sdg11-cities.po` → **データベースを準備する**（この章は動詞形の見出し）

splits チェックの期待値が `1` なのはこのため。2 以上なら新規の割れとして失敗扱いにした。

---

## 10. 最終検証（Task 23 / 24）

- `rm -rf build/docs/doctrees` からの完全再ビルド → `build succeeded` / **Sphinx WARNING 0**
- 26 カタログすべて `msgfmt --statistics` が **1,461 translated / 0 untranslated / 0 fuzzy**
- **全 25 ページの ja / en 構造比較を 13 指標で実施**（h1/h2/h3・reference internal/external・img・cite・code・table・system-message・生の `**`・生の バッククォート・生の `|subst|`）→ **構造差のあるページ 0**
- 全 25 ページの `<h1>` が日本語（英語のまま残るページ 0）
- msgid 不変を polib の集合比較で確認 → 25 ファイル identical
- 変更されたのは `locale/ja/` 配下のみ。`.mo` や `tmp/` の混入なし
- `locale/pot` は upstream とバイト単位で一致（**原文ドリフトなし**）
- Playwright で 7 ページの視覚確認（レイアウト・表のはみ出し・画像・日本語フォント・コードブロックへの日本語混入なし）

**push 前の必須確認**: `gh workflow list --all` で **`Update Locale` が `disabled_manually`** であること。このワークフローだけが `on: push` + `contents: write` で msgmerge 結果をブランチへ push し返してくる（`--all` を付けないと disabled は表示されない）。

---

## 11. upstream への提出（2026-08-21）

### リベースの知見

フォーク内の PR #1 / #2 は役目を終えたと判断し、**`update-locale-ja` を `develop` 直上に一本化**して upstream に 1 本の PR として出した。

- **develop 側の ja カタログは陳腐化していた**（Weblate 管理で `POT-Creation-Date: 2024-12-16` のまま）。こちらは `make locale` で再生成した 2026-06-25 POT 由来。したがって **`.po` の衝突は原則こちら側を採用でよい**
- 実際に 7 ファイル・3 ステップで衝突したが、**すべてヘッダメタデータと改行位置の差で、訳文の競合はゼロ**。解決後の ja ツリーはリベース前と 1 バイト差なし
- **`--ours` / `--theirs` は直感と逆**: rebase 中の `--theirs` = いま適用中の自コミット側（翻訳を守りたいならこちら）
- **日時保持は 2 箇所必要**: rebase に `--committer-date-is-author-date`、さらに `--exec` 内でも `GIT_COMMITTER_DATE` を明示（`--amend` は別プロセスなので rebase のフラグが効かない）
- トレーラ一括付与は `git rebase --exec '... git commit --amend --no-edit --trailer "Assisted-by=..."'`
- `git config rerere.enabled true` を事前に入れると同型衝突の再解決が効く
- **`git rebase --continue` の罠**: 衝突解決後の `--continue` が一度空振りすると git が `REBASE_HEAD` を破棄し、ステージ済み変更の帰属を判断できなくなる。復旧は `.git/rebase-merge/done` 末尾の `pick` 行から元 SHA を取り、`git diff --cached <SHA> -- <ステージ済みパスのみ>` で一致確認してから `git commit -C <SHA>`（**全ツリー比較すると必ず不一致になるのでパス限定が必須**）

結果: **31 コミット**（26 カタログの翻訳 + `CMakeLists.txt` の `WORKSHOP_LANGUAGES_TRANSLATED` に `"JA"` 追加）。バックアップ枝 `backup/pre-rebase-20260821` / `update-locale-ja-20260805` を確保したうえで実行。

### CodeRabbit の指摘 5 件

| # | 指摘 | 実態 | 判定 |
|---|---|---|---|
| 1 | appendix-2 の `trust` 認証はセキュリティ上不適切 | 原文 `appendix-2.rst:50-62`。develop と 1 文字も違わない既存記述 | PR 外 |
| 2 | 7 カタログのヘッダ `#, fuzzy` とプレースホルダ | 実際は 22/26 に存在。ただし**実害ゼロ** | 任意 |
| 3 | `pgr_costMatrix` → `pgr_dijkstraCostMatrix`、`vehile_net` → `vehicle_net` | 原文 `graphs.rst:718,729` の既存誤記 | PR 外 |
| 4 | `oms2pgrouting` → `osm2pgrouting` | 原文 `pedestrian.rst:28` の既存誤記 | PR 外 |
| 5 | `pgrdrivingDistance` → `pgr_drivingDistance` | 原文 `sdg3-health.rst:551` の既存誤記 | PR 外 |

指摘 2 は 3 系統で実害なしを実測（`msgfmt --statistics` は fuzzy 0 と報告 / babel は `use_fuzzy=False` でも全エントリを `.mo` に出力 / ビルド済み HTML に日本語が出ている）。**`#, fuzzy` はヘッダエントリ（`msgid ""`）に付く場合だけ意味が違う** — 本文エントリなら訳が破棄されるが、ヘッダは常に出力対象として特別扱いされる。

指摘 1/3/4/5 は **CodeRabbit が msgid 経由で既存の原文欠陥を拾ったもの**。CodeRabbit の提案どおりに原文を直すと **msgid が変わって全言語のカタログで該当エントリが obsolete 化する**（`pgrdrivingDistance` は es・sv 両方のカタログにも存在することを実測）。翻訳 PR を原文修正 PR に変質させ、他言語の翻訳を壊すため、別 issue へ分離する方針とした。

→ **2026-08-20 16:57 UTC に `develop` へマージ**（merge commit `ace8c917`）。CI（`Build (apt)` / `Build (source)`）は push 起因・PR 起因の 2 ラン とも pass。

---

## 12. 公開と Weblate 同期

### サイト反映

マージ後、`gh-pages` の `fb9f0620` として `dev/ja` が配置され、日本語版が公開された。

**https://workshop.pgrouting.org/dev/ja/index.html**

ただしトップページから辿れない。理由は 3 つ重なっている。

1. `gh-pages` のルート `index.html` は**手書きの静的 HTML**で、`dev/` を一切リンクしていない（リンク先は 0.5.2 〜 3.1 のリリース版のみ）
2. Hiroshima 版（3.2.0）は `main` へリリースされておらず、`dev/` が唯一の公開場所
3. `dev/index.html` は `<meta http-equiv="refresh">` で**英語版へ無条件リダイレクト**する

`CMakeLists.txt` の `WORKSHOP_LANGUAGES_TRANSLATED` に `"JA"` を足した時点で JA の既定が ON になるため、`website.yml` が `-DJA=ON` を渡していなくてもビルド対象には入る（この点は事前に懸念していたが CMake のロジックで解消されていた）。

### Weblate 側

Weblate の翻訳率が低いままなのは、**Weblate のチェックアウトがマージをまだ取り込んでいない**ため。Weblate は `osgeoweblate` fork から `develop` へ PR を出す構成で、最後の同期は PR #277（`1699670b`）まで。

リポジトリ側は完全に正しい状態であることを実測で確認した。

- POT テンプレートに対して **1,461 / 1,461 = 100%**
- テンプレートにあって ja に無い msgid = **0 件**
- ja にだけある 63 件はすべて `#~` の obsolete エントリで翻訳率に影響しない

→ **msgmerge アドオンによる翻訳消失は起きない**（POT と ja の msgid 集合が完全一致しているため fuzzy 化するエントリが発生しない）。PR 本文では「日本語コンポーネントのロック」を提案していたが、実務上はロックなしで更新して問題ない。

必要な操作は `[Operations]` → `[Repository maintenance]` → `[Update]`。この権限が無いため、PR #277 上でメンテナ（Vicky Vergara）に依頼した。

---

## 13. 副産物 — 英語原文側の欠陥

### 翻訳中に見つかったもの（約 20 件）

動詞・冠詞の欠落、接続詞なしで繋がれた節、`nodded`（← `noded`）、`your`（← `you`）、`Do ...?` とすべきでない疑問文、本文と URL で綴りが食い違う `hanoslav` / `hansolav` など。

**この PR では意図的に直していない** — 原文を変えると msgid が変わり、全言語のカタログが obsolete 化するため。各章の裁定は `tmp/term-decisions.md` の「原文（英語）側の欠陥」節に記録済み。

### ローカル実行で判明したもの（2026-08-31、pgRouting 4.0.1 で検証）

いずれも **upstream 由来でビルドは exit 0・Sphinx 警告 0 のまま通る**ため CI では検出されない。

1. **`docs/scripts/basic/withPoints/withPoints.sql` の `route_withPoints.txt` ブロックが構文エラー** — 2 つ目の `pgr_findCloseEdges(` に点の引数が無く `UNION` も欠落（`b40168b8`, 2026-07-01 で混入）。結果 `route_withPoints.txt` は 0 バイトで、`docs/basic/withPoints.rst:167` が**空の実行結果**を載せる。さらに章全体の stderr が `2> warnings.txt` に集約されるため、この ERROR が別の場所（`withPoints.rst:292`）に紛れ込んで表示される
2. **`docs/examples/hanoslav.rst` が `docs/examples/boost_dijkstra.rst` の全文を重複して含む**（`hanoslav.rst:110-189` ≒ `boost_dijkstra.rst` 全体）。両方 toctree にあるので Boost の例が 2 回出る
3. **`docs/examples/wiki_example.rst` の期待出力が pgRouting 3.x 世代** — `pgr_dijkstra` one-to-one は 4.0 で `start_vid` / `end_vid` が加わり 6 → 8 列になるが、本文は 6 列のまま

**pgRouting 4.0 で削除された関数**: `pgr_createTopology` / `pgr_analyzeGraph` が `docs/advanced/chapter-12.rst` に残る。同章は SQL を実行しない章なのでビルドは通るが、**本文のコードは 4.x では動かない**。実行される SQL（basic / un_sdg）が使う関数はすべて 4.0 に存在する。

### 翻訳では対処できない既知の描画差分

- **画像の `:alt:` 値の中で置換参照が展開されない** — `basic/vehicle.html` に `|place_1|` `|place_3|`、`basic/sql_function.html` に `|ch7_place_1|` `|ch7_place_2|` が生のまま出る。docutils が `:alt:` の値で substitution を解決しない仕様で、**en 版と同数・同箇所**
- **Sphinx の smartquotes が言語ごとに挙動が違う** — `...` は en で `…`、ja では ASCII のピリオド 3 つ。`"..."` は en で丸引用符、ja では直線引用符

---

## 14. 残課題

| 項目 | 状態 |
|---|---|
| 原文欠陥 約 20 件 + ローカル検証で判明した 3 件の upstream issue 化 | 未着手 |
| Weblate 側の `[Update]` 実行（翻訳率の反映） | メンテナ依頼済み・待ち |
| 16 カタログの PO ヘッダ正規化（`Last-Translator` が sphinx-intl 既定値のまま、`Project-Id-Version` が Belém 3.0 / Auckland 3.1 / Hiroshima 3.2 で混在） | PR #284 では意図的に見送り（Weblate 管理下で同期時に上書きされるため） |
| 日本語版への導線（トップページ・言語バー） | 未着手。`gh-pages` への別 PR が必要 |
| `3.2/`（Hiroshima 版）としての正式リリース | メンテナ権限 |

---

## 15. 成果物マップ

### リポジトリに入ったもの

- `locale/ja/LC_MESSAGES/**/*.po` — 26 カタログ・1,461 メッセージ
- `CMakeLists.txt` — `WORKSHOP_LANGUAGES_TRANSLATED` に `"JA"` 追加

### `tmp/`（git 追跡外。**必須ツール置き場なので消してはいけない**）

| ファイル | 内容 |
|---|---|
| `README.md` | ハンドオフパッケージの入口 |
| `glossary-ja.md` | 訳語集 + markup 保持ルール（**翻訳前に必読**） |
| `term-decisions.md` | 章をまたぐ訳語の決定ログ・レビュー指摘の裁定（916 行） |
| `ja-translation-plan.md` / `ja-translation-targets.md` / `progress.md` | 計画・章別ターゲット・進捗 |
| `check_terms.py` / `check_rst.py` / `check_spacing.py` | 機械検証 3 本 |
| `gen.py` / `apply_translations.py` / `rescue-check.py` | 訳文適用ツール |
| `chapters/ch_*.py` / `translations/*.json` | 章ごとの訳文ソースと生成された JSON |
| `locale-preview/` | 初期調査時の非破壊コピー |
| `pr2-body.md` | PR 本文（英語） |
| `2026-*-*.txt` | 各セッションの会話ログ（20 本） |

### `.superpowers/sdd/2026-08-03-ja-translation-100/`（git 追跡外）

- `progress.md` — **Task 1〜24 の逐次台帳（156KB）**。各タスクの実測値・裁定・独立検証の記録
- `mech-brief-generic.md` — 機械工程の汎用指示書
- `task-*-brief.md` / `task-*-report.md` — 各タスクのブリーフとレポート
- `task-*.png` — 視覚確認のスクリーンショット

### 実行環境メモ

```bash
# Python は必ず venv のものを使う（システム python3 に polib は無い）
./py-env/bin/python3 tmp/check_terms.py <po>

# make / cmake は同一コマンド内で PATH を通す
export PATH="$PWD/py-env/bin:/opt/homebrew/bin:$PATH"
make -C build html-ja        # 約 20〜25 秒

# 視覚確認の前は完全再ビルド（Playwright MCP は file:// をブロックする）
rm -rf build/docs/doctrees && make -C build html-ja
cd build/docs/_build/html/ja && python3 -m http.server 8791
```

---

## 16. 振り返り — 効いた判断

1. **方針を先に固めてから訳し始めた。** 2026-07-14 の中断理由は「翻訳精度と glossary の方針が未確定」だった。8/02 に訳語 6 ルールを確定させたことで、以降 1,171 件を訳しても用語のブレがほぼ発生しなかった（splits の期待値が最後まで 1 だった）。
2. **反映経路を Weblate から Git PR に切り替えた。** 他者の権限に依存する経路を捨てたことで、クリティカルパスが自分の手の中に収まった。
3. **下訳をサブエージェントに委譲しなかった。** 訳の一貫性はコンテキストの連続性に依存する。代わりにレビューと機械工程だけを委譲した。
4. **検証を 4 本立てにし、偽陽性の期待値を数字で固定した。** 「check_terms は 2、check_rst は 4、splits は 1」と決めたことで、それ以外が出たら即座に新規の欠陥と判断できた。
5. **裁定の理由を残した。** `term-decisions.md` に不採用の指摘とその理由まで書いたため、後続章で同じ指摘が来ても再検討が不要だった（CL-7 の不採用 12 件のうち大半は既出パターン）。
6. **原文には手を触れなかった。** msgid が変わると全言語のカタログが壊れる。誘惑は大きかったが（CodeRabbit も原文修正を勧めてきた）、翻訳 PR のスコープを守ったことでマージが早かった。

---

*このページは 2026-09-04 に、作業中の会話ログ 20 本・SDD 台帳・`glossary-ja.md` / `term-decisions.md` から再構成したものです。*

*本文中の `tmp/` および `.superpowers/sdd/` 配下のファイルは、作業時にローカルへ置いた **git 追跡外**のスクラッチです。リポジトリには含まれていません（§15 参照）。*
