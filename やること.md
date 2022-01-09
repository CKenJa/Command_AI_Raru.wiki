# 内部的
- weightとbiasはaffine.weightやaffine.biasに移動
- 全結合の処理はaffineにまとめる、module.functionsで適用する関数リストをいれてexecute ifで検知して計算する