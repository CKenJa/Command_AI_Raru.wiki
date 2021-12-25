# 例
{hidden:{layer:[{node:[{weight:[float list],bias:float},{...}],[...]},{...}]}}

てきとうです



Path Formatだと

hidden.layer[0].node[0].weight[0]

ってなる

# ばん
- hidden(compound)
  - layer(compound list)
    - node(compound list)
      - weight(float list)
      - bias(float)