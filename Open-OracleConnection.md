## Synopsis
Open a connection to a Oracle Database.

## Description
Open a connection to a Oracle Database.
        
Oracle (Oracle.ManagedDataAccess)  
Oracle Managed Data Access @ <http://www.oracle.com/technetwork/topics/dotnet/index-085163.html>  
.NET Provider @ <https://www.nuget.org/packages/Oracle.ManagedDataAccess/>  
**VERSION:** 12.2.1100

## Syntax
```powershell
Open-OracleConnection [[-DataSource] <string>] [-ServiceName] <string> -UserName <string> -Password <string> [-ConnectionName <string>] [-CommandTimeout <int>] [-Port <int>] [<CommonParameters>]

Open-OracleConnection -ConnectionString <string> [-ConnectionName <string>] [-CommandTimeout <int>]  [<CommonParameters>]
```

## Parameters
Group = ParameterSetName; Mandatory = YES|NO|`<default value>`

|Name|Type|Mandatory|Group|Description|
|---|---|---|---|---|
|ConnectionName|String|"default"||The name to associate with the newly created connection.  This connection will be used with other cmdlets when specifying -ConnectionName <name>.  If you don't specify one, it will be set to the default.|
|CommandTimeout|Integer|30||The default command timeout to be used for all commands executed against this connection.|
|DataSource|string|"localhost"|default|The datasource for the connection.|
|ServiceName|string|YES|default|DOracle ServiceName (SID).|
|Port|Integer|1521|default|Port to connect on, defaults to 1521.|
|UserName|String|YES|default|User to authenticate as.|
|Password|String|YES|default|Password for the user.|
|ConnectionString|string|YES|conn|Specifies a provider specific connectionstring to be used.|
||||||