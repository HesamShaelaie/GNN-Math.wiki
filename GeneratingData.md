We started by generating random data:

![41_O](https://user-images.githubusercontent.com/70237452/190677658-7fe60d8d-8390-43e1-948d-b5273aba0b32.png)

Then we assumed we didn't want any edge to cross any other edge, so we went for [Delaunay triangulation](https://en.wikipedia.org/wiki/Delaunay_triangulation), and the result is as follows

![image](https://user-images.githubusercontent.com/70237452/190677874-2ccc87cd-f848-406a-a2c7-d5349c40c38e.png)


*** 

# Required files to generate data:

1. data.py
2. arg_pars.py
3. CreatFile.py

You need to put the file in one folder and run the following code:

```
>> python3 data.py -tn 20 -d1 12 -d2 14 -sr 5 -f1 0.4 -f2 0.5 -ti 5

```
***

# Argements and inputs

Table of the variables and argument of the funtion is provided bellow:


| Variable | Argument | Description  | Default value  |
| :---:   | :-: | :-: | :-: |
| n | -tn | Total number of nodes which create N by N adjacency matrix | 10 |
| d1 | -d1 | Dimension of matrix X which is N by D1 | 3 |
| d2 | -d2 | Dimension of matrix theta which is D1 by D2 | 4 |
| sr | -sr | Selected row in the matrix | 2 |
| fr | -f1 | Density of the adjacency matrix | 0.6 |
| cn | -f2 | Condition of the problem - upper bound on #edges | 0.5 |
| ti | -ti | Total instances to generate | 10 |


You can change default values by the following command:
```
>> python3 data.py -tn 20 -d1 12 -d2 14 -sr 5 -f1 0.4 -f2 0.5 -ti 5
```

You can use the help to get brief information on each arg:
```
>> python3 data.py -h
```



# Outputs:

```
=========================================================
=========================================================
Namespace(N=20, D1=12, D2=14, SR=5, Fr=0.4, Cn=0.3, TI=5)
=========================================================
=========================================================

Press y to continue and any other key to exit!
```

You will find the generated data are in format of pickle file in the folder "GNNINPUT". Output data are named by increasing integer values, but you can find detail of each one in the "GeneralInfo.txt".

Content of each pickle is a dictionary with keys of

| Key | Description | Size |
| :---: | :-: | :-: |
| A |  Adjacency matrix | n by n | 
| X | Feature matrix | n by d1 |
| T | Converting matrix | d1 by d2 |
| R | Selected node | 1 by 1 |
| L | Upper bound on number of edges | 1 by 1 |
