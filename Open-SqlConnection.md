## Synopsis
Open a connection to a SQL Server.

## Description
Open a connection to a SQL Server.  Default authentication is Integrated Windows Authetication.

System.Data.SqlClient.

## Syntax
```powershell
Open-SqlConnection [-ConnectionName <String>] [-CommandTimeout <Int32>] [[-Server] <String>] [[-Database] <String>] [<CommonParameters>]

Open-SqlConnection [-ConnectionName <String>] [-CommandTimeout <Int32>] [[-Server] <String>] [[-Database] <String>] -Credential <PSCredential> [-AzureAD] [<CommonParameters>]

Open-SqlConnection [-ConnectionName <String>] [-CommandTimeout <Int32>] [[-Server] <String>] [[-Database] <String>] -UserName <String> -Password <String> [-AzureAD] [<CommonParameters>]

Open-SqlConnection [-ConnectionName <String>] [-CommandTimeout <Int32>] [-Credential <PSCredential>] [<CommonParameters>]

Open-SqlConnection [-ConnectionName <String>] [-CommandTimeout <Int32>] -ConnectionString <String> [<CommonParameters>]
```

## Parameters
Group = ParameterSetName; Mandatory = YES|NO|`<default value>`

|Name|Type|Mandatory|Group|Description|
|---|---|---|---|---|
|ConnectionName|String|"default"||The name to associate with the newly created connection.  This connection will be used with other cmdlets when specifying -ConnectionName <name>.  If you don't specify one, it will be set to the default.|
|CommandTimeout|Integer|30||The default command timeout to be used for all commands executed against this connection.|
|Server|String|"localhost"|default|The datasource for the connection.  ALIASES: SqlInstance, SqlServer, Datasource|
|Database|string|"master"|default|Database catalog connecting to.  ALIESES: SqlDatabase, InitialCatalog|
|Server|String|"localhost"|user|The datasource for the connection.  ALIASES: SqlInstance, SqlServer, Datasource|
|Database|string|"master"|user|Database catalog connecting to.  ALIESES: SqlDatabase, InitialCatalog|
|UserName|String|YES|user|Username to connect as.|
|Password|String|YES|user|Password for the connecting user.|
|AzureAD|Switch|NO|user|Use this when connecting to an Azure SQL Database and you are using Azure AD credentials.  You can specify the credentials either by using the UserName/Password parameters or by passing in a credential object to the Credential parameter.|
|Server|String|"localhost"|cred|The datasource for the connection.  ALIASES: SqlInstance, SqlServer, Datasource|
|Database|string|"master"|cred|Database catalog connecting to.  ALIESES: SqlDatabase, InitialCatalog|
|Credential|PSCredential|YES|Cred|Credential object containing the SQL user/pass.|
|AzureAD|Switch|NO|cred|Use this when connecting to an Azure SQL Database and you are using Azure AD credentials.  You can specify the credentials either by using the UserName/Password parameters or by passing in a credential object to the Credential parameter.|
|ConnectionString|string|YES|conn|Specifies a provider specific connectionstring to be used.|
|Credential|PSCredential|NO|conn|Credential object containing the SQL user/pass.|
||||||