There are numerous ways to view the results but these are the most popular.

***Option 1:***
Execute the WML library command to view your experiment run’s details

`python analyze_experiment.py <experiment_run_guid>`

***Option 2:***
Download your training run’s logs from COS

`python download_training_run.py <training_run_guid> `

***Option 3:***
View your experiment results in Watson Studio.  They will appear as below as long as you correctly logged your metrics using TensorBoard

<p align="center">
  <img width=400 src="../raw/master/media/experiment-home.png?">
</p>

<p align="center">
  <img width=400 src="../raw/master/media/experiment-graphs.png?">
</p>

