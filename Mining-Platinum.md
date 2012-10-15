As part of our optimisation study group at work, someone posed the following problem:

## Description:
It is the year 2374. You are the captain of the cargo ship Hodios which does the cargo run to the mining planet XC-472. You have just landed to drop off your latest cargo of supplies to the settlement where they mine the incredibly valuable platinum. Just after you arrive, however, disaster strikes. It turns out that because of the vast amounts of mining done in the planet it is about to collapse in on itself. The miners flee in their own ships, leaving you one last chance to take as many of the already mined and processed platinum bars as you possibly can off the planet. You find 100 of them at the spaceport near your ship.
There are a few issues though:

* Platinum is very heavy. You have plenty of space in your ship but you have no idea if you can carry off all of the available bars, or even if a single bar will weigh your ship down too much.
* Your company helpfully provided you with three identical sets of scales, but unhelpfully the display on them is broken. However, each is designed so that it will break when loaded with exactly the same amount of cargo that would also prevent your ship from taking off.
* Due to the obvious time constraints, you need to determine how many platinum bars you can take as quickly as possible. You can load the platinum bars onto a scale with a nearby crane. Whether you do this one at a time or as a group makes no difference to the time it takes, but the crane is slow to move so you want to minimize the number of times you load bars onto the scales. Taking bars off the scales is, however, very easy.

You are leaving the scales on the planet, so there is no problem if all are broken. So you plan to add weights the first scale in groups until it breaks (if it does), and then use that information to add weights to the second scale until it breaks, and then finally use the third scale to determine exactly how much platinum you can take. You want to do this in a fashion that results in as few uses of the crane to load bars on to the scales as possible. However, given you don’t know how many bars you can take, the key is to minimize the worst case number of crane movements you will require.

You want to write a quick program to calculate this worst case value. Being a programmer, of course you make your program generic for the number of bars available and number of scales you have.

## Problem:
Write a console application that takes two command line parameters: B, the numbers of platinum bars available to you and S, the number of scales you have. The program should return f(B,S), the minimum number of times you will have to use the crane to move bars onto the scales in the worst case.

## First Try

My first solution was a recursive divide and conquer, with memorization.  The running complexity is O(b<sup>2</sup>s).  I put a couple of short-cuts in, which significantly reduced running time (though without obvious improvements to the O complexity).

**Early Termination**

In the MinWeighsLinear function, the loop terminates if the estimate ever goes up.  This is because we are finding the minimum of a function which is in turn the maximum 2 monotonic functions, on increasing the other decreasing.  If the scale holds, the more you put on, the more you will learn.  Thus, this side decreases as the initial weigh increases.  Conversely, if the scale breaks, the more you had on, the less you learn.
The overall function, is then "V" shaped, and once the value starts increasing, it can never go down again.  Thus, you have already found the overall minimum.

**Lower Bound for 1<sup>st</sup> Weigh**

The code which calls MinWeighsLinear determines a lower bound for the optimal number of bars to try in the first weighing.  This is calculated by recursively dividing the "b" sized search space into equal pieces, with s levels of recursion.  This corresponds to using your scales to do s linear scans of increasingly granular regions of the search space, as shown below.  The first scale is used to determine which big region the answer is in.  Given a big region, the second scale is determines which small region the answer is in, etc.

		|               |               |

		|       |       |       |       |

		|   |   |   |   |   |   |   |   |

This strategy divided the b bars into b<sup>1/s</sup> sections, each of size b<sup>(s-1)/s</sup>.  Ideally the sections would be larger at the beginning (i.e. if the scale breaks the first time, you more weighs up your sleeve to search inside the first section).  Thus, this value is a lower bound for the true optimal value.  NB if the number scales become high enough, this formula can say to put more than 50% on first, which is never optimal (you can't beat a binary search no matter how many scales you have, so the first weigh should never have more than b/2 bars).

**F# code**

	let rec MinWeighsCache (cache : int [,]) (b : int) (s : int) =
		if (s = 1) || (b <= 2) then
			b
		else 
			if cache.[b, s] = 0 then
				let MinWeighsWithFirst (first : int) =
					let ifBreaks = MinWeighsCache cache (first-1) (s-1)
					let ifHolds = MinWeighsCache cache (b - first) s
					1 + (max ifBreaks ifHolds)
					
				let rec MinWeighsLinear (nextTry : int) (maxFirst : int) (minSoFar : int) =
					if nextTry > maxFirst then
						minSoFar
					else
						let bestForThisTry = MinWeighsWithFirst nextTry
						if bestForThisTry > minSoFar then
							minSoFar // once we start going up, we can terminate
						else
							MinWeighsLinear (nextTry+1) maxFirst bestForThisTry

				let fb = float b
				let fs = float s
				let pwr = (fs - 1.0) / fs
				let flb = Math.Pow(fb, pwr)
				let lowerBound = min (b/2) (int flb)

				cache.[b, s] <- MinWeighsLinear lowerBound (b-1) Int32.MaxValue

			cache.[b, s]

	let MinWeighs b s =
		let cache = Array2D.create (b+1) (s+1) 0
		let result = MinWeighsCache cache b s
		result


## Second Try

Another way to tackle this is to work backwards.  Instead of determining the number of weighs for a given number of bars, determine the maximum bars you can resolve with a given number of weighs.  The number of weighs is <= the total number of bars (as repeating a weigh with the same number of bars would tell you nothing).  It similarly breaks down into 2 smaller recursively calls, based on whether the scale holds or not.  However, there is no loop inside the MaxCanResolve function, thus the overall complexity is O(bs).

My implementation below actually uses a map instead of an array to remember computed values.  Thus the complexity is O(N log N), where N = (number of weighs required) * (number of scales).

This returned the same answer as the above solution for all my test cases, but was must faster.

** F# code **

	type MinWeighsCalculator(numScales : int, numBars : int) = 
		let mutable cache = Map.empty

		let rec MaxCanResolve (numScales : int) (numWeighs : int)  = 
			if numScales = 1 || numWeighs = 1 then
				numWeighs
			else
				match Map.tryFind (numScales, numWeighs) cache with
				| Some(result) -> result
				| None ->
					let result = 
						if numScales >= numWeighs then
							// can just do binary chop
							// Can resolve 2^n different values, thus maximum bars could resolve is (2^n-1) as 0 is a possible answer
							let pow = float (min numScales numWeighs)
							int (2.0 ** pow) - 1
						else
							// Recursive call with (numWeighs-1)
							// Depending on whether holds or break, we'll either have n or n-1 scales left
							let countIfBreaks = MaxCanResolve (numScales - 1) (numWeighs - 1)
							let countIfHolds = MaxCanResolve numScales (numWeighs - 1)
							
							// Optimal solution is to put countIfBreaks + 1 on
							// If breaks, continue with numScales-1, countIfBreaks
							// If holds, have to resolve with numScales, and countIfBreaks + 1 as the new 0
							countIfBreaks + 1 + countIfHolds

					cache <- Map.add (numScales, numWeighs) result cache
					result

		member this.MinWeighs = 
			let rec FindEnoughWeighs (numWeighs : int) =
				let numCanResolve = MaxCanResolve numScales numWeighs

				if numCanResolve >= numBars then
					numWeighs
				else
					FindEnoughWeighs (numWeighs + 1)

			FindEnoughWeighs 1