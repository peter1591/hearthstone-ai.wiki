* Paper: All-Moves-As-First Heuristics in Monte-Carlo Go
  * Two sets of value: 
    1. Standard update from MCTS episodes
    2. AMAF values
  * Alpha-AMAF: weight between the two sets
  * Cuteoff-AMAF: Use AMAF values in the first *k* iterations
  * RAVE: Like alpha-AMAF, but each node has its own *alpha* value