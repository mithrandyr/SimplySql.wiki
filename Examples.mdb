## Basic Example
```powershell
Open-SQLiteConnection
Invoke-SqlUpdate -Query "CREATE TABLE test (path text, size real, created datetime)" | Out-Null

$InsertQuery = "INSERT INTO test (path, size, created) VALUES (@path, @size, @created)"

[int]$recordsInserted = 0
Get-ChildItem -Recurse |
    ForEach-Object {
        $recordsInserted += Invoke-SqlUpdate -Query $InsertQuery -Parameters @{path = $_.FullName; size = $_.Length; created = $_.CreationTime}
    }

Write-Host "Insert $recordsInserted"

Invoke-SqlQuery -Query "SELECT * FROM test WHERE size > @size or created < @dt" -Parameters @{size = 100kb; dt = (Get-Date).AddYears(-2)} -Stream

Close-SqlConnection
```