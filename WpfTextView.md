## Introduction
This is a tool I wrote to aid viewing the contents of large ZIP files.  I mostly use Notepad++, which has a huge amount of functionality.  However, viewing the contents of a zip requires extracting it to a temporary location.  Also, it doesn't handle loading files in Gigabyte size range.  There are of course other text editors which do handle large files, but I haven't found any that loads .Zip or BZ2 files directly.


The code is available at [Text View Source](https://github.com/owen-griffiths/Experiments/tree/master/TextView).  A zip containing the latest build is [Latest Build](https://github.com/owen-griffiths/Experiments/blob/master/TextView/Built/WpfTextView.zip?raw=true).  There is no installer - just extract anywhere and run WpfTextView.exe.


##Basic Use
This is a very simple program.  It only views text files - you cannot perform any edits.  On startup, you will see a blank screen like this:


TODO : Insert start up image

Using windows explorer, you can drag and drop text, .BZ2 and .ZIP files to view.  Each new file opens in a separate tab (ZIPs open with a tab for each contained file).  There are a few commands available:

* Ctrl-W : Close the current file
* Ctrl-F : Toggle the find utility
* Ctrl-N : Toggles display of line numbers


TODO : Insert image with multiple tabs, Find open and line numbers


All long running actions are asynchronous.  On opening a large file, you will see the first portion immediately, then the file will continue loading the the background.  The status bar at the bottom shows how many lines have been loaded so far.