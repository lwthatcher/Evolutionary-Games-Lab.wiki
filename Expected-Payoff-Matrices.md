# Expected Payoff
Dr. Goodrich gave a hint on how to avoid doing a bunch of repeated play simulations each generation, by finding the long-run expected payoff matrix. (Quoted below)

> The most efficient approach is to figure out what strategy A against strategy B would earn given a particular gamma, V(A|B) for all A and B pairs. This becomes the payoff matrix, and you use replicator or imitator dynamics on the V(A|B)'s.

## General Formula
The formula for the long term discounted expected reward is:

> V(A|B) = &#931;<sub>t=0</sub>[ &#947;<sup>t</sup> U<sub>1</sub>(A<sub>t</sub> | B<sub>t</sub>)]

## Games
We can store these pre-computed `V(A|B)` values here for the various games:

### Prisoner's Dilemma
#### Payoff Matrix
|   | C | D |
|---|---|---|
| **C** | (R, R) | (S, T) |
| **CD** | (T, S) | (P, P) |

**Where:**
 - R = 3
 - T = 5
 - S = 1
 - P = 2

#### Expected Payoff Matrix
|   | AC  | AD  | TfT | NTfT |
|---| --- | --- | --- | ---  |
|**AC**  | <sup>R</sup>&frasl;<sub>1-&#947;</sub>  | <sup>S</sup>&frasl;<sub>1-&#947;</sub>  | <sup>R</sup>&frasl;<sub>1-&#947;</sub> | <sup>S</sup>&frasl;<sub>1-&#947;</sub> |
|**AD**  | <sup>T</sup>&frasl;<sub>1-&#947;</sub> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> | T + <sup>&#947;P</sup>&frasl;<sub>1-&#947;</sub> | S + <sup>T&#947;</sup>&frasl;<sub>1-&#947;</sub> |
|**TfT** | <sup>R</sup>&frasl;<sub>1-&#947;</sub>  | S + <sup>P&#947;</sup>&frasl;<sub>1-&#947;</sub> | <sup>R</sup>&frasl;<sub>1-&#947;</sub> | <u>S + P&#947; + T&#947;<sup>2</sup> + R&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> |
|**NTfT**| <sup>T</sup>&frasl;<sub>1-&#947;</sub>  | T + <sup>S&#947;</sup>&frasl;<sub>1-&#947;</sub>  | <u>T + P&#947; + S&#947;<sup>2</sup> + R&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> | <u>P + R&#947;</u><br/>1 - &#947;<sup>2</sup>|

 >**Note:** This should be read where the row is the first player, and the column the second. So the entry on row `AC` and column `AD` should be intepreted as: `V(AC | AD)`

### Stag Hunt

#### Payoff Matrix
|   | C | D |
|---|---|---|
| **C** | (5, 5) | (1, 3) |
| **CD** | (3, 1) | (3, 3) |

