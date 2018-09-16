memo : https://gist.github.com/mignonstyle/083c9e1651d7734f84c99b8cf49d57fa

# NglNN Plugin

## NglSimpleLayerStackNN Class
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
|SetToTrainMode||
|SetToInferenceMode||
|IsTrainMode||
|SetLearningRate||
|GetLearningRate||
|SetL2RegularizationRate||
|GetL2RegularizationRate||
|SetMiniBatchSize||
|GetMiniBatchSize||
|Forward||
|Train||
|GetLastTrainCost||
|SaveJson||
|LoadJson||
|||
|||

## NglLayerBase Class

## NglAffineLayer Class 

