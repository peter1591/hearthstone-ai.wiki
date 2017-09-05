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
# Results will be several JSON files (e.g., 20170904-112236-69383.json)
````

# Train Neural Network

## Compile
````
# Source code: src/Train/Source.cpp
# Optional: Change validation rate in source code (default: 30%)
cd gcc-7/training
make
````

## Prepare Dataset
````
cd gcc-7/training
mkdir run1
cd run1
cp ../../generate_train_data/run1/2017*.json .
ls *.json > filelist # Build filelist file
````

## Run
````
cd gcc-7/training
./train run1
````

## Result
1. A network will be saved after a few epoch (default: 10)
2. Test/Validation case success rate and will be printed on screen.
3. Manually choose one network which is not *overfitting* and still with a good predict rate

# Integrate in MCTS
MCTS reads the file `simulation_net` for default policy network

## Prepare
1. Train a neural network
2. Use neural network for simulation default policy by editing `include/MCTS/Config.h`
````
using SimulationPhaseSelectActionPolicy = policy::simulation::RandomPlayoutWithHeuristicEarlyCutoffPolicy;
````

## Run
````
cd gcc-7/mcts
cp ../training/net_result_epoch_500 simulation_net # Copy in the saved net
# Compile: make
./mcts_test
````
