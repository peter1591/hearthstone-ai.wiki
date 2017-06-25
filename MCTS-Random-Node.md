# Do we need to create a new node for each random action?

## Case 1
If the tree traversal of a main action is like:
  1. Choose main action (play card, attack, hero power, or end turn)
  2. Choose (some) manually chosen actions
  3. Choose (some) randomly chosen actions

Then, we don't need to construct a node for those random actions

Since we will implement node-sharing during a player's turn. And, the random actions are at the last of the path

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
No, we cannot store as a hash table. Since we still need to apply UCB on valid tree nodes.

Maintain a tree structure is a good idea.

The question is, what information to be stored on edges?
