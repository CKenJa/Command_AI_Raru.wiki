# 例
{module:[{layer:[{node:[{weight:[float list],bias:float},{...}]},{...}]},{...}]}

てきとうです



Path Formatだと

hidden.layer[0].node[0].weight[0]

ってなる

# ばん
- module(compound list)
  - layer(compound list)
    - node(compound list)
      - weight(float list)
      - bias(float)