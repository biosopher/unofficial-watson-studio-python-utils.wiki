### RBFOpt HPO
Hyperparameter Optimization (HPO) automatically search potential Hyperparameters by comparing model performance for metrics of interest. [Watson Studio's HPO facility](https://datascience.ibm.com/docs/content/analyze-data/ml_dlaas_hpo.html) provides the RBFOpt algorithm similar to Bayesian Optimization. But whereas Bayesian Optimization fits a Gaussian model, RBFOpts fits a radial basis function model. The underlying optimization software is open source and available here: 
[RbfOpt: A blackbox optimization library in Python](https://github.com/coin-or/rbfopt)

***Step 1:*** Run RBFOpt using 5 training runs by exeucting: "`python ` [run_rbfopt_hpo.py](../blob/master/scripts/run_rbfopt_hpo.py)"

This default experiment is limited to 5 training runs and only 10 epochs to prevent overusing your GPU compute.  However to really determine the optimal hyperparameters, you should train 60 runs for 25 epochs each.

****TensorFlow or PyTorch:**** By default, the experiment will be executed using TensorFlow. However you can change the variable `isPyTorch = True` to execute PyTorch.

***Step 2:*** Append a training run guid (e.g. "training-xxxxx") to this command to monitor progress
`bx ml monitor training-runs TRAINING-RUN-GUID`

***Step 3:*** Append your experiment guid and experiment run guid to this command to monitor progress
` bx ml monitor experiments EXPERIMENT-ID EXPERIMENT-RUN-ID`
