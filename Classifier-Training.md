___

# Classifier Training

Without further investigation, we decided to use a Convolutional Neural Network (CNN) very similar
to the one in use within Audiveris V5.

It is implemented on top of the Java library [DeepLearning4J][1], and consists in 6 layers:

1. ConvolutionLayer
2. SubsamplingLayer
3. ConvolutionLayer
4. SubsamplingLayer
5. DenseLayer
6. OutputLayer

We plugged the [DeepLearning4J Training UI][2] and watched the training of the network.

Of course, on such a toy dataset, the network converged very quickly.

[1]: https://deeplearning4j.org/
[2]: https://deeplearning4j.org/visualization