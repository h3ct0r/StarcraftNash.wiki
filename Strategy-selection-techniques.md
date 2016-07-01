##Built-in techniques

StarcraftNash has a few strategy selection techniques already implemented. They are commented below.

* random_uniform: selects a strategy uniformly at random from the list of available strategies;
* reply_score: selects the best-response against the last strategy selected by the opponent. It is based on the idea that the player can repeat its last strategy (especially if it is victorious). This method requires a score chart file with victory probabilities of each strategy against each other;
* reply_history: similar to reply_score, but does not require the score chart file. Instead, it builds strategies' victory probabilities from history of previous matches;
* rotate: inserts the available strategies in a circular list and selects the next strategy (in first launch, selects the first strategy in the list);
* unique: a dummy method that always selects a single strategy;
* frequentist: selects the best-response against opponent's most used strategy. This method requires a score chart file with victory probabilities of each strategy against each other;
* frequentist_history: similar to frequentist, but does not require the score chart file. Instead, it builds strategies' victory probabilities from history of previous matches; 
* epsilon_greedy: selects a random strategy with probability epsilon and behaves as frequentist with probability 1 - epsilon;
* nash: selects strategies according to a probability distribution given by the Nash equilibrium in the strategy selection metagame. The probability distribution must be provided in the configuration `.xml` file.
* epsilon_nash: behaves as frequentist with probability epsilon and behaves as Nash with probability 1-epsilon. 

Note that epsilon has different meanings for epsilon_greedy and epsilon_nash: in epsilon_greedy it controls the probability of exploration whereas in epsilon_nash it controls the probability of exploitation. In command line and configuration files, both "epsilons" have different names.

##Writing your own technique

[under construction]