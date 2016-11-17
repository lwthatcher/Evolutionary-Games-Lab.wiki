# Questions/Notes from Dr. Goodrich
Here are a few emails and comments from Dr. Goodrich that give a few hints on how to implement the lab.

## Mike's Questions:
### QUESTION 1
> ##### Question:
In class we discussed the replicator dynamic in terms of 'the proportion of agents playing strategy X.'
Do proportions of the population still play a role when we use random pairings? Or do we assume that 'random pairing' means that every agent plays every other agent and adjust population proportions accordingly?
##### Answer:
Playing every other agent is equivalent to doing an average over random pairings. Most students choose to have every agent play every other because it is more efficient than doing the actual random pairings. Of course, doing so loses information about variance, *so if you choose to do so you should mention the loss of variance information.*

### QUESTION 2
> ##### Question:
I think I understand the imitator dynamics with neighborhood pairings (from pgs 23-26 of Skyrms):
Players interact with a neighborhood (N, NE, E, SE, S, SW, W, NW) and imitate on the next round the action that produced the best payoff.
##### Answer:
Correct.

##### QUESTION 3
> ##### Question:
I understand that we use gamma for calculating the payoffs (e.g. S / (1-gamma)). Do we also use gamma to determine whether or not to continue the evolutionary process? Or do we simply let the program run for a set number of rounds?
##### Answer:
The most efficient approach is to figure out what strategy A against strategy B would earn given a particular gamma, V(A|B) for all A and B pairs. This becomes the payoff matrix, and you use replicator or imitator dynamics on the V(A|B)'s

## Brook's Questions:
A couple more Lab 2 hints/clarifications from Dr. Goodrich about using V(A|B):

If the population seems to converge too quickly/too slowly with utility V(A|B), remember it is relative fitness. That means you can always scale the utility to create slower dynamics if you want to.

With regards to imitator dynamics:
Suppose you have a T4T agent with two T4T neighbors, one AD neighbor, and one AC neighbor. The T4T agent would play all of it's neighbors and get it's total payoff: 2*V(T4T|T4T) + V(T4T|AD) + V(T4T|AC). Each of the T4T's neighbors would do the same calculation. The T4T agent would then switch it's strategy so that it uses the strategy from the neighbor with the highest payoff.

You have to tweak this just a little bit if you have corners (since a corner agent may only play two neighbors, you may want to normalize so that all agents are on the same scale by dividing the total utility by the number of neighbors) and you may want to use different neighbors than the NSEW neighborhoods that I implicitly used.