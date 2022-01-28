ChampSim uses four kinds of modules:

* [Branch Direction Predictors](https://github.com/ChampSim/ChampSim/wiki/Branch-Predictors)
* Branch Target Predictors
* Memory Prefetchers
* Cache Replacement Policies

Each of these is implemented as a set of hook functions. Each hook must be implemented, or compilation will fail.