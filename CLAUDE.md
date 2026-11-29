# SNS 発信プロジェクト - Claude Code 設定

**コンセプト: 好奇心だけで競馬 AI を作り始めた。失敗して、ときどき少しだけ勝つ。その一部始終を、漫画で笑ってもらう。**
儲け話・予想屋にはしない。SNS は漫画中心のエンタメと共感、note 無料は物語、note 有料は技術の裏側。
素材は競馬 AI（`E:\競馬AI`・`E:\keiba`）の開発記録。
Claude は「調べる・候補を出す・下書きする・記録する」相棒。**投稿するのは人間**。

このフォルダは Git で管理する（GitHub に push 予定）。下書き・記録はコミットして履歴を残す。

## 最初に読む
- 戦略: `docs/STRATEGY.md`（誰に・どの媒体で・無料/有料の境界・KPI）
- 運用: `docs/OPERATIONS.md`（1 日・1 週間の流れ、リプライ支援の段階）
- 文体・人物像: `docs/BRAND.md`
- ネタの出どころと公開禁止リスト: `sources/SOURCES.md`

## 絶対のルール
1. **`E:\競馬AI`・`E:\keiba` は読むだけ。** 書き込み・実行（学習・投票・スクレイプ）をしない
2. **他人へのリプライ・引用・いいね・フォロー・DM は自動でしない。** 操作は Playwright（専用 Chrome プロフィール、公式 API は使わない）。自分の投稿は人間が `status: approved` にしたものだけ投稿してよい。返信は入力欄に入れるまでで、送信は人間（`docs/ACCOUNTS.md`）。人と同じ速さ・量に抑える。パスワードを受け取らない・書かない
3. **数字は一次資料から。** 成績は `E:\keiba\docs\LIVE_LEDGER.csv` 等で確認し、出典を下書きに書く。盛らない・丸めすぎない
4. **公開禁止リスト（`sources/SOURCES.md`）に当たるものは下書きに入れない。** 有料記事でも自動投票の実装は出さない
5. 「必ず」「絶対勝てる」「儲かる」「回収率保証」などの表現を使わない
6. 他人の投稿を貶す・晒す文面を作らない。リプライは相手の投稿に価値を足すものだけ
7. Anthropic・Claude のロゴや公式キャラクターを 4 コマに使わない（オリジナルの AI キャラを使う）

## 下書きの出力先
- X: `posts/x/YYYY-MM-DD.md`、Threads: `posts/threads/`、Instagram: `posts/instagram/`
- note: `note/free/NNN-slug.md`、`note/paid/NNN-slug.md`
- 各ファイル冒頭に frontmatter: `status: draft|posted`、`pillar: ①〜④`、`neta: N-xx`、`sources:`
- 使ったネタは `stories/NETA.md` の状態を更新する

## スキル
| コマンド | 用途 |
|---|---|
| `/neta` | 競馬 AI フォルダから新しいネタを掘ってネタ帳に足す |
| `/x-post` | ネタから X / Threads の投稿案を作る |
| `/reply-assist` | 貼られた他人の投稿にリプライ案を出す・投稿結果を記録する |
| `/4koma` | 4 コマの脚本と画像生成プロンプト |
| `/note-article` | note の無料/有料記事の構成と原稿 |
| `/influencer-scout` | 狙うインフルエンサーの候補を調べて一覧に足す |
| `/weekly-review` | 週次の振り返りと次週の計画 |
