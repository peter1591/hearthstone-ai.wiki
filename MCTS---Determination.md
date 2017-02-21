* Why need determination?
  * Tackle hidden information in MCTS
* When to do a determination?
  * Before each MCTS
* How to do a determination?
  * Fix deck card ordering
    * Not necessary. Use chance nodes.
  * Fix the probability of hidden secrets
    * E.g., if attacked to hero and secret didn't be triggered, then it's definitely not a Explosive Trap
    * Apply opponent model to determine the probability distribution of the secret
      * If an opponent secret is played when a Shaman 4/7/7 (overload 2) is on board, then it's probably a Freezing Trap
  * Fix the mulligan cards
    * Apply opponent model for the cards reserved in mulligan phase
  * Fix pure-random opponent hand cards
    * E.g., cards from Unstable Portal