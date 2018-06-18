You will now create an experiment exploring two variations of a neural network: all dropout layers at either 40% or 60% (`dropout = 0.4` or `dropout = 0.6`):

- [fashion_mnist_dropout_0.4.zip](../master/scripts/experiment_zips/fashion_mnist_dropout_0.4.zip)
- [fashion_mnist_dropout_0.6.zip](../master/scripts/experiment_zips/fashion_mnist_dropout_0.6.zip)

***Step 1*** Run experiment: "`python` [run_basic_experiment.py](../blob/master/scripts/run_basic_experiment.py)"

***Step 2*** You can monitor the progress of each training run's progress using the following command.  Replace `TRAINING-RUN-GUID` with the actual guid for your training run.  Guid's take the form of `training-xxxxxx`: 

`bx ml monitor training-runs TRAINING-RUN-GUID`

***Step 3*** Now monitor the progress of the entire experiment run.  Replace `EXPERIMENT-ID EXPERIMENT-RUN-ID` with your experiment run id of the form `training-xxxxx-xxxxx-xxxxx-xxxxx-xxxxx`:

`bx ml monitor experiments EXPERIMENT-ID EXPERIMENT-RUN-ID`

***Step 4*** View status of your training run: `bx ml show training-runs TRAINING-RUN-GUID`

***Step 5*** View all training runs: `bx ml list training-runs`

In the next experiment, you'll learn to dynamically submit hyperparameters for each training run while using a shared experiment .zip file.  Proceed to learn how to [execute a random grid search](Execute-a-random-grid-search).