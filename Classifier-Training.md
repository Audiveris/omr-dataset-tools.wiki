
We use a Convolutional Neural Network (CNN) very similar to the one in use within Audiveris V5.

It is implemented on top of the Java library [DeepLearning4J][1], and consists in 6 layers:

1. ConvolutionLayer
2. SubsamplingLayer
3. ConvolutionLayer
4. SubsamplingLayer
5. DenseLayer
6. OutputLayer

We plug the [DeepLearning4J Training UI][2] so that we can monitor the training of the network via
a browser window opened on http://localhost:9000

[1]: https://deeplearning4j.org/
[2]: https://deeplearning4j.org/visualization