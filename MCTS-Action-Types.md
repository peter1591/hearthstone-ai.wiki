* Background
  * The game we're tackling has hidden information
    * Hand cards are hidden from opponent's view
    * Deck cards are hidden from both players' views
  * A node in MCTS tree is an information set (rather than a single game state)
  * Define P to be a any single node in MCTS tree
  * Define S(P) to be the set of the game states of the node P
    * These states are identical to the player's view
  * Define ACT(s) to be the available actions on game state *s*
  * Question: Are ACT(s) all the same across all s in S(P)?
    * That is, for all states *s* which are identical from the player's view
      * Available actions across these states are all the same?
    * For hearthstone, it's ***TRUE!!!***
      * No matter what the hidden information is, the available actions will not be affected.
    * I think it's also **TRUE** for all games
      * For Phantom GO or Phantom tic-tac-toe. It's still a valid action if the chess/mark cannot be put on that specific position.
* Random actions
  * Random actions are chosen *randomly* in both **tree policy** and **default policy**
  * No need of any special care
* Main actions: PLAY-CARD, ATTACK, HERO-POWER, END-TURN
  * PLAY-CARD: play a card from hand
    * The only requirement is to have enough resource (i.e., crystals or HP)
  * ATTACK: attack from a character to another character
    * The only requirement is the character is attackable
  * HERO-POWER: use hero power
    * The only requirement is to have enough crystals
  * END-TURN:
    * Can always be performed
* Sub actions: callback actions to accomplish a main action
  * [PLAY-CARD] Choose hand card
  * Choose target
  * Choose one card
  * [ATTACK] Choose attacker
  * [ATTACK] Choose defender