# チップ計算機

- **スラグ**: tip-calculator-jp
- **カテゴリ**: C:finance
- **配分バケット**: practical
- **スコア**: F=10 N=5 V=8 FUN=5 R=1 / 総合=8.2

## 機能要旨

海外旅行向けチップ計算機。金額・人数・チップ率 (10/15/18/20/カスタム%)・切り上げ単位 (0.01/1/100/1000)・通貨表記 (USD/EUR/JPY) を組合せ、一人あたり / 合計 / チップ / 集金合計 / 差額（多めに集まる端数）を表示。通貨は表記のみで為替換算は意図的に非搭載。

## 使い方

1. 金額を入力（小数可）
2. 人数 (1以上)・チップ率（プリセット or カスタム%）を選択
3. 切り上げ単位・通貨表記を選択
4. 「計算する」（または Enter）で結果表示・数値はカウントアップアニメ
5. 設定は自動で localStorage に保存・次回起動時に復元

## localStorage キー一覧

- `tip-calculator-jp:lastSettings` — 最終入力 `{amount, people, rate, customRate, round, currency}`

## ビジュアル要件 (v1.2)

- sky-900 → slate-950 グラデ背景 + orange-300 アクセント
- 結果数値の `count-pulse` 段階的カウントアップ（requestAnimationFrame ease-out cubic）
- 一人あたり金額のみ大型・ハイライトカード化

## アクセシビリティ最低限 (v1.2)

- 全 input / button / select に `aria-label`
- `role="radiogroup"` でチップ率選択
- 結果領域 `aria-live="polite"`
- Tab で全要素到達可・Enter で計算実行
- focus ring `focus:ring-2 focus:ring-orange-*`

## 外部依存

- Tailwind CDN のみ
- 外部 API なし（為替換算は非搭載）
- 通貨記号は ASCII / Unicode 標準範囲のみ

## 起動方法

`index.html` をブラウザで開く。
