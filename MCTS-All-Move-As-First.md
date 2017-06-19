* Background
  * Two sets of value: 
    1. Standard update from MCTS episodes
    2. AMAF values
* Variants
  * Alpha-AMAF: weight between the two sets
  * Cuteoff-AMAF: Use AMAF values in the first *k* iterations
  * RAVE: Like alpha-AMAF, but each node has its own *alpha* value
  * Generalized AMAF: Also use AMAF value of a parent node
* References
  1. All-Moves-As-First Heuristics in Monte-Carlo Go
  2. Generalized Rapid Action Value Estimation
