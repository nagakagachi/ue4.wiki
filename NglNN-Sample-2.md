# Approximation of Q Learning by neural network

***Note: It takes a very long time to learn the sample PONG-AI (over 1 hour)*** <br>

[Sample Zip File](https://drive.google.com/open?id=1-yjFjeNzXaHkJtcnDTizODeVMtgZBSF1)

In this tutorial, we will implement Q learning (a type of reinforcement learning) using a neural network.<br>
In Q Learning by a neural network, we approximate the "Action-Value function" with a neural network. <br>
As a sample we build ***PONG*** AI with Q Learning. <br>

# About Q Learning
When applying "Q learning" to problems, first define the "**State**" of the environment, "**Action**" taken by the agent, and "**Reward**" to the agent. "**State**" is vectorized information of the world observed by the agent. "**Action**" is an action that influences the world from an agent. "**Reward**" is an immediate evaluation of state transitions caused by selecting Action in a State <br><br>

The Action-Value function evaluates how good it is to take actions that are agents are in the long term. For example, if you want to reach the goal with the smallest possible cost and a short time, you can think of which route you should choose between a route with a short distance but a very large cost and a route with a long distance but a low cost.　Q learning is a reinforcement learning method that acquires a better Action-Value function through trial and error. <br><br>

The Action-Value function in the case where the action **a(t)** is selected in the state **s(t)** and the optimal action is continued after the state **s(t + 1)** after the transition is defined as follows. (Gamma is a Discount Factor for future remuneration.)<br>

![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/%E3%83%99%E3%83%AB%E3%83%9E%E3%83%B3%E6%9C%80%E9%81%A9%E6%96%B9%E7%A8%8B%E5%BC%8F_%E6%95%B0%E5%BC%8F.gif)

One method of implementing the Action-Value function is table method. This is a method of evaluating the Action-Value by storing all the state and action, state transition, and reward in a table. This method is simple, but the table size explosively increases according to the number of states and action types. Moreover, it can not cope when the state or action is not a discrete value but continuous. Therefore, a method to approximate the Action-Value function in another form was devised.
One way to approximate the Action-Value function with a neural network is to use it. <br><br>

For further explanation please refer to the literature such as **Deep Q Network**. <br>

# Pong AI
Please refer to **BP_AI_Q** blueprint of sample project for concrete implementation.

## State
The state of PONG perceived by the agent is the following three dimensional vectors. <br>
1. Position of Agent (vector 3)
1. Position of the Ball **on Agent Basis** (vector 3)
1. Velocity of the Ball **on Agent Basis** (vector 3)

Actually it is not a separate vector but as a concatenated ***nine dimensional vector***. <br>
(See below in EventGraph of "BP_AI_Q" blueprint.)
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_%E7%8A%B6%E6%85%8B%E8%A8%88%E7%AE%97.png)


## Action
PONG's agent has **two** Actions, moving right and left. <br>
In this tutorial "action" is represented by index. "Move to the left" is **0**, "Move to the right" is **1**. <br>
(See below in EventGraph of "BP_AI_Q" blueprint.)
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_%E8%A1%8C%E5%8B%95%E8%A8%88%E7%AE%97.png)
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_%E8%A1%8C%E5%8B%95%E5%AE%9F%E8%A1%8C.png)


## Reward
There are one rewards to the agent as follows. <br>
1. A negative reward when the ball enters behind the agent.

this is a reward for representing a game rule.  <br>
(See below in EventGraph of "BP_AI_Q" blueprint.)
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_%E5%A0%B1%E9%85%AC%E8%A8%88%E7%AE%97.png)
<br><br>
**Note : Remuneration adopted in this tutorial is only an example, and better rewards are also considered.** <br>

## Action-Value function approximated by neural network
Approximate the Action-Value function by a neural network whose input is the "state" vector and the output is the "value of each action" vector in that state. <br>
The structure overview of the neural network constructed in this tutorial is shown in the figure below.
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E6%A7%8B%E9%80%A0%E5%9B%B3.png)
When entering the current state, this network outputs the long-term value of selecting each action (move to the right, move to the left). The purpose of this tutorial is to find such a network by learning. <br>


## Construct Neural Network
Construct a 17-layer neural network as shown in the figure below. As described above, the input is 9-dimensional and the output is 2-dimensional . (See "Construct" function in **BP_AI_Q** blueprint.)
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_%E3%83%AC%E3%82%A4%E3%83%A4%E6%A7%8B%E9%80%A0.png)

## Training

### Epsilon-Greedy Algorithm
If the agent always selects Action according to Action-Value function, the environment search for learning becomes insufficient. So let the agent make a random Action selection that does not conform to Action-Value function with a certain probability **ε**. The probability **ε** corresponds to the variable "actionEpsilon" in the Blueprint. <br>

### Experience Replay
This sample uses the technique "Experience Replay". "Experience" obtained by trial and error of agent is pooled in memory once, and use "Experience" randomly sampled from memory for learning. When using experiences in the order of acquisition, there is a high possibility of becoming a local solution (see Deep Q Network). <br>
For the process of adding experience to memory see *AddExperience* function.
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_AddExperience.png)

For details on processing to obtain random experience from memory, see FetchExperience function. <br>
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_FetchExperience.png)


### Update Action-Value function
The UpdateActionValue function updates the Action-Value function (approximated by a neural network) using the experience acquired with the FetchExperience function. <br>
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_%E5%AD%A6%E7%BF%92.png)

## Run
When you start the game, two agents start learning with trial and error. When the value of "Progress" reaches 100%, the learning is stopped and the driving by the acquired Action Value function starts. Although agents can only know simple rewards for action, they will take action to hit the ball by learning (although not perfect ...).
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_progress.png)

## Save Learned Network to Json
In this sample, processing to save the learned network in Json is also included. You can save file path to SaveJson function. By default it will be relative to the Saved folder. You can load the saved Json with the LoadJson function and build the network.
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_%E7%B5%82%E4%BA%86%E6%99%82Json%E3%82%BB%E3%83%BC%E3%83%96.png)

![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_%E4%BF%9D%E5%AD%98%E3%81%95%E3%82%8C%E3%81%9FJson.png)

The contents of the saved Json can be checked with a web browser etc. (See the figure below).
![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/Q-Learning_%E4%BF%9D%E5%AD%98%E3%81%95%E3%82%8C%E3%81%9FJson%E5%86%85%E5%AE%B9.png)


