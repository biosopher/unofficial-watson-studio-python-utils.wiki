***Step 1:*** Upload Fashion MNIST to your Cloud Object Storage
`python prepare_fashion_mnist_data.py`

***Step 2:*** Run a basic experiment of two training runs that evaluate different dropout values
`python `[run_basic_experiment.py](../blob/master/scripts/run_basic_experiment.py)

***Step 3:*** Monitor progress of your training runs
`bx ml monitor training-runs TRAINING-RUN-GUID`

***Step 4:*** Monitor progress of your experiment
` bx ml monitor experiments EXPERIMENT-ID EXPERIMENT-RUN-ID`

***Step 5:*** View status of your training run
`bx ml show training-runs TRAINING-RUN-GUID`

***Step 6:*** View all training runs
`bx ml list training-runs`