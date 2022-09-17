# Idea of using $A^m$ instead of $A$ in the model

Why we are using this idea? If you look at the following picture, you can guess what the problem is. 

Info on pictures:
* blue nodes are sensors on the road
* red node is the hub which we want to predict the traffic for it
* black lines are the edges connecting nodes (sensors) to each other, and they are sections of a road on the map

![image (3)](https://user-images.githubusercontent.com/70237452/190836979-f90a8680-0357-4766-9197-8d953677d280.png)

and for specific hub node 

![image (4)](https://user-images.githubusercontent.com/70237452/190836986-78bf2609-a481-453d-8eac-b013c9377b84.png)

As you can see, only very few edges are connected to the hub node, which can be at most 6 in the best-case scenario; thus, optimization over these six edges is trivial, and you can even guess the answer by having a look at the problem. In order to make the problem more complicated, we decided to extend the length of connection of the hub to its neighbors. For this goal, we went for the idea of the $A^m$.

***
# Meaning of the $A^m$ in the objective function
We have $Y^2X\theta$ in the objective function, and $Y$ is going to replacement for $A$ in the $A^2X\theta$; thus, $A^2$ means the hub will have access to all the sensors with the exact length of two. As a result, the mathematical model tries to find $Y^2$ matches this description. Now consider the following ideas. 

1. What if we use $A^2$ instead of $A$ in the objective function? This means we have $(A^2)^2$ in the obj, and that shows paths with the length of exactly 4 in the problem. 
2. what if we use $A'=A^2+A$ instead of $A$ in the objective function? You got the idea. You can compare the problem with $A^5$ with $A$ in the following pictures. 

Problem with $A$

![image (5)](https://user-images.githubusercontent.com/70237452/190840064-42e66dcb-96cc-44a2-b35b-80c567b24803.png)

problem with $A^5$

![image (6)](https://user-images.githubusercontent.com/70237452/190840072-4a1e4f54-18b7-4459-b3e6-29ad5d816120.png)


# Problems with this idea

1. $A^m$ is not going to be zero and one anymore. Thus we need to make it a binary matrix. One easy fix for this problem is using $a^m_{ij}>0$ then $a^m_{ij}=1$, but by this act, we are losing some important data. 
2. In case we are using $A$ in obj, the $Y_{ij}=1$ means one direct edge between $i$ and $j$, but in the case, we are using $A^m$ and $Y_{ij}=1$, we cannot say there is a direct edge between the node $i$ and $j$. This brings two problem
   * How do we show the edge on the map?
   * How do put restrictions on the number of edges has been used for the problem? Since $Y_{ij}$ is not going to show the direct edge anymore. 



