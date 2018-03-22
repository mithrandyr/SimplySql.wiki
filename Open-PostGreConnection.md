## Synopsis
Open a connection to a PostGre Database.

## Description
Open a connection to a PostGre Database.  
PostGreSQL @ <https://www.postgresql.org>  
PostGre via Npgsql @ <http://www.npgsql.org/>  
.NET Provider @ <https://www.nuget.org/packages/Npgsql/>  
**VERSION:** 3.2.7

## Syntax
```powershell
Open-PostGreConnection [[-Server] <string>] [-Database] <string> -UserName <string> -Password <string> [-ConnectionName <string>] [-CommandTimeout <int>] [-Port <int>] [-MaxAutoPrepare <string>] [<CommonParameters>]

Open-PostGreConnection -ConnectionString <string> [-ConnectionName <string>] [-CommandTimeout <int>]  [<CommonParameters>]
```

## Parameters
Group = ParameterSetName; Mandatory = YES|NO|`<default value>`

|Name|Type|Mandatory|Group|Description|
|---|---|---|---|---|
|ConnectionName|String|"default"||The name to associate with the newly created connection.  This connection will be used with other cmdlets when specifying -ConnectionName <name>.  If you don't specify one, it will be set to the default.|
|CommandTimeout|Integer|30||The default command timeout to be used for all commands executed against this connection.|
|Server|string|"localhost"|default|The Server for the connection.|
|Database|string|YES|default|Database name.|
|Port|Integer|5432|default|Port to connect on, if different from default (5432).|
|UserName|String|YES|default|User to authenticate as.|
|Password|String|YES|default|Password for the user.|
|MaxAutoPrepare|Switch|NO|default|The maximum number SQL statements that can be automatically prepared at any given point. Beyond this number the least-recently-used statement will be recycled. Zero disables automatic preparation.|
|ConnectionString|string|YES|conn|Specifies a provider specific connectionstring to be used.|
||||||