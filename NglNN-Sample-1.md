# Approximation of XOR function

[Sample Zip File](https://drive.google.com/file/d/1HTphRSsPFSyIX4EfFdioEYojri0pCYkz/view)

Let's approximate the XOR function using the neural network plug-in. <br> XOR is a function that outputs 0 if the two inputs are the same, 1 if it is not. <br> In this tutorial, LevelBlueprint maintains neural network objects and performs learning.<br><br>

Add a variable to the level blue print. The variable name is arbitrary, but this time it is "neuralNetwork".

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/00_%E3%83%AC%E3%83%99%E3%83%AB%E3%83%96%E3%83%AB%E3%83%BC%E3%83%97%E3%83%AA%E3%83%B3%E3%83%88%E3%81%AB%E5%A4%89%E6%95%B0%E3%82%92%E8%BF%BD%E5%8A%A0.png )
<br><br>

Set the variable type to "NglSimpleLayerStackNN".

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/01_%E5%A4%89%E6%95%B0%E3%81%AE%E3%82%BF%E3%82%A4%E3%83%97%E3%82%92NglSImpleLayerStackNN%E3%81%AB%E8%A8%AD%E5%AE%9A.png )
<br><br>

Generate NglSimpleLayerStackNN  and set it to the variable "neuralNetwork" in the BeginPlay event of LevelBlueprint.

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/02_BeginPlay%E3%81%A7NglSimpleLayerStackNN%E3%82%92%E7%94%9F%E6%88%90%E3%81%97%E3%81%A6%E5%A4%89%E6%95%B0%E3%81%AB%E3%82%BB%E3%83%83%E3%83%88.png )
<br><br>

Change to Training Mode with "SetToTrainMode" function (default is inference mode).<br>
And set the learning coefficient to 0.01 with the SetLearningRate function.

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/03_NN%E3%82%92TrainingMode%E3%81%AB%E8%A8%AD%E5%AE%9A%E3%81%97%E3%81%A6%E5%AD%A6%E7%BF%92%E4%BF%82%E6%95%B0%E3%82%92%E8%A8%AD%E5%AE%9A.png )
<br><br>

Construct a three layer neural network for 2 input 1 output XOR function. <br>
We add 2 input 4 output Affine layer, 4 input / output Sigmoid layer, 4 input 1 output Affine layer to "neuralNetwork" in order.<br>
If you right click on the Blueprint editor and search for "createngl", several layer generation functions appear in the candidates.<br>
Use CreateNglAffineLayer and CreateNglSigmoidLayer to create layers with necessary input and output, add them from input side to output side using AddLayer function.<br>
With the above, we have constructed a neural network that calculates one output data from two input data. Next we will implement a script to let this network learn XOR function.

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/04_NN%E3%81%ABXOR%E7%94%A8%E3%81%AB%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%82%923%E3%81%A4%E8%BF%BD%E5%8A%A0.png )
<br><br>

Add "Training" function to LevelBlueprint. The Training function creates two float arrays to learn neuralNetwork. The first array is the two inputs of XOR. Obtain two random boolean values ​​and convert it to a float value of 0 or 1 as an element. The second array is teacher data which is the output of XOR. We use the XOR result of the two elements of the first array. Then input the two arrays into the Train function and execute learning. In short it lets me learn as many times as two random boolean values ​​and their XOR results are desirable.

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/05_XOR%E3%82%92%E5%AD%A6%E7%BF%92%E3%81%99%E3%82%8BTraining%E9%96%A2%E6%95%B0%E3%82%92%E5%AE%9F%E8%A3%85.png )
<br><br>

Add "PredictionTest" function to LevelBlueprint and implement processing to calculate XOR in neural network. The PredictionTest function takes two inputs and executes the Forward function of the neural network with argument converted to an array as an argument. Then we obtain the output of the neural network with the GetOutput function and set it to the return value of the function.

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/06_XOR%E3%81%AE%E5%85%A5%E5%8A%9B%E3%82%92%E5%8F%97%E3%81%91%E5%8F%96%E3%81%A3%E3%81%A6NN%E3%81%A7%E8%A8%88%E7%AE%97%E3%81%99%E3%82%8BPredictionTest%E9%96%A2%E6%95%B0%E3%82%92%E5%AE%9F%E8%A3%85.png )
<br><br>

We create four TextRender for debug display of learning result. 

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/07_%E8%A8%88%E7%AE%97%E7%B5%90%E6%9E%9C%E3%81%AE%E8%A1%A8%E7%A4%BA%E3%82%88%E3%81%86%E3%81%ABTextRenderActor%E3%82%924%E3%81%A4%E9%85%8D%E7%BD%AE.png )
<br><br>

Display the result of letting the neural network calculate several input patterns with TextRender.
Run the **Training function** in the **Tick** event and display the result of **PredictionTest function** in TextRender (below figure). We execute Prediction function with 4 patterns of [0, 0], [1, 0], [0, 1], [1, 1].

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/08_Tick%E3%81%A7Training%E9%96%A2%E6%95%B0%E3%81%AE%E5%91%BC%E3%81%B3%E5%87%BA%E3%81%97%E3%81%A8NN%E3%81%AE%E8%A8%88%E7%AE%97%E7%B5%90%E6%9E%9C%E3%82%92%E8%A1%A8%E7%A4%BA.png )
<br><br>

(Enlarged image of blueprint 1.)

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/08_0_%E8%A9%B3%E7%B4%B0A.png )
<br><br>

(Enlarged image of blueprint 2.)

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/08_0_%E8%A9%B3%E7%B4%B0B.png )
<br><br>

Finally, in the EndPlay event, save neuralNetwork's layer structure and learning parameters in the JSON file. In this example, it is saved as file "test01.json" in the "Saved" folder.

![]( https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/09_EndPlay%E3%81%A7NN%E3%82%92Json%E3%81%AB%E4%BF%9D%E5%AD%98%E3%81%99%E3%82%8B.png )
<br><br>

At the beginning, it will be output similar to XOR but not similar.

![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/10_%E5%AE%9F%E8%A1%8C%E5%88%9D%E6%9C%9F.png)
<br><br>

When Training is executed many times by Tick, it gradually becomes output similar to XOR.

![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/11_%E5%AE%9F%E8%A1%8C%E4%B8%AD%E6%9C%9F.png)
<br><br>

Eventually I will learn the same output as XOR.

![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/12_%E5%AE%9F%E8%A1%8C%E5%BE%8C%E6%9C%9F.png)
<br><br>

With this you can learn XOR. <br><br>

Various functions can be learned by appropriately preparing the structure and input of the network and corresponding teacher data.
