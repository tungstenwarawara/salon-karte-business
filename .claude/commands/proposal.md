サロン向けの提案書を生成してください。

以下の情報を元に、`sales/templates/proposal.md` のテンプレートを使って提案書を作成します。

## 入力情報
$ARGUMENTS

## 手順

1. `sales/templates/proposal.md` を読み込む
2. `product/overview.md` と `product/pricing.md` から最新の製品情報を取得
3. `product/competitive-analysis.md` から競合情報を取得
4. 入力情報（サロン名、課題、現在の利用ツール等）をテンプレートに埋め込む
5. コスト削減額と時間削減の試算を具体的な数字で計算
6. 完成した提案書を `sales/proposals/{{サロン名}}_proposal.md` として保存

## 出力要件
- 全て日本語
- 金額は税込表記
- 具体的な数字での効果試算を含める
- 相手のサロンに合わせたカスタマイズされた内容にする
