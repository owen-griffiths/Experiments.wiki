In my travels across the internet, I've come across a few different benchmarks extolling the performance of Ocaml code.  As part of my efforts in learning functional programming, I've developed C#, F# and Ocaml implementations of the Closest Points problem on Rosetta Code (http://rosettacode.org/wiki/Closest-pair_problem).  I was interested to run each of these implementations to see how performance varied.  Benchmarking a language is a very difficult thing, and I'm not going to pretend this is a thorough result, but I was interested anyway.

I created a file with 50,000 random points - the same set is used by all 3 implementations.  Loading time was excluded from the time below (i.e. I just time the Closest Pair search on in memory data).

One thing that struck me was the line count.  Functional programming advocates usually argue FP is much more concise than general imperative.  This wasn't really the case in this algorithm.  Maybe adding LINQ to C# has bridged the gap.  Of course, my beginning functional programs may well be overly long as well.

Measuring execution time is problematic given the limitations of my set up.  I ran Ocaml under Linux, with C# and F# under Windows.  It is possible to run each on both operating systems, but I wanted to run them on their "home" system.  However, I don't have equivalent hardware running Windows and Linux, and specifically my Linux box is significantly slower.  Even so, the Ocaml implementation was the fastest.  Not by a large margin, but it makes me believe on equivalent hardware there would be a significant advantage Ocaml's way.  I've put the Passmark CPU benchmarks for the relative processors in to give an indication of the relative speed.  Passmark benchmarks are multi-threaded, while my algorithm is single threaded.  However, but both systems are dual core, so the relative passmark score should apply to a single threaded scenario.

I was surprised to see F# faster than C# (which were run on the same hardware with the same runtime environment).  Repeated runs achieved consistent results, so there is something more efficient about the F# way.  Likely, there is a subtle different in my code.

|_.Language |_. Runtime [ms] |_. Line Count |
| C# | 207 | 129 |
| F# | 170 | 107 |
| OCaml| 156 | 122 |

|_.OS |_. CPU |_. Passmark Score |
| Linux | Intel Core2 Duo T7300 | 1138 |
| Windows | Intel Core2 Duo E6850 | 1912 |
