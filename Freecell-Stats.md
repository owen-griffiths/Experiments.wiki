From [Jam 1A 2011](http://code.google.com/codejam/contest/1145485/dashboard)

**Problem**

I played D (D > 0) games of FreeCell today. Each game of FreeCell ends in one of two ways -- I either win, or I lose. I've been playing for many years, and have so far played G games in total (obviously, G ≥ D).

At the end of the day, I look at the game statistics to see how well I have played. It turns out that I have won exactly PD percent of the D games today, and exactly PG percent of G total games I had ever played. Miraculously, there is no rounding necessary -- both percentages are exact! Unfortunately, I don't remember the exact number of games that I have played today (D), or the exact number of games that I have played in total (G). I do know that I could not have played more than N games today (D ≤ N).

Are the percentages displayed possible, or is the game statistics calculator broken?

Input

The first line of the input gives the number of test cases, T. T lines follow. Each line contains 3 integers -- N, PD and PG.

**Output**

For each test case, output one line containing "Case #x: y", where x is the case number (starting from 1) and y is either "Possible" or "Broken".


***

**My Solution**

There is a bit of wrapper code to comply with input/output requirements, but the heart of the solution is just a few lines of code.  The total number of games we have played is unbounded.  Thus, apart from limit cases (where we have won all or none of the game today), any overall winning percentage is possible.  For example, if we won every game today, we could still have an overall of 1%.
Thus, we just have to check if pd is a valid integer percentage for up to N games.  For example, for a 5% win rate, we must have played at least 20 games.  The minimum number of games to get an integer percentage is 100 / GCD(100, pd).

```

            var tokens = rd.ReadLine().Split(' ');

            long n = long.Parse(tokens[0]);
            int pd = int.Parse(tokens[1]);
            int pg = int.Parse(tokens[2]);

            long normDenom = 100 / Numeric.GCD64(pd, 100);

            if (
                ((pg == 0) && (pd > 0))         // Can't have 0% overall success if we won anything today
                ||
                ((pg == 100) && (pd < 100))     // Can't have 100% overall success if we lost anything today
                ||
                (normDenom > n)
            )
                return "Broken";


            return "Possible";
```
