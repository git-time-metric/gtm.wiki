GTM subscribes to your editor's events, such as reading and writing, to save tiny event files in a directory `.gtm` within the root of the Git project directory.  The event files are timestamp by [Unix time](https://github.com/git-time-metric/gtm/wiki/_new) and contain the relative path of the file being tracked.  The event files are only created as needed to properly track the time spent in a file.  For example, if you are reading and writing a single file an event file will only be created every 30 seconds.

After your are done editing your files and then commit your work, GTM is triggered via a Git post commit hook to calculate the time spent.  The algorithm organizes all event files into one minute epoch windows.

An epoch window is calculated as the following `( Unix time of event / 60 ) * 60`.  [Here's an example in Go.](https://play.golang.org/p/aPuD7QJU45)  Keep in mind this integer division and the result will be truncated.

For the set of files in the epoch window, each file is allocated a percentage of the time (60 seconds) based on the number of events for that file vs the total number of events for all files in the window. In addition, idle event time may be added for inactivity (no editor events are triggered) of up to two minutes.


