# Face Bull

## Problem

See [Facebull Source](http://www.facebook.com/careers/puzzles.php?puzzle_id=1)

Facebook's Chemical Industry Applications lab has been researching new ways to provide chemical stimulants to keep its engineers productive and awake. Research has isolated a series of chemical compounds when present together in sugar water, are the active ingredients of the next iteration of super-energy drink.

These chemical compounds are similar, any one compound can be used in a chemical reaction to create any other compound. Although the actual chemical reaction is negligibly cheap to cause, it requires specific expensive machinery (and catalysts) for each reaction. Machinery is specifically tailored to take one compound, and convert it into a different compound. Each machine has a purchase cost, a starting compound, and the final compound it produces. Facebook's lab must acquire enough machinery to ensure it can create all the necessary compounds no matter what compounds are available on the market. 

## Solution

[Source Code](https://github.com/owen-griffiths/Experiments/tree/master/FaceBull)

The problem is to find the cheapest set of machines that produces a fully connected graph of all compounds (i.e. if we do a [Floyd Warshall](http://en.wikipedia.org/wiki/Floyd%E2%80%93Warshall_algorithm), all elements in the matrix should be < infinity.

**General search progression**
We maintain a priority queue of states.  Each state contains:

* AddedMachines : set of machines already added (initially empty)
* AvailableMachines : set of machines which are still available to be added
* Connectivity : the connectivity matrix using AddedMachines (initially identity matrix)
* Cost : total cost of machines added
* Consumed : set of Compounds consumed by at least 1 machine in AddedMachines
* Produced : set of Compounds produced by at least 1 machine in AddedMachines
* Penalty : minimum cost of machines which must be added to get a fully connected set (see below).

Each state dequeued falls into 3 cases:

* Fully connected - the best solution
* Not fully connected and available machines is empty set - ignore
* Not fully connected with non-empty available machines

The last type of state (by far the majority) can be extended into 2 child states, which are in turn enqueued.  The next candidate machine is taken from the available set.  One child includes the candidate machine, the other skips it.  In both cases, the child's AvailableMachines is the parent's AvailableMachines minus the candidate machine.

This is a brute force of all combinations of machines, which will have running time \( 2^{MachineCount} \).  A brute force search quickly becomes infeasible (for example, one of the test problems has 260 machines in it).  My solution limits the search by:

* Using a breath first search to only enumerate combinations with cost <= optimal (still lots!)
* Using a cost penalty to defer processing sub-optimal states
* Avoiding adding redundant machines
* Using a quick check to cull useless sub-trees


**Cost Penalty**
For the graph to be fully connected, then all compounds must have both a machine which consumes it, and a machine which produces it.  The state maintains a flag for each compound to determine if this set of machines produces it.  Each compound also tracks the cheapest machine that can produce it.  Summing these minimums for each compound not yet produced gives a lower bound on the extra cost to produce a solution.  

The same can be done for compounds not yet consumed by the set.  The overall penalty is then the maximum of these 2 
penalties.

**Avoiding Redundant Machines**
Each state tracks the connectivity matrix for the machines that have already been included.  If the candidate machine's Input and Output are already connected (by some set of existing AddedMachines), there is no benefit in adding it.  Thus, only 1 child state is produced.

**Culling**
When a child is produced that skips the candidate machine, this may be the root of a tree that contains no solutions (i.e. the candidate machine is essential to produce a fully connected graph).  If we can detect this, we can cull whole sub-trees.

The sub tree root at a state will contain combinations of machines in the union of AddedMachines and AvailableMachines.
My solution uses a conservative check, which detects if the candidate machine is sole member of this union which produces any given compound, and similarly for consuming.  If so, there is no need to generate the child which skips it.  This check is conservative, but testing indicates the extra saved reductions from a more thorough check are more than made up for by the expense of checking more thoroughly.
