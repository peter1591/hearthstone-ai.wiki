* Information set
  * Tackle the hidden information problem
* Basic idea
  * A tree node represents **several** different game states
  * But these **game states** are identical from a player's view
* Variants
  * SO-ISMCTS
  * SO-ISMCTS + POM
  * MO-ISMCTS
* Problems
  * Each tree node contains **several** different game states
  * These game states should share the same type of **available actions**
    * Need to define those actions
      * Actions like 'play the 3rd hand card' might **NOT BE GOOD**
        * Since the **3rd hand card** is different across those different game states
      * Actions like 'play the card with id ID_xxx' might be better
  * Different states from the same tree node might
    * have different subsets of **available actions**