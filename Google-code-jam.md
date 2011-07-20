As facebook's PuzzleBot has been down since I found out about it (and don't know when it will be back), I've started looking at some of the problems on Google Code Jam.  Too late to enter 2011 - I'll have to keep an eye out around May next year to see if there is a 2012 one!

However, previous problems are available, and their judging robot seems to be working.  I put my first problem in today (20 July 2011), and it was fine.  I started with the 2009 qualification round.  These are a pretty easy standard, but later round certainly ratchet up the difficultly factor.

Below is my solution to [Problem A. Alien Language](http://code.google.com/codejam/contest/dashboard?c=90101#s=p0).  It has a similar thread to [[Breathalyzer]], so to make it more interesting I used F#.  The solution sets up a dictionary tree, as depicted in Brethalyzer Figure 2.  

Given such a tree, counting matches for a pattern is the simpler part of the problem - just 10 lines of code in CountOptions and TryOptions.  Our search state is:

* current tree node
* set of possible next letters
* list of remaining positions to match.  Each position having a set of possible letters

The current tree node has a set of children, each with a corresponding letter (all children have a unique letter).  Thus, we find all children whose letter is in the set of possible next letters.  We then recursively count matches for the remaining pattern on the child node.  The recursion terminates when the pattern is empty, which implies a match if the current node is a valid word.

NB: The problem is actually more restricted than I have solved here.  All dictionary words will be of equal length, thus only leaves in the tree will correspond to valid words.  I could drop the isWord field from the tree node (leaves can be detected by an empty children list).



    open System.IO
    open System

    type WordTree(isWord : bool, letter : char, children : WordTree list) =
        static let LetterMatches (letter:char) (tree:WordTree) =
            letter = tree.Letter

        static member private AddSingleWord(existing : WordTree, word : char list) =
            match word with
            | [] -> 
                // If we have added every letter from the word,
                //  we just have to mark the node for the last letter
                //  as being a valid word
                new WordTree(true, existing.Letter, existing.Children)
            
            | hd :: tl -> 
                // Need to either find the child for hd, or add a new one
                let (hdChild, otherChildren) = existing.Children |> List.partition (LetterMatches hd)

                // If letter hd was not previously a child, create a new, empty tree
                let oldChild = 
                    if hdChild = [] then
                        new WordTree(false, hd, [])
                    else
                        hdChild |> List.head

                // Add the rest of the word into the child
                let newChild = WordTree.AddSingleWord(oldChild, tl)

                // Create a tree with the new child list
                let newChildren = newChild :: otherChildren
                new WordTree(existing.IsWord, existing.Letter, newChildren)
        

        static member private AddWords(existing : WordTree, words : string list) =
            match words with
            | [] -> existing
            | hd::tl -> 
                let hdChars = hd.ToCharArray() |> List.ofArray
                let withFirst = WordTree.AddSingleWord(existing, hdChars)
                WordTree.AddWords(withFirst, tl)

        member wt.IsWord = isWord

        static member private Empty = new WordTree(false, ' ', [])

        // Recursivly search all children whose letter's are in the option list
        // Children should be matched against the rest of the pattern
        //  (as matching a child consumes the next element in the pattern)
        member private wt.TryOption(option : char list, rest : char list list) =
            let ChildIsOption (c:WordTree) = (option |> List.exists (fun el -> el = c.Letter))
            let matchingChildren = wt.Children |> List.filter ChildIsOption

            let childCounts = matchingChildren |> List.map (fun c -> c.CountOptions rest)
            let result = childCounts |> List.sum
            
            result

        member private wt.Children = children

        member private wt.Letter = letter

        // Public interface

        static member Build(words : string list) = WordTree.AddWords(WordTree.Empty, words)

        member wt.CountOptions(pattern : char list list) =
            match pattern with
            | [] -> if wt.IsWord then 1 else 0
            | hd :: tl ->
                wt.TryOption(hd, tl)

        override wt.ToString() = String.Format("{0} ({1})", wt.Letter, wt.IsWord)


    type Problem(l : int, dictionary : string list, cases : string list) =

        static member private ParseSize(def : string) =
            let tokens = def.Split(' ');
            let l = Int32.Parse(tokens.[0])
            let d = Int32.Parse(tokens.[1])
            let n = Int32.Parse(tokens.[2])

            (l, d, n)

        // Returns list of list of options for each position in the word
        static member Expand(case : string) =
            if case.Length = 0 then
                []
            else
                if case.StartsWith("(") then
                    let iEnd = case.IndexOf(')')
                    let optionsString = case.Substring(1, iEnd - 1)
                    let optionsList = optionsString.ToCharArray() |> List.ofArray

                    optionsList :: Problem.Expand(case.Substring(iEnd + 1))
                else
                    let optionsList = [case.Chars(0)]

                    optionsList :: Problem.Expand(case.Substring(1))

        // Generate the output line for a case
        static member private RunCase(i : int, pattern : char list list, dict : WordTree) =
            let count = dict.CountOptions pattern
            String.Format("Case #{0}: {1}", i, count)

        // Public interface

        static member Load(input : string) = 
            let rd = File.OpenText(input)

            let (l, d, n) = Problem.ParseSize(rd.ReadLine())

            let dictionary = [1..d] |> List.map (fun i -> rd.ReadLine())

            let cases = [1..n] |> List.map (fun i -> rd.ReadLine())

            new Problem(l, dictionary, cases)

        member p.WordLength = l

        member p.Dictionary = dictionary

        member p.Cases = cases
        
        // Run all cases, and save the output in required format to file outputPath
        member p.Run outputPath = 
            let patterns = p.Cases |> List.map Problem.Expand |> Array.ofList

            Console.WriteLine("Expanded Patterns");

            let dictTree = WordTree.Build p.Dictionary

            Console.WriteLine("Built Dictionary Tree");

            let result = [|1..patterns.Length|] |> Array.map (fun i -> Problem.RunCase(i, patterns.[i-1], dictTree))

            Console.WriteLine("Calculated Results");

            File.WriteAllLines(outputPath, result)


    let prob = Problem.Load @"D:\Temp\ThrowAway\AlienLanguage\A-large-practice.in.txt"
    prob.Run @"D:\Temp\ThrowAway\AlienLanguage\AlienOut2.txt"