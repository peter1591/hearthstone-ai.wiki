* PGO: Profile guided optimization
* Usage
  * cd gcc-7/mcts
  * PROFILING=1 make
  * Run the program for a while
    * It generates several *.gcda files along the .o files
  * make clean && make
    * Use the generated profile for further optimization