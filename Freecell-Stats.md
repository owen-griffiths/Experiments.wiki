There is a bit of wrapper code to comply with input/output requirements, but the heart of the solution is just a few lines of code:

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

