I was writing some code to perform walk calculations, basically a classic Dijkstra shortest path algorithm (see [Wikipedia](http://en.wikipedia.org/wiki/Dijkstra's_algorithm)).  The running time of this algorithm is often dominated by the implementation of the priority queue.  With a standard binary heap, each insert and deleteMin has complexity O(log N).


A well known way of improving the running time is by implementing the queue as an array of linked lists, indexed by the length of the path to reach a node.  I use the term Bucket Queue for this data structure.  Bucket Queue has O(1) running time for both insert and deleteMin, assuming that the cost distribution of queue entries is not sparse.  For example if we reach 1,000 nodes with a cost range of 1,000,000 units, we will spend longer scanning the array that we would doing 1,000 log N operations on a binary heap.


Here is a diagrammatic representation of a queue, in both the heap and array of linked listed representations.  Both queues contain the items 3, 5a, 5b, 7 and 8.

![Heap vs Bucket Queue](https://github.com/owen-griffiths/Experiments/raw/master/Img/HeapVBucket.png)

Bucket Queue is simple to implement, and performs well.  However, it adds the restriction that we must know a priori what maximum cost will be used.  We also must allocate an array with number of elements >= this maximum cost.  This requirement is a problem for a more general algorithm that may be calculating a walk of a few hundred metres, or possibly a cross country drive of 1000’s of kilometres.


To deal with this, I modified Bucket Queue to add an overflow list.  Any item inserted that does not fit into a bucket is simply added to the overflow, which keeps the insert operation simple.  The deleteMin operation is also the same, until we find all our buckets are empty.  If the overflow list is not empty, we offset the cost range for our buckets (i.e. we use the same array, but have an offset integer we add to).  The first bucket now corresponds to the lowest cost item in the overflow list.  All items in the overflow list are then re-inserted into the queue.  It is possible, but rare, that an item may go into the overflow list again.  We are now guaranteed that our first bucket is not empty.


Let’s see this in action.  Here is the queue with 5 buckets, again with items 3, 5a, 5b, 7 and 8.  There is no order for items in the Overflow list.  This doesn’t matter, as we always scan the entire list whenever we read from it.

![Initial Bucket](https://github.com/owen-griffiths/Experiments/raw/master/Img/InitialBucket.png)

After a deleteMin, the green coloured item 3 will be removed.  All buckets are then empty.  If another deleteMin occurs, the queue will be transformed into the following.  The 5b item will then be removed.

![Bucket after Overflow Processed](https://github.com/owen-griffiths/Experiments/raw/master/Img/BucketAfterOverflow.png)

Effectively, our buckets become a cache of the most frequently accessed costs in the queue.  If we choose a bucket count much greater than the average arc length, we get relatively few items going through the overflow queue (< 1% in our testing).  NB, this implementation relies on items being added into the queue at costs >= the most recently removed item, which is always the case for a Dikstra search.

Using this data structure we can implement flexible, high performance shortest path calculations, able to generate thousands of paths per second on a modern Core-i7 system.
