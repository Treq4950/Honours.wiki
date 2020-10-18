## Goals for week 4
#### * From reference [3]:
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Read and understand the definition of the evaluation function f.
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Read and understand the proof of why f never underestimates the probability of the best output difference.
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Analyze and understand the pseudo-code for the algorithm in page 54. 
#### * Start reading and understanding the Algorithm from reference [1] Velichkov, De Canniere, Preneel, UNAF: A Special Set of Additive Differences with Application to the Differential Analysis of ARX, FSE 2012, https://www.iacr.org/archive/fse2012/75490290/75490290.pdf

##
## Progress in achieving the weekly goals
#### 1) The definition of the evaluation function f:
* Vector X<sub>i</sub> = [x<sub>i,0</sub>  x<sub>i,1</sub>  ... x<sub>i,N-1</sub>] is a transition probability vector, where each entry is >= 0, and the sum of entries is <= 1.
* ||X<sub>i</sub>|| is the 1-norm of X<sub>i</sub> (sum of the absolute values of each entry).
* ||X<sub>i</sub>|| is calculated as ||A<sub>w[i]</sub>A<sub>w[i-1]</sub>...A<sub>w[0]</sub>C||

##
## Summary

* Most of the goals for week 3 were achieved, and, considering the circumstances, reasonable progress has been made. It is time, however, to start increasing the learning pace for the project. Week 5 is ahead, in which it is necessary to demonstrate the knowledge gained for the appropriate area, as well as the fact that I did not start implementing the actual algorithm.
