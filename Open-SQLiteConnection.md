## Synopsis
Open a connection to a SQLite database file.

## Description
Open a connection to a SQLite database file.  
SQLite (System.Data.SQLite)  
SQLite Development Team @ <https://sqlite.org/>  
.NET Provider @ <http://system.data.sqlite.org/>  
**VERSION:** 1.0.108

## Syntax
```powershell
Open-SQLiteConnection [[-DataSource] <string>] [[-Password] <string>] [-ConnectionName <string>] [-CommandTimeout <int>]  [<CommonParameters>]

Open-SQLiteConnection -ConnectionString <string> [-ConnectionName <string>] [-CommandTimeout <int>]  [<CommonParameters>]
```

## Parameters
Group = ParameterSetName; Mandatory = YES|NO|`<default value>`

|Name|Type|Mandatory|Group|Description|
|---|---|---|---|---|
|ConnectionName|String|"default"||The name to associate with the newly created connection.  This connection will be used with other cmdlets when specifying -ConnectionName <name>.  If you don't specify one, it will be set to the default.|
|CommandTimeout|Integer|30||The default command timeout to be used for all commands executed against this connection.|
|DataSource|String|":memory:"|default|The datasource for the connection.  ALIASES: FilePath|
|Password|String|NO|default|Password for the database file.|
|ConnectionString|string|YES|conn|Specifies a provider specific connectionstring to be used.|
||||||