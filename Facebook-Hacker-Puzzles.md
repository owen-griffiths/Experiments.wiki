Facebook ran a programming challenge this year.  I didn't know about it at the time - just came across it recently, and decided to have a go at some of the problems.

Problem: [Problem 2 - "Safest Place" from 2011 Facebook Hacker Cup final](http://www.facebook.com/notes/facebook-hacker-cup/facebook-hacker-cup-finals/208549245827651)

My Solution: https://github.com/owen-griffiths/Experiments/tree/master/SpaceCube

The problem involves calculating the longest distance between 200 positions (Bombs) and 1000 * 1000 * 1000 possible locations.  Brute force search would have 200 billion steps, which is too expensive.

My solution breaks the cube into lines at each (X, Y).  Each bomb is projected onto this line in a constant time operation, i.e. a range of Z values with the current best known radius is identified.  These need not be rechecked.  This step is the most time-consuming part of the search, and has 200 million steps, which is feasabily on modern hardware (the run times on my test set were around 20 seconds to find the best answer).

The gaps are then checked for distance to bomb.  All gaps are guarenteed to be further away than the previous solution, which means this part of the algorithm cannot run very often (typically <= 100 radius improvements are made).

---

Problem: [Breathalyzer](http://www.facebook.com/careers/puzzles.php?puzzle_id=17)

My Solution: https://github.com/owen-griffiths/Experiments/tree/master/Breathalyzer

