# やりくり電卓 — Design System 1.0

2026-12-28 · [実装の基準](./site/yarikuri.css) · [公開版](./site/index.html) · [Next.js 版](./app/money/)

最初に「今使える額」、次に「その根拠」、最後に「次の操作」。金額は確定した値を即座に見せる。見せ方を変えるときも、残高・期間・支払・予測の判定を画面側で再計算しない。

## 共通の値

変更は原則 `site/yarikuri.css` 冒頭のカスタムプロパティから。適用範囲は `.money-app` とその表示中のポータル。公開版の単一 HTML と Next.js の DOM に対し、同じ役割のセレクタをまとめる。他のダッシュボードには波及させない。

| 役割 | トークン・値 | 使い分け |
| --- | --- | --- |
| 余白 | --s1/2/3/4/5/6/8 = 4/8/12/16/20/24/32px | 要素内 4–8、行間 8–12、項目 16、グループ 20–32 |
| 文字 | --compact / --caption / --body / --field / --heading | 基準 16px で 12（タブ）/13（補足）/15（本文）/16（入力）/17（小見出し）px |
| 見出し・金額 | --title / --sum / --display | 22–28 / 28 / 36–56px。OS の書体と等幅数字。長い主金額は .long / .extra-long で縮小し、省略しない |
| 太さ | --book / --strong / --bold | 500 / 600 / 700。本文の基本は 400。金額の列は右端で揃える |
| 形 | --r-control / --r-panel / --r-feature / --r-pill | 入力 14、情報群 20、主役とシート 26px。ピルは状態や短い操作に限定 |
| 文字色 | --ink / --sub / --muted | #f6f8f4 / #c8d1cc / #a7b5ad。補足文にも可読性を確保 |
| 意味色 | --accent / --safe / --warn / --danger | #8adaba 操作・選択、#a5e7c4 安心・達成、#f7cd89 注意、#ffa59d 不足・削除。増減には符号、状態には文言を添える |

## 面と光

| 高さ | 用途 | 素材 |
| --- | --- | --- |
| 0 | 画面の地 | --bg #0d110f。上部だけ淡い反射 |
| 1 | 口座・設定・通常の情報群 | --surface #1a201d と --shadow。行同士は罫線と余白。入力は --well #111714 に沈める |
| 2 | 使える額、実行ボタン | --surface-2 #28312d、--raised。上端に光、下に拡散影。緑の織り模様は主残高とログイン見出しだけ |
| 3 | タブ・一時通知 | --floating。背後のぼかしはタブだけ。透明度低減時は --glass の不透明面 |
| 4 | 確認・入力 | --overlay で背景を落とし、--sheet #202824 に操作を集約。背景への誤タップを避ける |

## レイアウトと部品

左右は原則 16px、360px 未満で 12px、768px 以上で 24px。本文は最大 640px。960px 以上のホームのみ最大 992px の等幅 2 列。左で今日の判断、右で今月の計画を見る。画面端は safe-area を加味し、末尾には --dock-gap を確保する。

| 使いたい部品 | 既存クラス・要素 | ルール |
| --- | --- | --- |
| 見出し・ナビ | .head / .money-header、.tabbar、.tab | h1 は画面に一つ。現在地は aria-current。アイコンは 24 単位の線画、丸い端、currentColor。隣にラベルがある図形は aria-hidden |
| 金額と状態 | .hero / .money-hero、.amount、.status-pill、.breakdown | 主額・判定・給料日・内訳の順。ラベルや符号を残す |
| 行とグループ | .card、.settings-group、.step-flow | 口座・固定費・予算手順は一連の行にまとめる。明細ごとの入れ子カードを作らない |
| 入力と操作 | .field-label、.input、.btn-primary、.btn-ghost、.seg | label と入力を関連付ける。金額は inputmode=numeric、入力文字は 16px 以上。選択には aria-pressed。無効な操作は実行させない |
| グラフと進捗 | .budget-bar-track、.meter、.rm-bar、.rm-mini-bar | 金額と項目名を併記。棒は描画範囲だけ制限し、超過・不足の実数は文字で残す。目標は現在額、期限、見込みを分ける |
| 詳細・確認 | .overlay > .sheet、Next.js の BottomSheet | タイトル、項目、操作の順。長い内容は内部スクロール。フォーカスを中に移し、Esc で閉じ、元の操作へ戻す |
| 状態と通知 | .toast、#sync-notice、#cloud-shell、.empty | 空・確認中・保存中・同期済み・失敗を区別。既存の同期状態のみ伝える。失敗時に成功扱いせず、復旧操作を残す |

## 動きと検証

押下 --press 90ms、画面・シート・金額 --move 180ms、進捗 --reveal 260ms。操作は即時反映し、アニメーションの終了を待たない。原則 opacity と transform を使う。端末の動き低減時は演出を停止し、透明度低減・コントラスト強調時は装飾を抑える。

- 操作は原則 44×44px 以上。フォーカス輪郭、読み上げ名、キーボード順序を確認する。WCAG 2.2 AA を目標に、通常文字 4.5:1、大きい文字 3:1 を基準とする。
- 320 / 390 / 430 / 768 / 1280px で全 6 タブ、入力シート、長い金額、空状態、スクロール末尾を確認。実機ではホーム画面起動、ソフトキーボード、VoiceOver も確認する。
- 既存データの複製ではなく検証用の同じ入力で前後の表示と保存値を比較。購入判定、予算、支払・完済、達成見込み、再読み込みが対象。認証・保存・キャッシュの方針は [連携仕様](./tools/yarikuri-cloud/INTEGRATION.md) を優先。
- 型検査、ビルド、`node --test tools/yarikuri-cloud/cloud-core.test.mjs`。公開版は site/ のみ。配信先、start_url、認証前の表示制限、静的ファイル以外をキャッシュしない方針を維持する。

## 設計の参照元

- [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/)・[Meet Liquid Glass](https://developer.apple.com/videos/play/wwdc2025/219/)：主軸。内容を読みやすく保ち、その上の操作面にだけ透過を使う。
- [Material 3](https://m3.material.io/)・[Android 公式解説](https://developer.android.com/develop/ui/compose/designsystems/material3)：面の色調で高さを示す。
- [Fluent 2](https://fluent2.microsoft.design/elevation)：方向のある影と拡散影の役割を分ける。
- [Carbon](https://carbondesignsystem.com/elements/spacing/overview/)：一定の余白スケールで関連の強さを伝える。
- [Atlassian](https://atlassian.design/foundations/tokens/)：値に役割名を付け、共通の変更点を作る。
- [Ant Design の整列](https://ant.design/docs/spec/alignment)・[近接](https://ant.design/docs/spec/proximity)：数値の比較軸を揃え、関連項目を寄せる。
