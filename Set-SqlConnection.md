## Synopsis
Set options on the SqlConnection.

## Description
Set Database and/or Command Timeout for the SqlConnection.  Changing the database may not be valid for all providers.

## Parameters
Mandatory = YES|NO|`<default value>`

|Name|Type|Mandatory|Description|
|---|---|---|---|
|ConnectionName|String|"default"|User defined name for the connection|
|Database|String||Name of the database to connect to.|
|CommandTimeout|Integer|-1|Command timeout in seconds, only changed if greater than 0.|
|||||