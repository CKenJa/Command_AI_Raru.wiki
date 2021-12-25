# 例
{module:[{activation:"relu",layer:[{node:[{weight:[float list],bias:float},{...}]},{...}]},{...}]}

てきとうです



Path Formatだと

module[0].layer[0].node[0].weight[0]

ってなる

# 定義
"minecraft floating point arithmetic format"をFPAと呼ぶ

# 構造
- module(compound list)
  - layer(compound list)
    - node(compound list)
      - weight(FPA list)
      - bias(FPA)
  - activation(string)