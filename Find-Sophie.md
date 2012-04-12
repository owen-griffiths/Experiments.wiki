Problem: [Find Sophie](http://www.facebook.com/careers/puzzles.php?puzzle_id=11)

My Solution: [Find Sophie Java Code](https://github.com/owen-griffiths/Experiments/tree/master/Find Sophie)

---

This is a form of travelling salesman problem, however with an extra dimension.  Rather than the minimum length path to visit all places, we also have to adjust for the probability of finding our goal at each place.  Thus, we are trying to minimize.  
\[ \sum_{i=1}^n p_i l_i \]

Where:  
 \( p_i = \) Probability that Sophie is hiding in place i  
 \( l_i = \) Length of path from Front Door to place i  
NB : We can visit the same place multiple times, so \( l_i \) is the length of path to the first visit to a place.

---

My solution is a depth first search with a priority queue, thus once I have popped off a path that visits all locations I have the best answer.  Otherwise, I extend the path to each place connected to the top path's destination, and add each of these to the queue.

As it is, this is a brute force search and quickly becomes infeasable.  I have 2 optimizations to limit the amount of searching.

**Cost Penalty**  
For any incomplete path, we have a set of places we have yet to visit.  My states tracks the total probability of this set in the m_probLeft field on State.  We don't know the order we will visit them in yet, so we don't know the \( l_i \) for the above equation.  However, we know the path length to subsequent places with be >= our current path length.  Thus, we can calculate a lower bound with:  
Cost so far + (Remaining Probabilty * Current Path Length).

This is an implementation of an [A* algorithm](http://en.wikipedia.org/wiki/A*_search_algorithm).  Many sub-optimal states are deferred in the queue, so they are not popped off before the final answer.


**Path Domination**  
Each path popped off the queue has a set of locations already visited, as well as the destination of the path.  The set of descendant states reached will be the same for all path with these 2 properties in common (i.e. for 2 paths A - B - C - D and A - C - B - D, each will reach the same set of child paths.
If we have already popped off a path with the same terminus, and visiting all the same locations, we will never be able to find a better solution, and the new state can be abondoned.  Further, if the previous state has visited extra locations, it can also dominate the new state.  This prevents generation of a whole tree of states, rooted in the dominated state.  
This also works together with the above penalty function.  Consider these 2 paths:  


 \( Path_a \) = A - B - C - D (Cost 12 Length 40 Prob Left 0.3)  
 \( Path_b \) = A - C - D (Cost 10 Length 30 Prob Left 0.5)  

With no penalty, b will be popped off first, and processed before a is known about.  However, adjusting the queue priority based on the above described Cost Penalty gives the following:

 \( PenalizedCost_a \) = 12 + 40 * 0.3 = 24  
 \( PenalizedCost_b \) = 10 + 30 * 0.5 = 25


With the penalty applied, \( Path_a \) will be popped off first, and \( Path_b \) can be ignored when it is popped.