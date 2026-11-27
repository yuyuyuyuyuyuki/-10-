# World 100 Dashboard

「もし世界が100人の村だったら」をテーマにした学習用の静的ダッシュボードです。

## 起動方法
- `index.html` をブラウザで開くだけで動作します。
- ビルド不要、外部APIキー不要です。

## GitHub Pagesで公開する方法
1. GitHubで新しいPublicリポジトリを作成（例：`world-100-village`）。
2. このフォルダ内の `index.html` と `README.md` をリポジトリ直下にアップロード。
3. GitHubのリポジトリで **Settings → Pages** を開く。
4. **Deploy from a branch** を選択し、Branchを `main`、Folderを `/ (root)` にしてSave。
5. 数分後、表示される `https://ユーザー名.github.io/world-100-village/` が提出用URL。

## データ上の注意
- 人口：国連の2024年地域別人口を構成比に換算。
- 所得：世界銀行の2024年極度の貧困率（1日3.00米ドル未満、2021 PPP）。
- 健康・水：WHOの2024年「安全に管理された飲み水」利用率。
- 教育：世界銀行WDI/UISの2024年成人識字率。分母は15歳以上。
- 情報：ITUの2025年インターネット利用率。
- 宗教：Pew Research Centerの2020年推計。2025年公表。
- 言語：Ethnologueの詳細データは有料で、無料で検証可能な世界の母語構成比を確認できなかったため数値を掲載していない。

ユーザー入力はJavaScriptで画面内処理するだけで、送信・保存しません。


## 言語データの追加
- 母語話者数（2025年推計）：中国語（官話）990百万人、スペイン語484百万人、英語390百万人、ヒンディー語345百万人。Ethnologue 2025を出典とするStatista掲載値。
- 分母：世界人口 8,215.4百万人（2025年、世界銀行）。
- 100人換算：約12.1人、5.9人、4.7人、4.2人。その他の母語は残差で約73.1人。
- 注意：その他は差し引きによる概算。言語分類・母語の定義・推計方法の違いがあるため、厳密な全言語内訳ではない。第2言語話者は含めない。
- 出典： https://www.statista.com/statistics/1871996/languages-worldwide-with-the-most-native-speakers/
- 分母出典： https://data.worldbank.org/indicator/SP.POP.TOTL?locations=1W
