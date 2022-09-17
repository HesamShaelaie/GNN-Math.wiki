# Starting point

![image](https://user-images.githubusercontent.com/70237452/190627512-2b481ac1-5aed-4433-80e4-0c2cf9dd0085.png)

with 

* $Z=A^kX\theta$
* $A$ as input matrix of $n \times n$ 
* $X$ with a dimension of $n\times d_1$
* $\theta$ with a dimension of $d_1\times d_2$


# deeper look at the objective function

![image](https://user-images.githubusercontent.com/70237452/190630118-0b0a7613-e4b2-475d-bf9d-c42db155fe5a.png)

This means we have $QP$ since we have $n^2$ quadratic terms in the objective function.

![image](https://user-images.githubusercontent.com/70237452/190630350-fcf61e9b-62c5-41ff-a173-5a8b08b60027.png)



# Model in the proposal

![image](https://user-images.githubusercontent.com/70237452/190633590-75c3027e-c72e-492f-8a35-417b96b05258.png)

## Problem with the objective function

* $\min - Z_i^\prime Z_i$ = $\min-\sum_{j}Z_{ij}^\prime Z_{ij}$
* As you can see, $Z_i$ and $Z_i^\prime$ are not binary anymore thus, the inner product is not a good option
* We change it to the $\min ||Z_i - Z_i^\prime||$

## Connectivity constraint
We can have the connectivity constraint from the following mathematical inequality

$$\sum_{i\in \Gamma, j\in N\backslash \Gamma} y_{ij} \geq 1, \forall \Gamma \subset N$$

* $\Gamma$ is any subset of the original graph with a size greater than 1
* The concept of connectivity comes from connecting any subset $\Gamma$ to the rest of the graph with at least one edge; this concept has a problem. The above constraint considers only undirected graphs. 
* For the directed graph, we need some assumptions; one of the easiest ones is

one for going out
$$\sum_{i\in \Gamma, j\in N\backslash \Gamma} y_{ij} \geq 1, \forall \Gamma \subset N$$
one for coming in
$$\sum_{j\in \Gamma, i\in N\backslash \Gamma} y_{ij} \geq 1, \forall \Gamma \subset N$$


## Connectivity constraints on a picture:
We started to solve the problem in generated data, and the result was as follows

Input data:

![image (1)](https://user-images.githubusercontent.com/70237452/190836723-953bfe9f-0d75-494f-bff0-4afc0c562668.png)

The result:

![image (2)](https://user-images.githubusercontent.com/70237452/190836736-291edd6c-a1ec-41e9-90b7-097c2e586cdd.png)

As you can see, the connectivity constraint tries to connect all the nodes to the hub, which does not make sense for the traffic. 


Nodes:
1. square = center
2. blue circles = nodes in the optimization
3. blue circles with red border = nodes in the optimal solution
4. gray circles nodes that are not in the optimization (there are in the problem but in optimization, since we cannot reach them from the central node)

Edges:
1. gray -> not used in the optimization
2. black -> used in optimization
3. red -> used in the optimal solution

With connectivity constraints:
![WithConnectivityC](https://user-images.githubusercontent.com/70237452/190649712-b68d88ad-1f8a-4db7-a801-04334a451273.png)

Without connectivity constraints:
![WithoutConnectivityC](https://user-images.githubusercontent.com/70237452/190649730-9e51b7c4-9cc5-44b6-bafa-cc4e1446f239.png)




