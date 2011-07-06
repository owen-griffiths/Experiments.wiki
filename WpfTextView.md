## Introduction
This is a tool I wrote for viewing the contents of large ZIP files.  I mostly use Notepad++, which has a huge amount of functionality.  However, viewing the contents of a zip requires extracting it to a temporary location.  Also, it doesn't handle loading files in Gigabyte size range.  There are of course other text editors which do handle large files, but I haven't found any that load .Zip or BZ2 files directly.


The code is available at [Text View Source](https://github.com/owen-griffiths/Experiments/tree/master/TextView).  A zip containing the latest build is [Latest Build](https://github.com/owen-griffiths/Experiments/blob/master/TextView/Built/WpfTextView.zip?raw=true).  There is no installer - just extract anywhere and run WpfTextView.exe.  The system must have the .Net 4.0 framework installed.


##Basic Use
This is a very simple program.  It only views text files - you cannot perform any edits.  On startup, you will see a blank screen like this:


![Start Up Screenshot](https://github.com/owen-griffiths/Experiments/raw/master/Img/TextView_Startup.png)

Using windows explorer, you can drag and drop text, .BZ2 and .ZIP files to view.  Each new file opens in a separate tab (ZIPs open with a tab for each contained file).  There are a few commands available:

* Ctrl-W : Close the current file
* Ctrl-F : Toggles the find utility
* Ctrl-N : Toggles display of line numbers


![Loading screenshot](https://github.com/owen-griffiths/Experiments/raw/master/Img/TextView_Loading.png)


All long running actions are asynchronous.  On opening a large file, you will see the first portion immediately, then the file will continue loading the the background.  The status bar at the bottom shows how many lines have been loaded so far.

## Features

### Dynamic Recompression
As a file is loaded, it is divided into chunks.  Each of these chunks is recompressed to reduce memory use.  Only sections currently displayed / searched are extracted.


The compressed sections are stored in a Pool in memory.  The usage of this pool is shown in the status bar, with a bar and text.  To prevent disk thrashing, the size of this pool is limited.  The "MaxMemoryMb" setting in WpfTextView.exe.config controls the maximum size of the in memory pool.  All loaded files share this common pool.  If the pool is full, background loading is paused until more space becomes available when a file is closed.


Typical compression ratios for text are around 80% (see [Compression Statistics](https://github.com/owen-griffiths/Experiments/wiki/Performance-Comparison-of-Compression-Options)), so the pool can typically store files around 5X its size.  

### Multi-core usage
.Net 4.0 Parellel tasks are used extensively to maximum performance on multi core systems.  Specifically, the recompression of chunks during loading is done in parallel.  Also, searching is done in parallel on a chunk basis.  NB Find results are synchonized and still appear in order.


### Weak Reference Cache
When a chunk is accessed (e.g. when a portion is displayed on screen), it must be extracted.  We cannot know how long we need this chunk for, but it is extremely likely multiple accesses will be made.  Rather than implementing my own MRU cache, WpfTextView keeps a WeakReference to the extracted contents.  This leverages the garbage collector's memory management algorithms, which are far more sophisticated than anything I could reasonably implement.


### Responsiveness
As well as allowing multi-core usage, parallel tasks allows the UI to remain responsive while performing large jobs.  You can view, navigate and search a file, while it is still loading.  