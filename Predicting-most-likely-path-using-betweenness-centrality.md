### Betweenness Centrality

_The wikipedia definition:_ The betweenness centrality of a node v {\displaystyle v} v is given by the expression:

    g ( v ) = ∑ s ≠ v ≠ t σ s t ( v ) σ s t {\displaystyle g(v)=\sum _{s\neq v\neq t}{\frac {\sigma _{st}(v)}{\sigma _{st}}}} g(v)=\sum _{{s\neq v\neq t}}{\frac {\sigma _{{st}}(v)}{\sigma _{{st}}}}

where σ s t {\displaystyle \sigma _{st}} \sigma_{st} is the total number of shortest paths from node s {\displaystyle s} s to node t {\displaystyle t} t and σ s t ( v ) {\displaystyle \sigma _{st}(v)} \sigma_{st}(v) is the number of those paths that pass through v {\displaystyle v} v. 