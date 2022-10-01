```mermaid
    gitGraph
       commit
       commit
       commit
       branch develop
       commit
       commit
       commit
       checkout main
       commit
       commit
```

---
So we have the $Y^2XT$ and $Z^2XT$ and the dimension of the them are 

* Y: $n$ by $n$
* A: $n$ by $n$
* X: $n$ by $d_1$
* T: $d_1$ by $d_2$

---
In order to find out about the prediction of the SGNN on the one or more nodes we came up with the following objective function

$$\sum_{i \in I}\sum_{j\in d_2} Z_{ij} $$

$Z$ is a matrix with size of $n$ by $d_2$ and for each node we have the prediction of $Z_i$ which is a vector of size $1 \times d_2$ and $I$ is the subset of the original nodes. 








