In this tutorial, we will implement Q learning (a type of reinforcement learning) using a neural network.<br>
In Q-Learning by a neural network, we approximate the Q function with a neural network. <br>
As a sample we build ***PONG*** AI with Q Learning. <br>

# About Q Learning
When applying "Q learning" to problems, first define the "State" of the environment, "Action" taken by the agent, and "Reward" to the agent. "State" is vectorized information of the world observed by the agent. "Action" is an action that influences the world from an agent. "Reward" is for agents to conduct immediate evaluation of state and behavior. <br><br>

The Q function evaluates how good it is to take actions that are agents are in the long term. For example, if you want to reach the goal with the smallest possible cost and a short time, you can think of which route you should choose between a route with a short distance but a very large cost and a route with a long distance but a low cost.　Q learning is a reinforcement learning method that acquires a better Q function through trial and error. <br><br>

One method of implementing the Q function is table method. This is to remember all past states-actions and update the evaluation values ​​of each state-action set. This method is simple, but the table size explosively increases according to the number of states and action types. Moreover, it can not cope when the state or action is not a discrete value but continuous. Therefore, a method to approximate the Q function in another form was devised.
One way to approximate the Q function with a neural network is to use it. <br><br>

For further explanation please refer to the literature such as **Deep-Q-Network**. <br><br>

***Note: It takes a very long time to learn the sample PONG-AI (over 1 hour)***

# Pong AI

## State
The state of PONG perceived by the agent is the following three 3 dimensional vector. <br><br>

1. Agent position (vector 3)
1. Ball position (vector 3)
1. Ball speed (vector 3)
<br>
Actually it is not a separate vector but as a concatenated ***9 dimensional vector***. <br>

## Action
Pong's agent has **2** Actions, moving right and left. <br>
In this tutorial "action" is represented by index. "Move to the left" is **0**, "Move to the right" is **1**. <br>

## Reward
There are two rewards to the agent as follows. <br>

1. A negative reward when the ball enters behind the agent.
1. The reward in which the distance between the agent and the ball multiplied by a small negative coefficient.

<br>

**1** is a reward for representing a game rule. **2** is an auxiliary reward to promote agent learning. <br>

## Q-Function approximated by neural network

## Construct Neural Network

## Training

### Experience Replay

### Update Q-Function

## 


##




