Tn the database, OptionsetValues are stored as numbers and the Name Combiner will print it like this. If you make a configuration "{0}" with the `ownershipcode` of account and then set the field at an account to "Public", the output is simply "1" because thats the numeric value of "Public".

Of course this is rarely of use, most likely you expected "Public" to be the output. Fortunately we can use a format to get that output!  
This specific output will be created by specifying the format as "{0:LCID=1033}", which will output the english (1033) label of the option. Of course you can also use different LCIDs you have installed like 1031 for german.

![Sample Configuration](images/OptionsetConfig.png)

For Multi Optionsets (OptionsetValueCollections), you can additionally specify a Separator, so this could look like "{0:LCID=1033;Separator=,}" this will print all selected options in the english label separated with a comma. If no Separator is specified, a space (" ") is the default.