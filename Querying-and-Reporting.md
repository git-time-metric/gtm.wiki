<pre>Usage: gtm report [options] ...
Report on time logged</pre>

### Report Formats
<pre>-<b>format</b> string
  Specify report format [commits|files|timeline-hours|timeline-commits] (default "commits")
-<b>color</b>
  Always output color even if no terminal is detected, i.e 'gtm report -color | less -R'</pre>


<pre><div align="center"><b>Commits</b></div>

7129f00 <b>Remove post processing of status</b>
Fri Sep 09 20:45:03 2016 -0500 <b>gtm-vim-plugin</b> Michael Schenk

       20m 40s  53% [m] plugin/gtm.vim
       18m  5s  46% [r] Terminal
           15s   1% [m] .gitignore
       39m  0s          <b>gtm-vim-plugin</b> </pre>

<pre><div align="center"><b>Files</b></div>
    2h 29m 40s  33%  README.md
    1h 45m 54s  24%  report/report.go
    1h 35m  0s  21%  Terminal
    1h  2m 54s  14%  report/query.go
       13m 55s   3%  report/timeline.go
       12m 45s   3%  report/templates.go
        5m  0s   1%  command/report.go
        1m 12s   0%  main.go
           40s   0%  note/note.go
    7h 27m  0s</pre>

<pre><div align="center"><b>Timeline Hours</b></div>

             <b>00.01.02.03.04.05.06.07.08.09.10.11.12.01.02.03.04.05.06.07.08.09.10.11.</b>
             ------------------------------------------------------------------------
<b>Sat Oct 08</b> |                                                          ▃▃▃             |       <b>17m  0s</b>
             ------------------------------------------------------------------------
<b>Sun Oct 09</b> |                      ▁▁▁   █████████▃▃▃██████▂▂▂   ▂▂▂                   |    <b>5h 33m  0s</b>
             ------------------------------------------------------------------------
<b>Tue Oct 11</b> |                                                       ▂▂▂         ▂▂▂    |       <b>16m  0s</b>
             ------------------------------------------------------------------------
<b>Fri Oct 14</b> |                                     ▂▂▂                                  |       <b>13m  0s</b>
             ------------------------------------------------------------------------
<b>Sat Oct 15</b> |                            ███▇▇▇███▇▇▇███▁▁▁▇▇▇▂▂▂▁▁▁▃▃▃▆▆▆███▇▇▇       |    <b>8h 11m  0s</b>
             ------------------------------------------------------------------------
                                                                                          <b>14h 30m  0s</b> </pre>

<pre><div align="center"><b>Timeline Commits</b></div>

             <b>00.01.02.03.04.05.06.07.08.09.10.11.12.01.02.03.04.05.06.07.08.09.10.11.</b>
             ------------------------------------------------------------------------
<b>Sat Oct 22</b> |                                     ▇▇▇▁▁▁                               |    <b>7</b>
             ------------------------------------------------------------------------
<b>Sat Oct 29</b> |                         ▃▃▃▇▇▇                                           |    <b>8</b>
             ------------------------------------------------------------------------
                                                                                          <b>15</b></pre>

### Commit Limiting
<pre>-<b>after</b> string
  Show commits more recent than a specific date
-<b>author</b> string
  Show commits which contain author substring
-<b>before</b> string
  Show commits older than a specific date
-<b>full-message</b>
  Include full commit message
-<b>last-month</b>
  Show commits for last month
-<b>last-week</b>
  Show commits for last week
-<b>last-year</b>
  Show commits for last year
-<b>message</b> string
  Show commits which contain message substring
-<b>n</b> int
  Limit output, 0 is no limits, defaults to 1 when no limiting flags (i.e. -today, -author, etc) otherwise defaults to 0
-<b>terminal-off</b>
  Exclude time spent in terminal (Terminal plugin is required)
-<b>this-month</b>
  Show commits for this month
-<b>this-week</b>
  Show commits for this week
-<b>this-year</b>
  Show commits for this year
-<b>today</b>
  Show commits for today
-<b>yesterday</b>
  Show commits for yesterday</pre>

### Multi-Project Reporting
<pre>-<b>tags</b> string
  Project tags to report on, i.e --tags tag1,tag2
-<b>all</b>
  Show commits for all projects</pre>

### Pipe Git Log
<pre>git log --pretty=%H --since="8 days ago" | gtm report</pre>

The commit limiting options above should cover most needs for limiting output but you can optionally pipe git log output and use the limiting options.
