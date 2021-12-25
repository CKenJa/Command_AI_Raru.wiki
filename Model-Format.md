# 例
{module:[{activation:"relu",layer:[{node:[{weight:[float list],bias:float},{...}]},{...}]},{...}]}

てきとうです



Path Formatだと

module[0].layer[0].node[0].weight[0]

ってなる

# ばん
- module(compound list)
  - layer(compound list)
    - node(compound list)
      - weight(float list)
      - bias(float)
  - activation(string)