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
