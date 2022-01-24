現在のこのデータパックの中核。ニューラルネットワークの全てのノード辿り、設定された関数を各ノードやレイヤーで実行する。
wrapperから実行しないと特に意味はない。

## config format
いうてせいぜいfunctionの実行の有無なんだよな、大抵モデルの方の設定に入れるだろうし
- propagation(string)(必須) 順伝播(forward)か逆伝播(backward)

# sequential
※未実装
より一般化したneural network
module時点でニューラルネットワークか否かを判断してneural_network.layerにわたすか判断するようにするだけ
ニューラルネットワーク以外は現在扱っていないのでやってない。