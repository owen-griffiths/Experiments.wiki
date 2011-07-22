I thought this was the hardest problem when I first saw it, but it turned out pretty simple.  The key is decomposing the problem by:

* Finding next occurence the next letter in the message
* Recurse into 2 child states:
    + How many matches are there later in the string with remaining message (comsume next letter in message)
    + How many matches are there later in the string with whole message (i.e. don't comsume next letter in message)
* The degenerates cases are:
    + All letters in msg have been found -> 1 match
    + All letters in input have been checked, and not all letter in msg matched -> 0 matches

Although the input strings can have an enormous number of matches, the search state is captured by 2 integers (offset into source test, offset into message).  There can be only (500 * 19) possible values for this function, so a simple 3d array cache of already calculated values enables the large size problems to be solved in minimal time.


	open System.IO
	open System

	let toFind = "welcome to code jam".ToCharArray()

	let rec RecCount(input : char array, inputOffset : int, msgOffset : int, cache : int[,]) =
		if msgOffset = toFind.Length then
			1
		elif inputOffset = input.Length then
			0
		else
			let cached = cache.[inputOffset, msgOffset]
			if cached >= 0 then
				cached
			else
				let nextToFind = toFind.[msgOffset]
				let nextIndex = System.Array.IndexOf(input, nextToFind, inputOffset)

				let result = 
					if nextIndex < 0 then
						0
					else
						let leftChild = RecCount(input, nextIndex + 1, msgOffset, cache)
						let rightChild = RecCount(input, nextIndex + 1, msgOffset + 1, cache)

						leftChild + rightChild

				let lsdResult = result % 10000
				cache.[inputOffset, msgOffset] <- lsdResult

				lsdResult


	let CountMsgs(input : string) =
		let inputArray = input.ToCharArray()
		let m = inputArray.Length
		let n = toFind.Length

		let cache = Array2D.init m n (fun i j -> -1)

		RecCount(inputArray, 0, 0, cache)


	let ProcessCase(i : int, input : string, out : TextWriter) =
		let count = CountMsgs input
		let countStr = count.ToString().PadLeft(4, '0')

		Console.WriteLine("Case #{0}: {1}", i, countStr)
		out.WriteLine("Case #{0}: {1}", i, countStr)
	   

	let Process(inPath : string, outPath : string) =
		let rd = File.OpenText(inPath)
		let wr = File.CreateText(outPath)

		let n = Convert.ToInt32(rd.ReadLine())

		[1..n] |> List.map (fun i -> ProcessCase(i, rd.ReadLine(), wr)) |> ignore

		wr.Close()

	Process("C-large-practice.in.txt", "LargeOut.txt")
