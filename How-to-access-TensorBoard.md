[TensorBoard](https://www.tensorflow.org/programmers_guide/summaries_and_tensorboard ) is a powerful tool for viewing the results of your training runs.  It is now supported by PyTorch and other frameworks either directly or through various plugins.

Modify this command to match your own training run
The entire string is a single command so execute all on one line.

`S3_VERIFY_SSL=0 S3_ENDPOINT=s3-api.us-geo.objectstorage.softlayer.net AWS_ACCESS_KEY_ID=xxxxx AWS_SECRET_ACCESS_KEY=xxxxx AWS_REGION=us-geo tensorboard --logdir=s3://mnist-fashion-results/training--1u0V9RiR/learner-1/logs/tb > /dev/null`

<p align="center">
  <img width=700 src="../raw/master/media/tensorboard.png?">
</p>

