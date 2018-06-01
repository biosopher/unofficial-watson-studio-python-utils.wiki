### RBFOpt HPO
Hyperparameter Optimization (HPO) automatically search potential Hyperparameters by comparing model performance for metrics of interest. [Watson Studio's HPO facility](https://datascience.ibm.com/docs/content/analyze-data/ml_dlaas_hpo.html) provides the RBFOpt algorithm similar to Bayesian Optimization. But whereas Bayesian Optimization fits a Gaussian model, RBFOpts fits a radial basis function model. The underlying optimization software is open source and available here: 
[RbfOpt: A blackbox optimization library in Python](https://github.com/coin-or/rbfopt)

***Step 1:*** Execute RBFOpt using 25 training runs to explore a hyperparameter space
`python `[run_rbfopt_hpo.py](../blob/master/scripts/run_rbfopt_hpo.py)

***Step 2:*** Append a training run guid to this command to monitor progress
`bx ml monitor training-runs TRAINING-RUN-GUID`

***Step 3:*** Append your experiment guid and experiment run guid to this command to monitor progress
` bx ml monitor experiments EXPERIMENT-ID EXPERIMENT-RUN-ID`
