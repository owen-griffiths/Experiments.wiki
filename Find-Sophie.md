Problem: [Find Sophie](http://www.facebook.com/careers/puzzles.php?puzzle_id=11)

My Solution: [Find Sophie Java Code](https://github.com/owen-griffiths/Experiments/tree/master/Find Sophie)

---

This is a form of travelling salesman problem, however with an extra dimension.  Rather than the minimum length path to visit all places, we also have to adjust for the probability of finding our goal at each place.  Thus, we are trying to minimize.  
\[ \sum_{i=1}^n p_i l_i \]
Where:  
 \( p_i = \) Probability that Sophie is hiding in place i  
 \( l_i = \) Length of path from Front Door to place i  
NB : We can visit the same place multiple times, so \( l_i \) is the length of path to the first visit to a place.


