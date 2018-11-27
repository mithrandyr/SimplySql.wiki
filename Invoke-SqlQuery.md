## Synopsis
Executes a query and returns data.

## Description
Executes a query against the targeted connection and returns the data.  This can handle multiple result sets (if underlying provider supports it).  If there are multiple result sets, the output is datatables, otherwise datarows.

If the <Stream> switch is used, only the first result set is returned and the output is a PSObject for each row in the result set.

## Parameters
Mandatory = YES|NO|`<default value>`

|Name|Type|Mandatory|Description|
|---|---|---|---|
|ConnectionName|String|"default"|User defined name for the connection|
|Query|String|"default"|SQL statement to run.|
|Parameters|Hashtable||Parameters required by the query. Key matches the parameter name, value is the value of the parameter.|
|CommandTimeout|Integer|-1|The timeout, in seconds, for this SQL statement, defaults (-1) to the command timeout for the SqlConnection.|
|Stream|Switch||Uses a datareader to stream PSObject representing the results of the query to the pipeline, results will appear as soon as the connection begins returning data.  Only returns the first resultset if there are multiples.  If combined with -AsDataTable, -AsDataTable will be ignored.|
|AsDataTable|Switch||Forces the return objects to be one or more datatables.  If combined with -Stream, -AsDataTable will be ignored.|

## Examples
```powershell
Invoke-SqlQuery -Query "SELECT * FROM TABLE"

Invoke-SqlQuery -Query "SELECT * FROM TABLE WHERE col1=@id' AND colb > @someDate" -Parameters @{id = 1; someDate = (Get-Date)}
```