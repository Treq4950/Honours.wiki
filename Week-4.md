## Goals for week 4
#### * From reference [3]:
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Read and understand the definition of the evaluation function f.
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. Read and understand the proof of why f never underestimates the probability of the best output difference.
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Analyze and understand the pseudo-code for the algorithm in page 54. 
#### * Start reading and understanding the Algorithm from reference [1] Velichkov, De Canniere, Preneel, UNAF: A Special Set of Additive Differences with Application to the Differential Analysis of ARX, FSE 2012, https://www.iacr.org/archive/fse2012/75490290/75490290.pdf

##
## Progress in achieving the weekly goals
#### 1) The definition of the evaluation function f:
* Below I will mention quite a few definitions in order to define and understand the f function. This isn't necessary in the weekly summary, but can prove to be helpful.
* Vector X<sub>i</sub> = [x<sub>i,0</sub>  x<sub>i,1</sub>  ... x<sub>i,N-1</sub>] is a transition probability vector, where each entry is >= 0, and the sum of entries is <= 1.
* ||X<sub>i</sub>|| is the 1-norm of X<sub>i</sub> (sum of the absolute values of each entry).
* The cost of the node at level i is ||X<sub>i</sub>||
* ||X<sub>i</sub>|| is calculated as ||A<sub>w[i]</sub>A<sub>w[i-1]</sub>...A<sub>w[0]</sub>C||, which looks almost the same as the number of paths between (s<sub>1</sub>[0], s<sub>2</sub>[0]) and any of the 4 end states (s<sub>1</sub>[n], s<sub>2</sub>[n]). Except, in this case, we don't have L at the start, and we start multiplying matrices from the index downwards, instead of from n-1.
* H<sub>r</sub> is a column vector 1xN, of which the r-th element (counting from 0) is 1 and all other elements are 0
* We define a sequence of row vectors (defining a matrix) G<sub>i,r </sub>, 0<=r<N, 0<=i<n.
* Each G<sub>i, r</sub> is LA<sub>w[n-1]</sub>A<sub>w[n-2]</sub>...A<sub>w[i+1]</sub> (the remaining terms from X<sub>i</sub>), where each matrix A is chose such that G<sub>i, r</sub>H<sub>r</sub> is maximized.
* Finally, we arrive at the definition for the evaluation function f for a node at level i --> [Definition](https://prnt.sc/v21uxe)

#### 2) Proof that the evaluation function f never underestimates the probability of the best output difference:
* There is no need to provide a rigorous proof in the summary. Every step of the proof was understood and, if needed for revision, it is available in page 52 of reference [3].
* This proof was essential in proving that the A* algorithm will always guarantee an optimal solution.

#### 3) Summary for the [pseudo-code of the algorithm](https://prnt.sc/v22vaf) in page 54:
* From the definition and proof for the evaluation function f, I understood why the function is optimal. Additionally, I understood how A* is used and ran multiple times at each level i in the binary tree, starting with the MSB (or level n-1), then on the 2 MSBs, etc... A* is used to find the next optimal matrix A in the sequence LA...C at each step and we choose from 2 matrices. For example, we choose between Matrix A<sub>000</sub> and A<sub>001</sub>, as α = 0, β = 0 (for this specific example) are given inputs.
* The pseudo code was thoroughly analyzed and understood and should be very useful.
#### 4) Appendix C in reference [1]:
* Apparently, appendix C and the pseudo code for the algorithm in reference [1] is identical material to what I read in reference [3]. The rest of the material is very technical, and I think it is fair to discuss which other parts of reference [1], if any, I should cover before getting my hands on implementing the algorithm.

##
## Summary

* Goals for week 4 were achieved and reasonable progress has been made. Additionally, I revised everything learnt up to this point and gained confidence in my understanding of the subject. Week 5 is ahead, in which it is necessary to write around 5 pages for the [background chapter](https://www.inf.ed.ac.uk/teaching/courses/proj/background.html). We will then discuss it in the next meeting on Monday in Week 6 and jointly fill out [this form](http://cpc.cx/sFB). This will be the goal for Week 5 and will not be evaluted. I think I have gained enough knowledge on this topic to start implementing the actual algorithm. Work on the implementation of the algorithm can begin in week 6.
