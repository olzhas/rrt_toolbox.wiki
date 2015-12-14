Welcome to the rrt_toolbox wiki!

## MATLAB implementation of RRT, RRT* and RRT*FN algorithms.


## What is RRT, RRT* and RRT*FN

* [[Rapidly-Exploring Random Tree (RRT)|Rapidly-Exploring Random Tree (RRT)]] is a sampling-based algorithm for
solving path planning problem. RRT provides feasable solution
if time of RRT tends to infinity.

* RRT* is a sampling-based algorithm for solving motion planning problem,
which is an probabilistically optimal variant of RRT. RRT* converges to the optimal solution asymptotically.

* RRT*FN is a sampling-based algorithm based on RRT*.
RRT*FN inherents asymptotical convergence to the optimal solution,
however RRT*FN implements it using less memory.

## How to use
The original package contains 3 files containing algorithm

* rrt.m
* rrt_star.m
* rrt_star_fn.m

and 2 files containing classes that enable algorithm to solve
problems for simple 2D mobile robot model and nDOF Redundant Manipulator
* FNSimple2D.m 
* FNSimple3D.m 
* FNRedundantManipulator.m

One can add other additional models implementing all methods mentioned in
rrt.m, rrt_star.m, rrt_star_fn.m


### Citation
If you use RRT*FN Toolbox for MATLAB in your research, we kindly ask you to include the following citation in your publications:

Olzhas Adiyatov and Huseyin Atakan Varol. Rapidly-exploring random tree based memory efficient motion
planning. _In Mechatronics and Automation (ICMA), 2013 IEEE International Conference on_, pages 354–359,
2013. DOI: http://dx.doi.org/10.1109/ICMA.2013.6617944  

```
@INPROCEEDINGS{6617944, 
    author={Adiyatov, O. and Varol, H.A.}, 
    booktitle={Mechatronics and Automation (ICMA), 2013 IEEE International Conference on}, 
    title={Rapidly-exploring random tree based memory efficient motion planning}, 
    year={2013}, 
    pages={354-359}, 
    keywords={navigation;optimal control;path planning;redundant manipulators;
    storage management;trees (mathematics);2D navigation problem;RRT* motion planning algorithm;
    high-dimensional redundant robot manipulation problem;path optimality;
    rapidly-exploring random tree based memory efficient motion planning;tree nodes;
    Convergence;Manipulators;Memory management;Planning;Trajectory;
    Motion Planning;Path Planning;Rapidly-Exploring Random Trees;Redundant Manipulators}, 
    doi={10.1109/ICMA.2013.6617944},}
```

###  Authors
* Olzhas Adiyatov oadiyatov[at]nu.edu.kz
* Atakan Varol

(c) 2013



[[http://arms.nu.edu.kz/research/matlab-toolbox-rrt-based-algorithms]]

### Installation
unzip the file in your favorite directory and you're ready to play with tool-set.

### Documentation
[[Documentation|Documentation]]
### Download

https://bitbucket.org/olzhas/rrt_star_fn/get/master.zip

[[License information|License information]]