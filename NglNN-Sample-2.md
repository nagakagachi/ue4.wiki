***Note: It takes a very long time to learn the sample PONG-AI (over 1 hour)*** <br>

In this tutorial, we will implement Q learning (a type of reinforcement learning) using a neural network.<br>
In Q-Learning by a neural network, we approximate the "Action-Value function" with a neural network. <br>
As a sample we build ***PONG*** AI with Q Learning. <br>

# About Q Learning
When applying "Q learning" to problems, first define the "State" of the environment, "Action" taken by the agent, and "Reward" to the agent. "State" is vectorized information of the world observed by the agent. "Action" is an action that influences the world from an agent. "Reward" is an immediate evaluation of state transitions caused by selecting Action in a State <br><br>

The Action-Value function evaluates how good it is to take actions that are agents are in the long term. For example, if you want to reach the goal with the smallest possible cost and a short time, you can think of which route you should choose between a route with a short distance but a very large cost and a route with a long distance but a low cost.　Q learning is a reinforcement learning method that acquires a better Action-Value function through trial and error. <br><br>

The Action-Value function in the case where the action **a(t)** is selected in the state **s(t)** and the optimal action is continued after the state **s(t + 1)** after the transition is defined as follows. (Gamma is a Discount Factor for future remuneration.)<br>

![](https://github.com/nagakagachi/ue4/blob/master/Plugin/nglnn/publish/images/%E3%83%99%E3%83%AB%E3%83%9E%E3%83%B3%E6%9C%80%E9%81%A9%E6%96%B9%E7%A8%8B%E5%BC%8F_%E6%95%B0%E5%BC%8F.gif)

One method of implementing the Action-Value function is table method. This is a method of evaluating the Action-Value by storing all the state and action, state transition, and reward in a table. This method is simple, but the table size explosively increases according to the number of states and action types. Moreover, it can not cope when the state or action is not a discrete value but continuous. Therefore, a method to approximate the Action-Value function in another form was devised.
One way to approximate the Action-Value function with a neural network is to use it. <br><br>

For further explanation please refer to the literature such as **Deep-Q-Network**. <br>

# Pong AI

## State
The state of PONG perceived by the agent is the following three dimensional vectors. <br>
1. Position of Agent(vector 3)
1. **Relative Position** of the Ball. (vector 3)
1. **Relative Velocity** of the Ball. (vector 3)

Actually it is not a separate vector but as a concatenated ***nine dimensional vector***. <br>

## Action
PONG's agent has **two** Actions, moving right and left. <br>

In this tutorial "action" is represented by index. "Move to the left" is **0**, "Move to the right" is **1**. <br>

## Reward
There are two rewards to the agent as follows. <br>
1. A negative reward when the ball enters behind the agent.
1. The reward in which the distance between the agent and the ball multiplied by a small negative coefficient.

**1** is a reward for representing a game rule. **2** is an auxiliary reward to promote agent learning. <br><br>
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

### Experience Replay

### Update Action-Value function

## 


##




