memo : https://gist.github.com/mignonstyle/083c9e1651d7734f84c99b8cf49d57fa

# NglNN Plugin

## NglSimpleLayerStackNN Class
core class.<br/>
create layer class and append to this class with AddLayer().<br/>
> AddLayer(Affine), AddLayer(ReLU), AddLayer(Softmax)<br/>

then <br/>

> input -> Affine -> ReLU -> Softmax -> output.

|Method|Summary|
|:--|:--|
|AddLayer|append layer to output-side of layer stack.|
|RemoveLayer|remove layer with index.|
|NumLayer|get layer count.|
|GetLayer|get layer with index.return is UNglNeuralNetworkLayerBase.|
|Cleanup|remove all layer and reset inner status.|
|GetOutput|get output value array.|
|NumInputLayerNeuron|get input size of layer stack. this is same as input size of first(index=0) layer.|
|NumOutputLayerNeuron|get output size of layer stack. this is same as output size of last(index=NumLayer()-1) layer.|
|ResetInnerState|reset inner states for all layers.This method is executed only for layers with internal state like GRU.|
|SetToTrainMode|enable training. reserve and setup inner data for trainning.|
|SetToInferenceMode|disable training. release internal memory reserved for training.|
|IsTrainMode|whether training is enabled|
|SetLearningRate|set learning rate. default is 0.001. learning proceeds faster if the value is increased, but the risk of divergence also increases.|
|GetLearningRate|get current learning rate.|
|SetL2RegularizationRate|set L2 regularization rate. default is 0.0. larger values ​​can suppress overfitting, but there is a possibility that expressiveness will be reduced.|
|GetL2RegularizationRate|get current L2 regularization rate|
|SetMiniBatchSize|set minibatch size. default is 1. For example, if you set the mini batch size to 16, neural network parameter update is executed for each 16 times of Train method execution. Learning is stabilized by executing parameter update by multiple learning collectively.|
|GetMiniBatchSize|get current minibatch size.|
|Forward|execute forward propagation. run neural network with input-value-array. you can get propagation output value array by GetOutput().|
|Train|execute training. need input value array and teacher(ideal) output value array.|
|GetLastTrainCost|get learning error of last executed Train().|
|SaveJson|save neural network structure and learned parameters to JSON. default output directory-path is "ProjectSavedDir"|
|LoadJson|construct neural network structure and load parameters from JSON. default input directory-path is "ProjectSavedDir"|

## Layer Classes
### NglNeuralNetworkLayerBase Class
layer base class. all layer classes have the following methods.

|Method|Summary|
|:--|:--|
|NumInput|get input size.|
|NumOutput|get output size.|
|NumWeight|get number of weight parameter.|
|GetWeight|get array of weight parameter. |
|SetWeight|set weight parameter array.|

### NglReluLayer Class 
|Method|Summary|
|:--|:--|
|Create|static method. create Instance of this class.|
|||
|||

### NglSigmoidLayer　Class 
|Method|Summary|
|:--|:--|
|Create|static method. create Instance of this class.|
|||
|||

### NglTanhLayer　Class 
|Method|Summary|
|:--|:--|
|Create|static method. create Instance of this class.|
|||
|||

### NglSoftplusLayer　Class 
|Method|Summary|
|:--|:--|
|Create|static method. create Instance of this class.|
|||
|||

### NglSoftmaxLayer　Class 
|Method|Summary|
|:--|:--|
|Create|static method. create Instance of this class.|
|||
|||

### NglAffineLayer Class 
|Method|Summary|
|:--|:--|
|Create|static method. create Instance of this class.|
|||
|||

### NglGruLayer Class 
|Method|Summary|
|:--|:--|
|Create|static method. create Instance of this class.|
|||
|||

### NglConvolutionalLayer Class 
|Method|Summary|
|:--|:--|
|Create|static method. create Instance of this class.|
|||
|||



