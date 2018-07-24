### The surprising effectiveness of Random Search
Bergstra and Bengio showed that, in surprisingly many instances, random search performs about as well as grid search. For any distribution over a sample space with a finite maximum, the maximum of 60 random observations lies within the top 5% of the true maximum, with 95% probability.
- From http://www.cnblogs.com/yymn/p/4536740.html 

See also: “Random search for hyperparameter optimization” by Bergstra and Bengio

***Step 1:*** Execute a random search of 5 training runs: "`python `[ run_random_search.py](../blob/master/scripts/run_random_search.py)"

The default is limited to 5 training runs and only 10 epochs to prevent overusing your GPU compute.  However to really determine the optimal hyperparameters, you should create 60 runs with random hyperparameters and train for 25 epochs each.

****TensorFlow or PyTorch:**** By default, the experiment will be executed using TensorFlow.  However you can change the variable `isPyTorch = True` to execute PyTorch.

***Step 2:*** Append a training run guid to this command to monitor progress

`bx ml monitor training-runs TRAINING-RUN-GUID`

***Step 3:*** Append your experiment guid and experiment run guid to this command to monitor progress

` bx ml monitor experiments EXPERIMENT-ID EXPERIMENT-RUN-ID`
