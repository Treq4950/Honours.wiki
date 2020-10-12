## Goals for week 3
#### * Create a github wiki page for keeping track of the state of this project.
#### * Revise the following algorithms from earlier years:
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Dijkstra's shortest path
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. A*
#### * Reference [3] - V. Velichkov, Recent Methods for Cryptanalysis of Symmetric-key Cryptographic Algorithms, PhD thesis, http://www.cosic.esat.kuleuven.be/publications/thesis-197.pdf
#### * If possible, start reading and understanding the Algorithm from reference [1] Velichkov, De Canniere, Preneel, UNAF: A Special Set of Additive Differences with Application to the Differential Analysis of ARX, FSE 2012, https://www.iacr.org/archive/fse2012/75490290/75490290.pdf

##
## Progress in achieving the weekly goals
#### 1) The github wiki page:
* Created an easy to follow structure for the wiki page
#### 2) Revision of Dijkstra's algorithm:
* Watched and understood an introduction to Dijkstra's algorithm on Youtube.
* Read about Dijkstra's algorithm on Wikipedia.
#### 3) Revision of A*:
* Watched and understood an introduction to the A* search algorithm on Youtube.
* Read about the A* search algorithm on Wikipedia.
#### 4) Revision of things learnt in Week 2 + Our Algorithm (finding the highest probability output difference from a given operation):
* Remembered and better understood the definition of an S-function.
* Understood why addition modulo 2<sup>n</sup> is an S-function.
* Understood the difference between a T-function and an S-function - Understood that S-functions are subsets of T-functions (a more strict definition), as well as understood why squaring modulo 2<sup>n</sup> is a T-function, but not an S function.
* Understood the definition for the XOR differential probability of addition modulo 2<sup>n</sup> (xdp<sup>+</sup>).
* Understood that the alfa, beta and gama symbols represent fixed xor differences.
* Understood the form of the S-function that is used compute the probability (xdp<sup>+</sup>).
* Understood the bipartite graph representation, how to construct it using equations 2.8-2.12 and 2.13-2.19 in page 32 and why there are 8 possible subraphs in total (for every value of the 3-tuple of fixed diferences (α, β, γ)). 
* Reconstructed the 8 graphs myself and tried creating paths using equations 2.8-2.19 for different α, β, γ values.
* Understood how the biadjcency matrices of appropriate α, β, γ values (e.g., A<sub>000</sub>) from appendix A.1 are constructed using the subgraphs that I constructed from appendix A.2.
* Understood how the multiplication of these matrices along with 2 custom matrices in a certain order gives us the number of paths #P, which can then be used directly to calculate the differential probability xdp<sup>+</sup>.
* Understood that the computation for the probability adp<sup>⊕</sup> can be derived using matrices in the same way as for xdp<sup>+</sup>.
* Found out that the problem of finding an output difference γ such that its probability over all possible output differences is maximal is equivalent to finding a shortest path in a node-weighted binary tree.
* Made the connection between what I learnt about A* and how it can be used in this algorithm.
* Understood that A* is a good choice, because it guarantees that the optimal solution will be found, provided that the evaluation function f never underestimates the probability of the best output difference. 
* To-Do: Read and understand the following:
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Read and understand the definition of the evaluation function f.
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Read and understand the proof of why f never underestimates the probability of the best output difference.
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Spend a great amount of time analyzing the pseudo-code for the algorithm in page 54. Understand each line, try examples to get comfortable with the notation and getting an intuition why things behave the way they behave.
#### 5) Progress with the material on The Algorithm described in reference [1]:
* I did not make any progress with reference [1] because of the large number of deadlines for various assignments and courseworks I had due this week.

##
## Summary

* Most of the goals for week 3 were achieved, and, considering the circumstances, reasonable progress has been made. It is time, however, to start increasing the learning pace for the project. Week 5 is ahead, in which it is necessary to demonstrate the knowledge gained for the appropriate area, as well as the fact that I did not start implementing the actual algorithm.
