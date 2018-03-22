## Tagline
Querying SQL (SQL Server, Oracle, PostgreSql, SQLite, & mySql) the PowerShell way: simple commands... powerful opportunities.

## Introduction
SimplySql is a module that provides an intuitive set of cmdlets for talking to databases that abstracts the vendor specifics, allowing you to focus on getting work done.

The basic pattern is to connect to a database, invoke one or more sql statements and then close your database connection. This module provides cmdlets that map to this basic pattern.

## Overview
* Open- Sql/SQLite/Oracle/PostGre Connection
  * These are provider specific cmdlets to open a connection.  They are the only provider specific cmdlets in the entire module, everything else is provider agnostic.
* Get/Close/Show/Test -SqlConnection
  * These are generic commands that allow you to interact with your connections irrespective of the connection's backing provider.
  * Get cmdlet will retrieve the underlying provider connection object which you can then use.
  * Show/Test cmdlets allow you to see what connections are currently active in your powershell session and see specific details about those connections, use the -all switch on Show to see all available connections.

* Invoke-SqlScalar/SqlQuery/SqlUpdate
  * These cmdlets allow you to execute sql statements against the database connections that you have opened.  Any type of statement can be used with any cmdlet, but the output is tailored to specific types of activity.
  * Scalar is great for returning a single value, Query is used for returning one or more result sets (output is datarow for single resultset and table for multiple resultsets), Update is used for making modifications (insert, update, delete, etc) and its output is the number of rows effected.
  * -Stream switch on the Invoke-SqlQuery will return PSObjects matching your resultset.
  
* Get/Clear-SqlMessage
  * These cmdlet allows you to retrieve and clear the information messages that may have been generated during the last Invoke-Sql\* call (except Invoke-SqlBulkCopy).  The messages are timestamped to when they were received.

* Invoke-SqlBulkCopy
  * This is intended to make moving data from one connection to another connection (even cross vendor) simple.  This is highly optimized for destination connections that are SQL Server or SQLite.
  * A simpler optmization is used for Oracle, PostGre, and MySql.  Unfortunately neither ODP.net, Npgsql, or MySQL.Data have a managed bulkcopy class to leverage that supports a generic DataReader as its source.  So for these implementations we batch up the inserts into a prepared transaction instead of inserting one by one.

* Start/Complete/Undo -SqlTransaction
  * These cmdlets provide a simple way to wrap Invoke-Sql* (except for SqlBulkCopy) into a transaction and then either commit or rollback.
  * Complete-SqlTransaction maps to COMMIT and Undo-SqlTransaction maps to ROLLBACK.