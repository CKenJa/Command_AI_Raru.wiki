# 構造
- module(compound list)
  - layer(compound list)
    - node(compound list)
      - weight(FPA list)
      - bias(FPA)
  - activation(string) どの活性化関数を使うか
- learning
  - id(string) バッチ学習か、ミニバッチ学習か、オンライン学習か
  - size ミニバッチ学習で使うバッチのサイズ。でかくし過ぎると1tickに処理しきれなくなると考えられる

# 例
- NBT Format
`{module:[{activation:"relu",layer:[{node:[{weight:[float list],bias:float},{...}]},{...}]},{...}]}`

- Path Format
`module[0].layer[0].node[0].weight[0]`