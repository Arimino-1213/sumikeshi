# HANDOFF（墨消し／sumikeshi-jp.pages.dev）

## 2026-12-17 最初の画面の見本（陳述書）の黒塗りの直し

### 経緯
ポートフォリオ用の撮影（`ココナラ用\02_自社事業_ポートフォリオ\ココナラプロフィール\作り直し_20261217\作品\09_自社サイト\screens\sumikeshi_*.png`）で、見本の陳述書の黒い帯が筆の形（`img/brush.svg` のマスク）で端が丸く、帯の左右・上下から元の字の端がのぞいて「消し残し」に見えた（「長男は…」の行など。PC・スマホとも）。黒塗りツールの見本としてよくない。

### 直したこと
- `public/css/app.css` の `.red::before`：筆の形のマスクをやめ、角の立った長方形に。左右は字の箱ちょうど（隣の字にかからない）、上下は字面より少し外（top -.06em・bottom -.08em）まで覆う。`.red` は `white-space: nowrap`（途中で改行すると帯が割れるため）。左から引いていく動きと、注記の朱の字はそのまま。
- 見本の本文（`.sheet-body` 2行）に BudouX で `<wbr>` を入れ、`.sheet` を `word-break: keep-all; overflow-wrap: anywhere` に。スマホで「令和／6年」と折れていたのを直した。
- `public/sw.js` を `node tools/build_sw.mjs` で作り直した（版 sumi-e95e88909026 → sumi-73a57839e4a3。端末に控えた古い CSS が残らないように）。
- `img/brush.svg` は使わなくなったが、sw.js の一覧に入っているので消していない。

### 確かめたこと
- 手元（python -m http.server で public を配信）で 390・768・1440px を撮って目で見た。帯は長方形で、字の端はどこからものぞかない。

### 残り
- **2026-12-17 公開済み**（山賀さんの確認後。`wrangler pages deploy public --project-name sumikeshi-jp --branch main`）。公開後のページを 390・1440px で撮り、帯が長方形で字がのぞかないのを確かめた。
- AI お断りの検査（`ai_guard.py public --check`）は × 14 件。HTML の meta（noai・tdm-reservation）が元から無い（今回の変更とは無関係。robots.txt と _headers はそのまま）。直すかは別に決める。
- 本文の「画像／PDF」「個人番号・住所・／氏名」など、見本の外の説明文は文節の区切りを入れていない（「・」の後ろの折れは許容）。
