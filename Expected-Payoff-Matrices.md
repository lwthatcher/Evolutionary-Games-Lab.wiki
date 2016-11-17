# Expected Payoff
Dr. Goodrich gave a hint on how to avoid doing a bunch of repeated play simulations each generation, by finding the long-run expected payoff matrix. (Quoted below)

> The most efficient approach is to figure out what strategy A against strategy B would earn given a particular gamma, V(A|B) for all A and B pairs. This becomes the payoff matrix, and you use replicator or imitator dynamics on the V(A|B)'s.

## General Formula
The formula for the long term discounted expected reward is:

> V(A|B) = &#931;<sub>t=0</sub>[ &#947;<sup>t</sup> U<sub>1</sub>(A<sub>t</sub> | B<sub>t</sub>)]

## Games
We can store these pre-computed `V(A|B)` values here for the various games.

### Prisoner's Dilemma
#### Payoff Matrix
|   | C | D |
|---|---|---|
| **C** | (R, R) | (S, T) |
| **CD** | (T, S) | (P, P) |

#### Expected Payoff Matrix
|   | AC  | AD  | TfT | NTfT |
|---| --- | --- | --- | ---  |
|**AC**  | ?  | ?  | ? | ? |
|**AD**  | ?  | ?  | ? | ? |
|**TfT** | ?  | ?  | ? | ? |
|**NTfT**| ?  | ?  | ? | ? |