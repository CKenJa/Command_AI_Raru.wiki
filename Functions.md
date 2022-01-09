# calc
単純にモデルを関数みたいに使うやつ。
## input
- storage ckenja.ai_raru:calc input.model
重みとかデータぶち込んだモデル
- storage ckenja.ai_raru:calc input.matrix
インプットするデータ配列
- storage ckenja.ai_raru:calc input.config
どの手法を使うか設定する。Formatは後述

## output
- storage ckenja.ai_raru:calc output.matrix
結果のデータ配列。FPA listなので各自変換のこと。

## config format
- learning
  - id(string) バッチ学習か、ミニバッチ学習か、オンライン学習か
  - size ミニバッチ学習で使うバッチのサイズ。でかくし過ぎると1tickに処理しきれなくなると考えられる

# learn

## config format
- evaluate(string) 評価関数。有効なのは現在二乗和誤差(SSR)のみ
