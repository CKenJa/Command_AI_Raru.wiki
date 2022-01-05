# 構造
- module(compound list)
  - layer(compound list)
    - node(compound list)
      - weight(FPA list)
      - bias(FPA)
  - activation
    - id(string) どの活性化関数を使うか

# 例
- NBT Format
`{module:[{activation:"relu",layer:[{node:[{weight:[FPA list],bias:FPA},{...}]},{...}]},{...}]}`

- Path Format
`module[0].layer[0].node[0].weight[0]`