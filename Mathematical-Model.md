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

# Problem with the objective function

* $\min - Z_i^\prime Z_i$ = $\min-\sum_{j}Z_{ij}^\prime Z_{ij}$
* As you can see, $Z_i$ and $Z_i^\prime$ are not binary anymore thus, the inner multiplication is not a good target
* We change it to the $\min ||Z_i - Z_i^\prime||$





