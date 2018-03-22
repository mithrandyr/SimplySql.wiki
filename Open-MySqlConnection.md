## Synopsis
Open a connection to a MySql Database.

## Description
Open a connection to a MySql Database.  

MySql (MySql.Data)  
MySql Managed Data Access @ <https://dev.mysql.com/downloads/  
.NET Provider @ <https://www.nuget.org/packages/mysql.Data/>  
**VERSION:** 6.10.6

## Syntax
```powershell
Open-MySqlConnection [[-Server] <string>] [[-Database] <string>] -UserName <string> -Password <string> [-ConnectionName <string>] [-CommandTimeout <int>] [-Port <int>]  [<CommonParameters>]

Open-MySqlConnection -ConnectionString <string> [-ConnectionName <string>] [-CommandTimeout <int>]  [<CommonParameters>]
```
## Parameters
Group = ParameterSetName; Mandatory = YES|NO|`<default value>`

|Name|Type|Mandatory|Group|Description|
|---|---|---|---|---|
|ConnectionName|String|"default"||The name to associate with the newly created connection.  This connection will be used with other cmdlets when specifying -ConnectionName <name>.  If you don't specify one, it will be set to the default.|
|CommandTimeout|Integer|30||The default command timeout to be used for all commands executed against this connection.|
|Server|string|"localhost"|default|The Server for the connection.|
|Database|string|"mysql"|default|Database name.|
|Port|Integer|3306|default|Port to connect on, if different from default (3306).|
|UserName|String|YES|default|User to authenticate as.|
|Password|String|YES|default|Password for the user.|
|ConnectionString|string|YES|conn|Specifies a provider specific connectionstring to be used.|
||||||