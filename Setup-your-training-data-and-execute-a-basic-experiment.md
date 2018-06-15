***Step 1:*** Run a basic experiment of two training runs that evaluate different dropout values
`python` [run_basic_experiment.py](../blob/master/scripts/run_basic_experiment.py)

***Step 2:*** Monitor progress of your training runs
`bx ml monitor training-runs TRAINING-RUN-GUID`

***Step 3:*** Monitor progress of your experiment
` bx ml monitor experiments EXPERIMENT-ID EXPERIMENT-RUN-ID`

***Step 4:*** View status of your training run
`bx ml show training-runs TRAINING-RUN-GUID`

***Step 5:*** View all training runs
`bx ml list training-runs`