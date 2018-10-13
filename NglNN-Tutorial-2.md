In this tutorial, we will implement Q learning (a type of reinforcement learning) using a neural network.<br>
In Q-Learning by a neural network, we approximate the Q function with a neural network. <br>
As a sample we build ***PONG*** AI with Q Learning. <br>

# About Q Learning
In applying Q learning to problems, we first define the "state" of the environment and the "action" taken by the agent. "State" is a vectorized information of the world observed by the agent. "Action" is the behavior that affects the world from the agent. <br><br>

The Q function evaluates how good it is to select an action in a state. For example, in a state where an enemy is nearby, behavior that departs from the enemy may be better than an action that approaches the enemy.　Q learning is a reinforcement learning method that acquires a better Q function through trial and error. <br><br>
In the Q learning using the neural network, the Q function is approximated by a neural network. <br><br>
For further explanation please refer to the literature such as **Deep-Q-Network**. <br><br>

***Note: It takes a very long time to learn the sample PONG-AI (over 30 minutes)***

# Pong AI

## Action
Pong's agent has two Actions, moving right and left. <br>
In this tutorial "action" is represented by index. "Move to the left" is **0**, "Move to the right" is **1**. <br>

## State

## Reward

## Q-Function approximated by neural network

## Construct Neural Network

## Training

### Experience Replay

### Update Q-Function

## 


##




