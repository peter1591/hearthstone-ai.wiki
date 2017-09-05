# Introduction
A neural network is trained to predict the state-value function of a given board.

# Neural Network Architecture
Defined in `NeuralNetwork.cpp`:
1. Extract minion features by its attack/hp/maxhp/taunt/shield/stealth/etc.
  a. Share feature weights between all minions
  b. Use a 'convolution layer' to do this
2. Extract hero features by its attack/hp/armor/maxhp
  a. Share feature weights across heroes
  b. Use a 'convolution layer' to do this
3. Use fully-connected layers for inputs:
  a. Extracted minion features
  b. Extracted hero features
  c. Some board features (e.g., turn, resources, playable hand cards, etc.)

# Generate training data

## Prepare
* Use random playouts for simulation in file `MCTS/Config.h`.
* Check deck in file `TestStateBuilder.h`

## Compile
````
# Source code: `src/GenerateTrainData.cpp`
cd gcc-7/generate_train_data
make
````

## Run
````
cd gcc-7/generate_train_data
mkdir run1
cp example/runner.sh run1/
cd run1
# Edit runner.sh for processes/threads/iterations/etc.
./runner.sh
````