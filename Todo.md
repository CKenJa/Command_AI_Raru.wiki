
- 出力用のsoftmaxとかは層ごとに設定できるように

# 内部的
- weightとbiasはaffine.weightやaffine.biasに移動
- 全結合の内積の処理はaffineにまとめる、module.functionsで適用する関数リストをいれてexecute ifで検知して計算する
- モジュール内の各ノードすべてで通す関数の定義の共通化