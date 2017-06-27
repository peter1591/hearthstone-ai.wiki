# Do we need to create a new node for each random action?

## Case 1
If the tree traversal of a main action is like:
  1. Choose main action (play card, attack, hero power, or end turn)
  2. Choose (some) manually chosen actions
  3. Choose (some) randomly chosen actions

Then, we don't need to construct a node for those random actions

Since we will implement node-sharing during a player's turn. And, the random actions are at the last of the path

In detail, a hash table with
  * Key: Board from current player's view
  * Value: TreeNode*

Can be used to find the next tree node to step onto it.

## Case 2	
If the tree traversal of a main action is like:
  1. Choose main action (play card, attack, hero power, or end turn)
  2. Choose (some) randomly chosen actions
  3. Choose (some) manually chosen actions. The choices did NOT depend on random

Then, the traversal is the same if we swap the last two, that is:
  1. Choose main action (play card, attack, hero power, or end turn)
  2. Choose (some) manually chosen actions
  3. Choose (some) randomly chosen actions

And, as discussed above, a random node is not necessary

## Case 3
If the tree traversal of a main action is like:
  1. Choose main action (play card, attack, hero power, or end turn)
  2. Choose (some) randomly chosen actions
  3. Choose (some) manually chosen actions. The choices depend on random

Then, we can eliminate the creation of random nodes, if
  * we construct a different node for the manually chosen action, for each different choices

If user can choose any one of the choices,
  * then, the order of the choices are not important
  * we can use the same node for each permutation

In detail, we have these sub-action types:
  1. choose hand card
  2. choose attacker
  3. choose defender
  4. choose minion put location
  5. choose target
  6. choose one card

Only the last one **choose-one-card** is possibly to be occurred after a random action

## Case 4
If the tree traversal of a main action is like:
  1. Choose main action (play card, attack, hero power, or end turn)
  2. Choose (some) randomly chosen actions
  3. Choose (some) manually chosen actions. The choices depend on random
  4. Choose (some) randomly chosen actions
  5. Choose (some) manually chosen actions. The choices depend on random

Similarly, we can eliminate the creation of the random nodes.

## Proposal
If we consider a node corresponds to **a state**, such a state can be uniquely defined by:
  * The starting state when performing the main action
  * The main action to apply
    * One of the four values: play-card, attack, hero-power, end-turn
  * The first sub-action to apply
    * One of the six values: choose-hand-card, choose-attacker, choose-defender, choose-put-location, choose-target, choose-one-carrd
	* For the choose-one-card, also record the Card IDs of the choices
	* Can use std::variants for this. Or, just use a enum and a std::vector
  * The second sub-action to apply
    * Exactly the same data structure

### Store as a hash table?
No, we cannot store as a hash table. Since we still need to apply UCB only on valid tree nodes.

Maintain a tree structure is a good idea.

The question is, what information to be stored on edges?

### Tree structure

* [ROOT NODE] Main Action
  * Edge: Play Card --> Node 1
  * Edge: Attack --> Node 2
  * Edge: Hero Power --> Node 3
  * Edge: End Turn --> Node 4
* Choose [Node 1] by UCB
* [Node 1] Play Card
  * Edge: Play 1st card --> Node 1-1
  * Edge: Play 2nd card --> Node 1-2
  * Edge: Play 3rd card --> Node 1-3
* Choose [Node 1-2] by UCB
* [Node 1-2] Play 2nd card
  * Note: randomly choose 3 cards, then ask user to choose one of them
  * Native design
    * Edge: Choose from (A,B,C)
    * Edge: Choose from (A,B,D)
    * Edge: Choose from (A,C,D)
    * Edge: Choose from (B,C,D)
    * Number of edges: C(N,3)
      * N = total random outcomes
  * Another design: edges are the **Card IDs**
    * Edge: Choose Card A --> Node 1-2-1
    * Edge: Choose Card B --> Node 1-2-2
    * Edge: Choose Card C --> Node 1-2-3
    * Edge: Choose Card D --> Node 1-2-4
    * Number of edges: N
      * N = total random outcomes
  * Randomly choose A, B, and D to let user choose from
  * Use UCB to choose from A, B, D
    * That is, Node 1-2-1, 1-2-2, 1-2-4


* Analysis
  * The search now **ONLY CARES THE CHOSEN CARD**?
    * The cards not chosen are not considered in the UCB selection
    * Maybe a **regret value** to indicate the regret to not choose them?
    * Not necessary. If there truly has a **regret value**, it reflects after we choose another card.
  * Any counter-example card?
    * Tracking:
      * After you choose a card, the other two cards are discarded.
      * But, when we do simulation, the consequence of the card-discard will be considered
* Conclusion
  * The **edge** should contains all information user gathered for **decision**
  * In the **choose-one** case
    * The only information gathered is the **card ids of the choices**
    * So, save the **card id** on the edges
    * The game state is **not yet** changed
    * BTW, if the game state changed before showing the options
      * and the state change can be seen by user
      * Then, the **edge** should contain the **board**, or at least the **difference of boards**