* Requirements
  * Chance nodes
    * Two random outcomes might be in identical states
    * So, we don't want to create two different tree nodes in MCTS
  * Share nodes
    * play A then play B, equals to, play B then play A
    * so, we need find identical states within MCTS
  * Hidden information
    * The cards in opponent's hand is hidden
  * Partially-observable moves
    * Play secret cards
* Conclusions
  * Find identical states
    * A hash table to quickly look things up
    * Need to look up this table to look up an identical state
  * Information set
    * Use two MCTS to track two different point-of-views
* Idea: Do NOT construct a tree
  * Construct tree nodes
  * Each node has values to be used in the MCTS-Selection phase
    * Reward
    * Visiting counts
  * There's no edge between them
    * Since we need to find identical states after we conduct an action
  * Each node corresponds to an information set