DateTime will be printed with the format of the Dynamics Server by default (e.g. _7/1/2025 12:00:00 AM_). Especially with DateOnly columns or if you prefer a european locale, you may use [.NETs standard datetime formats](https://learn.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings) or [custom formats](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings).

The sample configuration below prints the date part in ISO format, the outcome will look like _2025-07-01_.  

![Sample Configuration](images/DateTimeConfig.jpg)