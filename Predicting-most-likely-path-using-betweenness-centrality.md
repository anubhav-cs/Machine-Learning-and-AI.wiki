### Betweenness Centrality

_The wikipedia definition:_ The betweenness centrality of a node <math>v</math> is given by the expression:

:<math>g(v)= \sum_{s \neq v \neq t}\frac{\sigma_{st}(v)}{\sigma_{st}}</math>

where <math>\sigma_{st}</math> is the total number of shortest paths from node <math>s</math> to node <math>t</math> and <math>\sigma_{st}(v)</math> is the number of those paths that pass through <math>v</math>.