**Note:** This expected payoff matrix for this could be thought of the same as for the [Prisoner's Dilemma](https://github.com/lwthatcher/Evolutionary-Games-Lab/wiki/Expected-Payoff-Matrices#expected-payoff-matrix) above, using the following values:

 - R = 5
 - T = 3
 - S = 1
 - P = 3

#### Reformed Expected Payoff Matrix
This is the same payoff matrix as above, but since `P == T` we've re-written it by swapping out all of the `P` elements with `T`.

**Using:**
 - R = 5
 - T = 3
 - S = 1

|   | AC  | AD  | TfT | NTfT |
|---| --- | --- | --- | ---  |
|**AC**  | <sup>R</sup>&frasl;<sub>1-&#947;</sub>  | <sup>S</sup>&frasl;<sub>1-&#947;</sub>  | <sup>R</sup>&frasl;<sub>1-&#947;</sub> | <sup>S</sup>&frasl;<sub>1-&#947;</sub> |
|**AD**  | <sup>T</sup>&frasl;<sub>1-&#947;</sub> | <sup>T</sup>&frasl;<sub>1-&#947;</sub> | T + <sup>&#947;T</sup>&frasl;<sub>1-&#947;</sub> | S + <sup>T&#947;</sup>&frasl;<sub>1-&#947;</sub> |
|**TfT** | <sup>R</sup>&frasl;<sub>1-&#947;</sub>  | S + <sup>T&#947;</sup>&frasl;<sub>1-&#947;</sub> | <sup>R</sup>&frasl;<sub>1-&#947;</sub> | <u>S + T&#947; + T&#947;<sup>2</sup> + R&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> |
|**NTfT**| <sup>T</sup>&frasl;<sub>1-&#947;</sub>  | T + <sup>S&#947;</sup>&frasl;<sub>1-&#947;</sub>  | <u>T + T&#947; + S&#947;<sup>2</sup> + R&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> | <u>T + R&#947;</u><br/>1 - &#947;<sup>2</sup> |

### Battle of the Sexes
This matrix also allows choice of gender, which can be thought of as having 8 different strategies.

**Where:**
 - R = 3
 - T = 5
 - S = 1
 - P = 2

#### Battle of the Sexes Expected Payoff Matrix
|   |(H) AC  |(H) AD  |(H) TfT |(H) NTfT |(W) AC  |(W) AD  |(W) TfT |(W) NTfT |
|---| ------ | ------ | ------ | ------- | ------ | ------ | ------ | ------- |
|**(H) AC**|  <sup>P</sup>&frasl;<sub>1-&#947;</sub> |  <sup>S</sup>&frasl;<sub>1-&#947;</sub> |  <sup>P</sup>&frasl;<sub>1-&#947;</sub> |  <sup>S</sup>&frasl;<sub>1-&#947;</sub> |  <sup>R</sup>&frasl;<sub>1-&#947;</sub> |  <sup>S</sup>&frasl;<sub>1-&#947;</sub> |  <sup>R</sup>&frasl;<sub>1-&#947;</sub> |  <sup>S</sup>&frasl;<sub>1-&#947;</sub> |
|**(H) AD**|  <sup>P</sup>&frasl;<sub>1-&#947;</sub> |  <sup>R</sup>&frasl;<sub>1-&#947;</sub> |   P + <sup>&#947;R</sup>&frasl;<sub>1-&#947;</sub> | R + <sup>&#947;P</sup>&frasl;<sub>1-&#947;</sub> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> | <sup>T</sup>&frasl;<sub>1-&#947;</sub> | P + <sup>&#947;T</sup>&frasl;<sub>1-&#947;</sub> | T + <sup>&#947;P</sup>&frasl;<sub>1-&#947;</sub> |
|**(H) TfT**|  <sup>P</sup>&frasl;<sub>1-&#947;</sub> | S + <sup>&#947;R</sup>&frasl;<sub>1-&#947;</sub> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> | <u>S + R&#947; + P&#947;<sup>2</sup> + P&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup>  | <sup>R</sup>&frasl;<sub>1-&#947;</sub> |  S + <sup>&#947;T</sup>&frasl;<sub>1-&#947;</sub> | <sup>R</sup>&frasl;<sub>1-&#947;</sub> | <u>S + T&#947; + P&#947;<sup>2</sup> + R&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> |
|**(H) NTfT**|  <sup>P</sup>&frasl;<sub>1-&#947;</sub> | R + <sup>&#947;S</sup>&frasl;<sub>1-&#947;</sub> | <u>P + R&#947; + S&#947;<sup>2</sup> + P&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> | <u>R + P&#947;</u><br/>1 - &#947;<sup>2</sup> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> | T + <sup>&#947;S</sup>&frasl;<sub>1-&#947;</sub> | <u>P + T&#947; + S&#947;<sup>2</sup> + R&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> | <u>T + R&#947;</u><br/>1 - &#947;<sup>2</sup> |
|**(W) AC**|  <sup>T</sup>&frasl;<sub>1-&#947;</sub> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> | <sup>T</sup>&frasl;<sub>1-&#947;</sub> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> | <sup>R</sup>&frasl;<sub>1-&#947;</sub> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> | <sup>R</sup>&frasl;<sub>1-&#947;</sub> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> |
|**(W) AD**|  <sup>S</sup>&frasl;<sub>1-&#947;</sub> | <sup>R</sup>&frasl;<sub>1-&#947;</sub> | S + <sup>&#947;R</sup>&frasl;<sub>1-&#947;</sub> | R + <sup>&#947;S</sup>&frasl;<sub>1-&#947;</sub> | <sup>S</sup>&frasl;<sub>1-&#947;</sub> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> | S + <sup>&#947;P</sup>&frasl;<sub>1-&#947;</sub> | P + <sup>&#947;S</sup>&frasl;<sub>1-&#947;</sub> |
|**(W) TfT**|  <sup>T</sup>&frasl;<sub>1-&#947;</sub> | P + <sup>&#947;R</sup>&frasl;<sub>1-&#947;</sub> | <sup>T</sup>&frasl;<sub>1-&#947;</sub> | <u>P + R&#947; + S&#947;<sup>2</sup> + T&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> | <sup>R</sup>&frasl;<sub>1-&#947;</sub> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> | <sup>R</sup>&frasl;<sub>1-&#947;</sub> | <u>P + P&#947; + S&#947;<sup>2</sup> + R&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> |
|**(W) NTfT**|  <sup>S</sup>&frasl;<sub>1-&#947;</sub> | R + <sup>&#947;R</sup>&frasl;<sub>1-&#947;</sub>  | <u>S + R&#947; + P&#947;<sup>2</sup> + T&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> | <u>R + T&#947;</u><br/>1 - &#947;<sup>2</sup>  | <sup>S</sup>&frasl;<sub>1-&#947;</sub> | <sup>P</sup>&frasl;<sub>1-&#947;</sub> | <u>S + P&#947; + P&#947;<sup>2</sup> + R&#947;<sup>3</sup></u><br/>1-&#947;<sup>4</sup> | <u>P + R&#947;</u><br/>1 - &#947;<sup>2</sup> |