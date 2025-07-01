For Entityreferences it is almost mandatory to pass an additional format. Per default it will print the logicalname and id like _account(63ce7839-0c53-f011-877a-7c1e523618e6)_.

The available standard formats are
- Name, printing the primary column that would also be shown in a lookup.
- LogicalName
- Id

However, often you may need a specific column from the referenced table. For that, simply specify the logical name of that column as the formatter.
We can see such an example in the proposed Money formatting, where the `currencysymbol` of `transactioncurrencyid` is retrieved.

![Sample Configuration](images/MoneyConfig.png)

If you are specifying a column that requires additional formatting like a DateTime, you may specify the second formatter after a semicolon, e.g. _{0:mwo_date;yyyy-MM-dd}_.