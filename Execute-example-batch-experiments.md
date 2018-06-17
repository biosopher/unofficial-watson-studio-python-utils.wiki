The examples below show how to execute batch experiments on a CNN written in Keras using the the Fashion MNIST dataset.

***Step 1:*** Go to the /scripts directory in the folder that you dowloaded this repository to.

***Dataset: Fashion MNIST***
[Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) is a dataset provided by Zalando of clothing images. It is intended to serve as a direct drop-in replacement for the original MNIST dataset for benchmarking ML algorithms. It shares the same image size and structure of training and testing splits. - consisting of a training set of 60,000 examples and a test set of 10,000 examples. Each example is a 28x28 grayscale image, associated with a label from 10 classes.

<p align="center">
  <img width=400 src="../raw/master/media/fashion-mnist.png?">
</p>

***Step 2:*** Create your Cloud Object Storage buckets and upload the Fashion MNIST data
by executing `python` [prepare_fashion_mnist_data.py](../blob/master/scripts/prepare_fashion_mnist_data.py)

Two buckets have now been created in your Cloud Object Storage.  The Fashion MNIST dataset has now been uploaded to your `data` bucket and a results bucket was created to store results of from your Experiments.  To see the buckets that were created, view your [project.json](../blob/master/settings/project.json)

You will next train the neural network below to classify images in the Fashion MNIST dataset. If you're wondering where the image below comes from, then checkout the [Neural Network Modeler (NNM)](https://medium.com/ibm-watson/accelerate-your-deep-learning-experiments-with-ibms-neural-network-modeler-dd0c92fba814).  The NNM is in beta but points to a future where neural networks could be design by hand.  For now though, proceed to the next experiment below.

<p align="center">
  <img width=700 src="../raw/master/media/cnn_in_keras.png?">
</p>

***Step 3:*** [Execute a basic experiment with two training runs](Execute-a-basic-experiment-with-two-training-runs)

***Step 4:*** [Execute a random grid search](Execute-a-random-grid-search)

***Step 5:*** [Execute an RBFOpt HPO experiment](Execute-an-RBFOpt-HPO-experiment)