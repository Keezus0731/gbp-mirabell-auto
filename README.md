# gbp-mirabell-auto

ネオス・ミラベル（一蔵）の Googleビジネスプロフィール自動投稿。月・木 10:00 JST。
2026-12 に gbp-meo-auto（日本セレモニー6式場と同居）から分離した。
- 主トリガー：cron-job.org の workflow_dispatch。post.yml の schedule は保険
- 投稿前に refill.js がバンクを自動補充（refill/mirabell.*）
- 画像は images/mirabell/ を raw で配信するため、リポジトリは公開のまま運用する
