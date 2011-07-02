# 12 Balls

## Premise

* You have twelve (12) balls and a set of balance scales.
* One (1) of the balls is a different weight to the other eleven (11) balls.
* You are allowed to use the balance scales three (3) times.
* You need to determine which ball is the “odd one out” and whether it is heavier or lighter than the other balls.

## Solution

Below is a diagram showing the decision tree to go through.  Where multiple branches are just variations on the same pattern, only 1 instance has been expanded.

We get 3 weighs, each of which has 3 possible outcomes (Lighter, heavier, same).  At the start, we have 24 possible outcomes - 12 balls which could be the odd one out, times 2 possible variations (heavier or lighter).  Our binary search training tells us to put 6 balls on each side.  However, we then loose information, as the scales can never balance.  This would cut our search space into 2 12-possibility branches, which can then not be resolved with the remaining 2 weighs.

Instead we put 4 balls on each side.  This divides the possibilities perfectly into 3 groups of 8.  The next weigh must divide each of these into 3, 3 and 2 possibilities, then the final weigh down to 1.

The main tricks are: 
 
* If the first 8 are equal, we keep one of them as a reference
* If the first 8 mismatch, we use one of the 4 unweighed balls as the reference
* If we narrow the possible odd balls to 2 : 1 which might heavy, 1 which might be light, we can resolve with a single weigh, but we do not weigh them against each other (we weigh either against a reference ball)
* If we narrow the possible odd balls to 3, we can resolve with a single weigh as long as they are not all biased the same way (i.e. we have 2 that might be heavy and 1 that might be light, or vica versa).  We just weigh the 2 that have the same bias (2+1 case in the diagram).


![Decision tree](https://raw.github.com/owen-griffiths/Experiments/master/Img/12%20Balls.png)