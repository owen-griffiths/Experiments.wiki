Next problem I solved is [Probelm B : Watersheds](http://code.google.com/codejam/contest/dashboard?c=90101#s=p1).  This is basically a simple flood-fill algorithm (although water only flows to 1 neighbour, instead of all of them).  The only issues to focus on are:

* Seeding the flood in the correct order.  Labels have to be assigned in a row first, then left to right order within rows.  Thus, just need to make sure the floods are seeded in this order.
* Finding the next cell needs to be done in a particular order to break ties.

This is the first time I've used mutable in F#.  It certainly makes some things less awkward, however I'm not convinced there is much benefit to F# if used with imperative constructs like mutable.  If you're not pure functional, why not just go for C# / Java?

Anyway, F# code is:

    open System.IO
    open System

    type Cell =
        {
            X : int;            // Zero based.  Increasing X is going East
            Y : int;            // Zero based.  Increasing Y is going South
            Elevation : int;

            mutable SinkLabel : char;   // Finding thisa for each cell is the point of the program
        }


    type CellMap(cells : Cell array array) =
        // As each sink is identified, we "pop" the first item from this list, and assign
        // We find sinks from left to right, top to bottom.  Thus, they should be labelled in alphabetical order
        let mutable remainingLabels = ['a'..'z']

        member m.Cells = cells

        member m.MaxY = cells.Length - 1

        member m.MaxX = cells.[0].Length - 1

        // Returns lower out of c and Cells.[y].[x]
        // If x, y is outside of valid map, c will be returned
        // If both cells have the same elevation, c will be returned
        member private m.ChooseLower(c : Cell, x : int, y : int) =
            if (x < 0) || (x > m.MaxX) || (y < 0) || (y > m.MaxY) then
                c
            else
                let neighbour = m.Cells.[y].[x];

                if neighbour.Elevation < c.Elevation then
                    neighbour
                else
                    c

        // Finds where water will flow next from c
        // If c has no lower neighbours (i.e. c is a sink), c is returned
        member private m.FindWaterNext(c : Cell) =
            let mutable result = c

            // Got to be checked in this order to break ties properly

            // North
            result <- m.ChooseLower(result, c.X, c.Y - 1)

            // West
            result <- m.ChooseLower(result, c.X - 1, c.Y)

            //East
            result <- m.ChooseLower(result, c.X + 1, c.Y)

            //South
            result <- m.ChooseLower(result, c.X, c.Y + 1)

            result

        // Returns the sink label of cells @ x, y
        // c.SinkLabel caches found values, so only need to calculate it if not in the cache
        member private m.FlowToSink(x : int, y : int) =
            let c = m.Cells.[y].[x]

            if (c.SinkLabel = '*') then
                let flowTo = m.FindWaterNext(c)

                // Recursively follow water to next cell, until we reach a sink
                c.SinkLabel <- 
                    if (flowTo = c) then
                        // c is a sink - assign it the next label
                        let nextLabel = List.head remainingLabels
                        remainingLabels <- List.tail remainingLabels
                        nextLabel
                    else
                        // c is not a sink, but will flow ultimately to the sink for flowTo
                        m.FlowToSink(flowTo.X, flowTo.Y)

                c.SinkLabel
            else
                c.SinkLabel
                                    

        member m.FindSinks = 
            // Seed search for each cell in the map, row by row, then left to right within a row
            for y in [0..m.MaxY] do
                for x in [0..m.MaxX] do
                    m.FlowToSink(x, y) |> ignore

        member m.Show(i : int, out : TextWriter) =
            out.WriteLine("Case #{0}:", i)

            for y in [0..m.MaxY] do
                for x in [0..m.MaxX] do
                    let c = m.Cells.[y].[x]
                    if (x > 0) then
                        out.Write(" {0}", c.SinkLabel)
                    else
                        out.Write(c.SinkLabel);

                out.WriteLine()

            

    // Creates a new, unlabeled cell
    let InitCell(x : int, y : int, elevation : int) =
        {
            X = x; Y = y; Elevation = elevation; SinkLabel = '*'
        }


    let LoadRow(y : int, input : TextReader) =
        let tokens = input.ReadLine().Split(' ')

        let elevations = tokens |> Array.map Convert.ToInt32

        [|0..elevations.Length-1|] |> Array.map (fun x -> InitCell(x, y, elevations.[x]))


    let RunCase(i : int, input : TextReader, out : TextWriter) =
        let sizeDef = input.ReadLine()
        let tokens = sizeDef.Split(' ')
        let h = Convert.ToInt32(tokens.[0])

        let cells = [|0..h-1|] |> Array.map (fun y -> LoadRow(y, input) )

        let map = new CellMap(cells)

        map.FindSinks

        map.Show(i, Console.Out)
        map.Show(i, out)



    let Run(inPath : string, outPath : string) =
        let rd = File.OpenText(inPath)
        let out = File.CreateText(outPath)
        let mapCount = Convert.ToInt32(rd.ReadLine())

        [1..mapCount] |> List.map (fun i -> RunCase(i, rd, out)) |> ignore

        out.Close()


    Run(@"D:\Temp\ThrowAway\Watersheds\WaterEg.txt", @"D:\Temp\ThrowAway\Watersheds\Out.txt")