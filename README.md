# gbp-mirabell-auto

ネオス・ミラベル（一蔵）の Googleビジネスプロフィール自動投稿。月・木 10:00 JST。
2026-12 に gbp-meo-auto（日本セレモニー6式場と同居）から分離した。
- 主トリガー：cron-job.org の workflow_dispatch。post.yml の schedule は保険
- 投稿前に refill.js がバンクを自動補充（refill/mirabell.*）
- 画像は images/mirabell/ を raw で配信するため、リポジトリは公開のまま運用する


<!-- 以下は gbp-meo-auto の README から移した運用ルール（2026-12-10） -->

## ネオス・ミラベル（2026-09-12 追加）
- key=`mirabell`、locationParent=`accounts/100251145736403740058/locations/1468532429439566493`
- bank/mirabell.json は **scheduled（YYYY-MM-DD）付き**。post.js は「今日以前で最古の未投稿」を選び、未来日のみ残っている日はスキップ（バンク再利用もしない）。10/29 分まで投入済み → 11月分は10月中旬に追加すること。
- CTA は type 別（fair/plan/chapel/photo/bestrate/access/line/top）。line は友だち追加URL（lin.ee）が届いたら venues.json の cta.line を差し替える。
- 大橋様が毎週金曜に手動投稿（フェア告知）。自動は月木なので重複しない。
- 画像は images/mirabell/<theme>/（公式サイトから取得・1200px化）。

### バンク自動補充（refill.js / 2026-09-12）
- post.yml の投稿ステップ前に `node refill.js` が走る。`refill/<key>.templates.js` と `refill/<key>.facts.json` がある会場だけ対象（現状 mirabell）。
- 未投稿が **4本未満** になったら、次の月木 **8本** を自動生成して bank に追記（id は `auto-YYYYMMDD-<テンプレ>`）。投稿はこれまで通り scheduled 順。
- 生成は「テンプレ10種 × facts.json の事実」だけ。式場の運用・実績は書かない。プランは挙式時期が過ぎたものを自動で除外。月ごとの季節の一言を冒頭に付ける。
- **価格や特典が変わったら facts.json を直す**（テンプレは触らなくてよい）。新しい話題を足すときは templates.js に1件追加。
- 手元確認：`DRY_RUN=1 node refill.js`。しきい値・本数は `REFILL_MIN_REMAIN` / `REFILL_ADD_COUNT` で変更可。

価格修正などの過去の変更履歴（2026-09〜12）は gbp-meo-auto 側の git log にある（2027-02-01以降は非公開）。
