# Problem

See [Facebook Source](http://www.facebook.com/careers/puzzles.php?puzzle_id=1)

Facebook's Chemical Industry Applications lab has been researching new ways to provide chemical stimulants to keep its engineers productive and awake. Research has isolated a series of chemical compounds when present together in sugar water, are the active ingredients of the next iteration of super-energy drink.

These chemical compounds are similar, any one compound can be used in a chemical reaction to create any other compound. Although the actual chemical reaction is negligibly cheap to cause, it requires specific expensive machinery (and catalysts) for each reaction. Machinery is specifically tailored to take one compound, and convert it into a different compound. Each machine has a purchase cost, a starting compound, and the final compound it produces. Facebook's lab must acquire enough machinery to ensure it can create all the necessary compounds no matter what compounds are available on the market. 

# Solution

The problem is to find the cheapest set of machines that produces a fully connected graph of all compounds (i.e. if we do a [Floyd Warshall](http://en.wikipedia.org/wiki/Floyd%E2%80%93Warshall_algorithm), all elements in the matrix should be < infinity.

We can do a brute force of all combinations of machines, and check the connectivity.  However, this will have running time n!, which rapidly gets out of hand.  My solution limits the search by:

* Using a breath first search to only enumerate combinations with cost <= optimal (still lots!)
* Using a cost penalty to defer more sub-optimal states
* Using a quick check to cull useless sub-trees

# Cost Penalty

# Culling