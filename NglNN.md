memo : https://gist.github.com/mignonstyle/083c9e1651d7734f84c99b8cf49d57fa

# NglNN Plugin

## TOC
- [Class Reference](#class-reference)
    - [Core Class](#core-class)
        - [NglSimpleLayerStackNN](#nglsimplelayerstacknn-class)
    - [Layer Classes](#layer-classes)
        - [NglNeuralNetworkLayerBase](#nglneuralnetworklayerbase-class)
        - [NglReluLayer](#nglrelulayer-class)
        - [NglSigmoidLayer](#nglsigmoidlayer-class)
        - [NglTanhLayer](#ngltanhlayer-class)
        - [NglSoftplusLayer](#nglsoftpluslayer-class)
        - [NglSoftmaxLayer](#nglsoftmaxlayer-class)
        - [NglAffineLayer](#nglaffinelayer-class)
        - [NglGruLayer](#nglgrulayer-class)
        - [NglConvolutionalLayer](#nglconvolutionallayer-class)

## Class Reference
### Core Class
#### NglSimpleLayerStackNN Class
Construct a layer stack that stacks several neural network layers. <br>Inference is executed by propagating data from the input side to the output side of the layer stack.<br>The behavior of this class defaults to **inference mode (not Train)**. <br> To execute learning with the generated class, switch to learning mode with "SetToTrainMode" method.<br>

|Method|Summary|
|:--|:--|
|AddLayer( *layerClass* )|Add a layer instance. Layers are added to the output side of the layer stack. The added layer is a new output layer.|
|RemoveLayer( *layerIndex* )|remove layer with index.|
|NumLayer()|get layer count.|
|GetLayer( *layerIndex* )|get layer with index.return is UNglNeuralNetworkLayerBase.|
|Cleanup()|remove all layer and reset inner status.|
|GetOutput()|get output value array.|
|NumInputLayerNeuron()|get input size of layer stack. this is same as input size of first(index=0) layer.|
|NumOutputLayerNeuron()|get output size of layer stack. this is same as output size of last(index=NumLayer()-1) layer.|
|ResetInnerState()|reset inner states for all layers.This method is executed only for layers with internal state like GRU.|
|SetToTrainMode()|enable training. reserve and setup inner data for trainning.|
|SetToInferenceMode()|disable training. release internal memory reserved for training.|
|IsTrainMode()|whether training is enabled. **default is False**.|
|SetLearningRate( *rate* )|set learning rate. default is 0.001. learning proceeds faster if the value is increased, but the risk of divergence also increases.|
|GetLearningRate()|get current learning rate.|
|SetL2RegularizationRate( *rate* )|set L2 regularization rate. default is 0.0. larger values ​​can suppress overfitting, but there is a possibility that expressiveness will be reduced.|
|GetL2RegularizationRate()|get current L2 regularization rate|
|SetMiniBatchSize( *size* )|set minibatch size. default is 1. For example, if you set the mini batch size to 16, neural network parameter update is executed for each 16 times of Train method execution. Learning is stabilized by executing parameter update by multiple learning collectively.|
|GetMiniBatchSize()|get current minibatch size.|
|Forward( *inputValueArray* )|execute forward propagation. run neural network with input-value-array. you can get propagation output value array by GetOutput().|
|Train(<br>*inputValueArray*,<br>*teacherValueArray*<br>)|execute training. need input value array and teacher(ideal) output value array.|
|GetLastTrainCost()|get learning error of last executed Train().|
|SaveJson( *jsonFilePath* )|save neural network structure and learned parameters to JSON. default output directory-path is "ProjectSavedDir"|
|LoadJson( *jsonFilePath* )|construct neural network structure and load parameters from JSON. default input directory-path is "ProjectSavedDir"|

### Layer Classes
#### NglNeuralNetworkLayerBase Class
layer base class. all layer classes have the following methods.

|Method|Summary|
|:--|:--|
|NumInput()|get input size.|
|NumOutput()|get output size.|
|NumWeight()|get number of weight parameter.|
|GetWeight()|get array of weight parameter. |
|SetWeight(*weightArray*)|set weight parameter array.|


#### NglReluLayer Class 
activation layer. output size is same as input size.<br>
N-Input -> N-Output. <br>
https://en.wikipedia.org/wiki/Rectifier_(neural_networks)

|Method|Summary|
|:--|:--|
|Create()|static method. create Instance of this class.|
|Initialize(*inputSize*)|initialize layer with input size. output size is same as input.|


#### NglSigmoidLayer Class 
activation layer. output size same is as input size.<br>
N-Input -> N-Output. <br>
https://en.wikipedia.org/wiki/Sigmoid_function

|Method|Summary|
|:--|:--|
|Create()|static method. create Instance of this class.|
|Initialize(*inputSize*)|initialize layer with input size. output size is same as input.|


#### NglTanhLayer Class 
activation layer. output size is same as input size.<br>
N-Input -> N-Output. <br>
hyperbolic tangent.

|Method|Summary|
|:--|:--|
|Create()|static method. create Instance of this class.|
|Initialize(*inputSize*)|initialize layer with input size. output size is same as input.|


#### NglSoftplusLayer Class 
activation layer. output size is same as input size.<br>
N-Input -> N-Output. <br>
https://en.wikipedia.org/wiki/Rectifier_(neural_networks)#Softplus

|Method|Summary|
|:--|:--|
|Create()|static method. create Instance of this class.|
|Initialize(*inputSize*)|initialize layer with input size. output size is same as input.|


#### NglSoftmaxLayer Class 
N-Input -> N-Output. <br>
https://en.wikipedia.org/wiki/Softmax_function.

|Method|Summary|
|:--|:--|
|Create()|static method. create Instance of this class.|
|Initialize(*inputSize*)|initialize layer with input size. output size is same as input.|


#### NglAffineLayer Class 
fully connected layer. <br>
N-Input -> M-Output.<br>
this layer has weight matrix *W*, and multiplies the input data by W to calculate the output data.<br>
output[*outputSize*] = W * input[*inputSize*] .

|Method|Summary|
|:--|:--|
|Create()|static method. create Instance of this class.|
|Initialize(<br>*inputSize*,<br>*outputSize*,<br>*isRandomWeight*<br>)|initialize with input and output neuron count.<br>if *isRandomWeight* is true, weights are initialized with random (*He* normal initialization), otherwise they are initialized with zeros.|


#### NglGruLayer Class 
Gated Recurrent Unit. <br>
N-Input -> M-Output. <br>
this is a kind of RNN used for time series prediction. <br>
this class is almost the same as AffineLayer, but it retains additional weights and inner state for recursive propagation.<br>
to reset inner state, use ResetInnerState method of NglSimpleLayerStackNN.<br>
https://en.wikipedia.org/wiki/Gated_recurrent_unit

|Method|Summary|
|:--|:--|
|Create()|static method. create Instance of this class.|
|Initialize(<br>*inputSize*,<br>*outputSize*,<br>*isRandomWeight*<br>)|initialize with input and output neuron count.<br>if *isRandomWeight* is true, weights are initialized with random (*He* normal initialization), otherwise they are initialized with zeros.|


#### NglConvolutionalLayer Class 
CNN layer. <br>
input, output and kernel are N-dimensional shape. <br>
N-dimensional shape is given by N-element array. For example, the shape of 16×16 is Int Array {16, 16}. <br>
actually input and output are handled as one dimensional array(16x16 -> 16*16=256 element). The same applies to result of NumInput() and NumOutput().<br>
https://en.wikipedia.org/wiki/Convolutional_neural_network

|Method|Summary|
|:--|:--|
|Create()|static method. create Instance of this class.|
|Initialize(<br>*inputShape*,<br>*outputShape*,<br>*kernelRadiusShape*,<br>*strideShape*,<br>*isRandomWeight*<br>)|each shape specifies the shape of the one-dimensional array to be processed. if *inputShape* is 16x16 and *outputShape* is 14x14x3, input of 256 element array is treated as 16x16 2-dimensional array, CNN processing is applied, 14x14x3 3-dimensional array is calculated and 588 element array is output. <br><br>*kernelRadiusShape* is the radius of the kernel. If 2x2 is specified for the radius, it becomes 3x3 kernel. If 3x2x1 is specified as the radius, it becomes a 5x3x1 kernel. The number of dimensions of *kernelRadiusShape* should match *InputShape*.<br> The number of kernels in CNN is determined by the number of dimensions of *inputShape* and *outputShape*. for example, if *inputShape*=16x16, *outputShape*=14x14x3, three kernels are created. in the case of *inputShape*=16×16, *outputShape*=14×14×6, it becomes 6. <br><br>*strideShape* is the step size of kernel movement in each dimension. the number of dimensions of *kernelRadiusShape* should match *Input Shape*. if you want to apply the kernel shifted by 1 element in the x direction and 2 elements in the y direction for 2 dimensional input, specify 1x2 as *strideShape*.<br><br>if *isRandomWeight* is true, weights of kernel are initialized with random (*He* normal initialization), otherwise they are initialized with zeros.|

## Tutorials
[Tutorial: XOR Function](https://github.com/nagakagachi/ue4/wiki/NglNN-Tutorial0)

