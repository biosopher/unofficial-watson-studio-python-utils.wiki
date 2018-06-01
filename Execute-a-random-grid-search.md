### The surprising effectiveness of Random Search
Bergstra and Bengio showed that, in surprisingly many instances, random search performs about as well as grid search. For any distribution over a sample space with a finite maximum, the maximum of 60 random observations lies within the top 5% of the true maximum, with 95% probability.
- From http://www.cnblogs.com/yymn/p/4536740.html 

See also: “Random search for hyperparameter optimization” by Bergstra and Bengio

***Step 1:*** Execute a random search using 10 training runs to explore a hyperparameter space

`python `[run_random_search.py](../blob/master/scripts/run_random_search.py)

***Step 2:*** Append a training run guid to this command to monitor progress

`bx ml monitor training-runs TRAINING-RUN-GUID`

***Step 3:*** Append your experiment guid and experiment run guid to this command to monitor progress

` bx ml monitor experiments EXPERIMENT-ID EXPERIMENT-RUN-ID`
