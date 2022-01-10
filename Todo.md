# ロードマップ
目標は自然言語処理的なアプローチによる建築物の生成・修正・装飾など

- ミニバッチ(複数同時処理)への対応
- 絶対値の大きい値にも使えるexp関数
- softmax関数
- ln(自然対数)関数
- 交差エントロピー誤差(教師データが0なら0)
- 誤差逆伝播による学習(三角関数あたりでテスト)
- Adam
- 情報表示とか。item modifierと額縁の組み合わせあたりが楽そう
- ブロックIDのスコア・ブロック名(文字列)の相互変換(https://cloudwolfyt.github.io/pages/gens/block-id.html)
- block2vec(one-hot表現は概念的で実際に生成するのは面倒なのでブロックIDを扱う専用の関数を作る)
- 次元圧縮(ブロック分散表現の可視化)
- fasttext等の活用による計算量の削減
- block2vecの応用
- TransformerやCNN、RNN(並列化できないので問題ない)。
- パフォーマンスが限界になったら学習だけjavaに移行するか別のアプローチで

# todo
- 多層パーセプトロンのデバッグ
- OhMyDatに使われてる数値IDでアクセスする連結リストを理解・分解・構築する
- 軽量化
- 姉貴

# 内部的
- weightとbiasはaffine.weightやaffine.biasに移動
- 全結合の内積の処理はaffineにまとめる、module.functionsで適用する関数リストをいれてexecute ifで検知して計算する
- モジュール内の各ノードすべてで通す関数の定義の共通化
- 内積はlib化しておく
- 出力用のsoftmaxとかは層ごとに設定できるように
