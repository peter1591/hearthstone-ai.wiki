* Background
  * Two sets of value: 
    1. Standard update from MCTS episodes
    2. AMAF values
  * Basic idea:
    * The value of a move is often **unrelated** to the moves plays elsewhere
      * Section 4.1 from reference [3]
* Variants
  * Alpha-AMAF: weight between the two sets
  * Cuteoff-AMAF: Use AMAF values in the first *k* iterations
  * RAVE: Like alpha-AMAF, but each node has its own *alpha* value
  * Generalized AMAF: Also use AMAF value of a parent node
* References
  1. All-Moves-As-First Heuristics in Monte-Carlo Go
  2. Generalized Rapid Action Value Estimation
  3. Monte-Carlo Tree Search and Rapid Action Value Estimation in Computer Go