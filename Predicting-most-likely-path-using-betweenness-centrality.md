# Pacman AI

### Betweenness Centrality

_The wikipedia definition:_ The betweenness centrality of a node <sub>v</sub> is given by the expression:

*g(v) = ∑<sub>*s≠v≠t*</sub> σ<sub>st</sub>(v)/σ<sub>st</sub>*

where σ<sub>st</sub> is the total number of shortest paths from node **s** to node **t** and σ<sub>st</sub>(v) is the number of those paths that pass through <sub>v</sub>.

Between centrality score was used to determine the importance of a particular point in the maze. A high score represents a higher chance of enemy agent passing through that node. Hence, defensive agent can be made to constantly patrol around such zones.

The centrality value was calculated for all points using the food coordinates(*constituted all the points representing node **s***) and the enemy agent's location (*constituted all the points representing node **t***)