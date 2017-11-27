Simply a table of named string values. 

The Symbol Table is used by [[Templates]] to perform variable substitution. Each defined variable is resolved in this table.

This table has some utility functions to manage the data in the table such as placing system properties in and removing them from the table. It also supports some dynamic variables such as dates and times.

Although the Symbol Table usually contains all the System Properties in the Java runtime. the following variables are ignored for security reasons:

* **http.proxyPassword** - potential password exposure 

# Formatting
It is possible to specify formatting strings for numeric and date symbols.

When specifying a variable, append a '|' character to the variable name and the formatting to use. For example, if you wanted to lookup the RunCount symbol you would use `$RunCount`. If you wanted runcount to be returned as a 12 digit, zero-padded string you could use `$RunCount|000000000000`.  A real-life example is below:
``` JSON
"filename": "ts1[#$RunCount|000000000000#].csv"
```

Any numeric symbol can include the standard Java [[DecimalFormat|https://docs.oracle.com/javase/8/docs/api/java/text/DecimalFormat.html]] string and any date symbol can use the [[SimpleDateFormat|https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html]] string.

# Symbols

| Symbol |   Type   | Notes  |
|--------|:--------:|--------|
| CR | String | The Carriage Return character |
| CRLF | String | The Carriage Return and Line Feed|
| CurrentFrame | Numeric | The number of the current frame being processed. Starts with 1. |
| DD | String | The zero padded day of the run date. |
| Date | String | The current date the job was run in the format of "yyyy-MM-dd". |
| DateTime | String | The current date the job was run in the format of "yyyy-MM-dd HH:mm:ss.SSS". |
| Day | String | The day of month of the run date. |
| FS | String | File Separator (different on DOS and *NIX)|
| HT | String | Hard Tab |
| Hour | String | The hour of day of the run date. |
| LM | Numeric | Last Month - If today is in January (01) then LM will be 12. |
| LMYY | Numeric | Last Month's Year - If today is in January then LMYY will be one less than this year. | |
| LastFrame | Boolean | True indicates the current frame is the last frame in the job to be processed. |
| MM | String | The zero padded month of the run date. |
| Millisecond | String | The millisecond of the second of the run date. |
| Minute | String | The minute of the hour of the run date. |
| Month | String | The month of year of the run date. |
| NL | String | The New Line character (a.k.a. the Line Feed character) |
| PD | Numeric | Previous Day (of month) - If today is the first, yesterday may be 30, 31, 28 or 29. |
| PM | Numeric | Previous Month - 01 = January |
| PS | String | The Path Separator |
| PYYY | Numeric | Previous (day's) Year - If this is January, the previous year will be different.|
| PreviousRunDate | String| Previous run date in "yyyy-MM-dd" format. Only supported in [[PersistentContext|Context#persistent-context]] and can be edited. |
| PreviousRunDateTime | String | Previous run date in "yyyy-MM-dd HH:mm:ss.SSS" format. Only supported in [[PersistentContext|Context#persistent-context]] and can be edited. |
| PreviousRunTime | String | Previous run time in "HH:mm:ss.SSS" format. Only supported in [[PersistentContext|Context#persistent-context]] and can be edited. |
| RunCount | Numeric | Number of times this job has run. Only supported in [[PersistentContext|Context#persistent-context]] and can be edited. |
| CurrentRunDate | String| Current run date in "yyyy-MM-dd" format. |
| CurrentRunTime | String | Current run time in "HH:mm:ss.SSS" format. |
| CurrentRunDateTime | String | Current run date in "yyyy-MM-dd HH:mm:ss.SSS" format. |
| CurrentRunEpochMillis| Numeric | Current run date in milliseconds from the epoch (1970-01-01T00:00:00). |
| CurrentRunEpochSeconds | Numeric | Current run date in seconds from the epoch (1970-01-01T00:00:00). |
| SPM | Numeric| Seconds Past Midnight - How far along in the day it is. |
| STM | Numeric | Seconds Till Midnight - How far along in the day it is. |
| Second | String | The second of the minute of the run date. |
| Time | String | The current time the job was run in the format of "HH:mm:ss". | |
| YYYY | String | The zero padded year of the run date. |
| Year | String | The year of the run date. |
| currentMilliseconds | Numeric | The current epoch time in milliseconds - dynamic, not runtime. |
| currentSeconds | Numeric | The current epoch time in seconds - dynamic, not runtime. |
| epocTime | Numeric | The current epoch time in seconds - dynamic, not runtime. |
| hh | String | The zero padded hour of the run date. (12hr) |
| HH | String | The zero padded hour of the day of the run date. (24hr) |
| iso8601GMT | String | The current GMT time in ISO8601 format - dynamic, not runtime. |
| iso8601date | String | The current local time in ISO8601 format - dynamic, not runtime. |
| jobdir | String | Absolute file path to the current directory for the job. |
| mm | String | The zero padded minute of the run date. |
| rfc822date | String | The current local time in RFC822 format - dynamic, not runtime. |
| ss | String | The zero padded second of the run date. |
| symbolDump | String | A multi-line dump of all the symbols currently in the table. Useful for development and debugging. |
| time | String | The current local time in "HH:mm:ss" format - dynamic, not runtime. |
| wrkdir | String | Absolute file path to the current work directory all jobs share. (Not the current working directory for the JRE) |
| zzz | String |  The zero padded millisecond of the run date. |
