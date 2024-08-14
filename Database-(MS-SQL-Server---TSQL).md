# 取得多項紀錄及其對應的多項紀錄 / Json輸出
舉例我們有一個用戶的表及一個用戶對應的所屬組別表，其中兩者的關係為One-To-Many。我們可以使用下面的方法將組別的資訊處理成Json在輸出中作為一項數據輸出，並在後續以`JsonConvert.DeserializeObject`來取回列表。
``` SQL
SELECT UserName, (SELECT GroupName FROM Group WHERE Group.UserId = Users.UserId FOR JSON AUTO) AS UserGroupJson FROM Users
```
``` C#
JsonConvert.DeserializeObject<List<Group>>(UserGroupJson);
```

# Transaction
當我們進行寫入(Insert)/更新(Update)/刪除(Delete)的動作時，可以使用Transaction包起這些Statement，當中有任何錯誤Exception的時候可以讓我們把當中所有的改動取消及Rollback。  
而當我們使用`BEGIN TRANSACTION`的時候將會在`@@TRANCOUNT`中加上一個Transaction，使用`ROLLBACK`時會將當前在`@@TRANCOUNT`中所有的Transaction清除及歸零。  
如果將Transaction Commit後，`@@TRANCOUNT`將會減一。  
以下是一段使用Try-Catch和Transaction的例子：  
``` SQL
BEGIN TRANSACTION;  
  
BEGIN TRY  
    -- Generate a constraint violation error.  
    DELETE FROM Production.Product  
    WHERE ProductID = 980;  
END TRY  
BEGIN CATCH  
    SELECT   
        ERROR_NUMBER() AS ErrorNumber  
        ,ERROR_SEVERITY() AS ErrorSeverity  
        ,ERROR_STATE() AS ErrorState  
        ,ERROR_PROCEDURE() AS ErrorProcedure  
        ,ERROR_LINE() AS ErrorLine  
        ,ERROR_MESSAGE() AS ErrorMessage;  
  
    IF @@TRANCOUNT > 0  
        ROLLBACK TRANSACTION;  
END CATCH;  
  
IF @@TRANCOUNT > 0  
    COMMIT TRANSACTION;  
GO  
```

## Transaction Reference
- [Using TRY...CATCH in a transaction](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql?view=sql-server-ver16#b-using-trycatch-in-a-transaction)  
- [T-SQL TRANSACTION - 巢狀交易原來是要這樣思考的阿！？](https://littlehorseboy.github.io/2020/07/05/202007-t-sql-save-tran/#%E5%8A%A0%E4%B8%8A-TRY-CATCH-%E5%8F%8A-TRANSACTION)
- [When it's necessary to check @@trancount > 0 in try catch block?](https://stackoverflow.com/questions/13983467/when-its-necessary-to-check-trancount-0-in-try-catch-block)  
- [Exception handling and nested transactions](https://rusanu.com/2009/06/11/exception-handling-and-nested-transactions/)  


# Create Trigger
In SQL Server / TSQL, the trigger will fire as [statement trigger](https://dba.stackexchange.com/a/214783), which means it will fire even there are no record affected  
It caused lock of resource and long loading time for executing the trigger  
For [Optimizing DML Triggers](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-trigger-transact-sql?view=sql-server-ver16#optimizing-dml-triggers), Microsoft officially suggested to check the affected row and return if no row affected  
``` SQL
IF (ROWCOUNT_BIG() = 0)
RETURN;
```  
[`ROWCOUNT_BIG()`](https://learn.microsoft.com/en-us/sql/t-sql/functions/rowcount-big-transact-sql?view=sql-server-ver16) will return the number of rows affected by the last statement executed  
Remember to put this at the begining of the trigger without any statement before, and before the `SET NOCOUNT ON` (if any)  

## Syntax in PL/SQL
[CREATE TRIGGER statement (PL/SQL)](https://www.ibm.com/docs/en/db2/11.1?topic=plsql-create-trigger-statement)  
[CREATE TRIGGER statement (oracle)](https://docs.oracle.com/javadb/10.10.1.2/ref/rrefsqlj43125.html)  
``` SQL
CREATE TRIGGER triggerName
{ AFTER | NO CASCADE BEFORE } 
{ INSERT | DELETE | UPDATE [ OF columnName [ , columnName ]* ] }
ON tableName
[ referencingClause ]
[ FOR EACH { ROW | STATEMENT } ] [ MODE DB2SQL ] 
triggeredSQLStatement
```

## Obtain the user name in Trigger/Stored procedure
[[1](https://stackoverflow.com/questions/18535074/getting-current-user-with-a-sql-trigger)]: Use [system_user](http://technet.microsoft.com/en-us/library/ms179930.aspx) of [suser_name()](http://technet.microsoft.com/en-us/library/ms187934.aspx)  
> **Reminder:** this will return the domain of the user as well (`domain_name\user_name`)  

# Stored Procedure
## Search Stored Procedure with specific content
``` SQL
SELECT ROUTINE_NAME, ROUTINE_DEFINITION
FROM INFORMATION_SCHEMA.ROUTINES 
WHERE ROUTINE_DEFINITION LIKE '%Foo%' 
  AND ROUTINE_TYPE='PROCEDURE'
```

# Indexes
Adding the columns into index could speed up the JOIN & SELECT query.  

## References (Indexes)
- [Speeding up Joins with Indexes](https://stackoverflow.com/a/50857868)
- [SQL index overview and strategy](https://www.sqlshack.com/sql-index-overview-and-strategy/)

# Store & Obtain Json in Database
## Store
``` C#
byte[] bytes = Encoding.UTF8.GetBytes(json);
```
``` SQL
DECLARE @Json varbinary(max)
COMPRESS(@Json)
```
## Obtain
``` SQL
CONVERT(varchar(max), DECOMPRESS(CAST(Json as varbinary(max))))
```
``` C#
string json = Encoding.UTF8.GetString(fileBytes);
```
## Read in SSMS
可以在SSMS同時輸出中英文
``` SQL
SELECT CAST(CONCAT('<?xml version="1.0" encoding="UTF-8" ?><![CDATA[',DECOMPRESS(varbinaryJson),']]>') AS XML)
```

# Hardcoded-records
``` SQL
select * 
from 
(values ('test-a1', 'test-a2'), ('test-b1', 'test-b2'), ('test-c1', 'test-c2')) 
x(col1, col2)
```
## Hardcoded-records References
- [How to select several hardcoded SQL rows?](https://stackoverflow.com/a/29517921)

# SSIS
Microsoft SQL Server Integration Services (SSIS) not supported in Free version of SQL Express  

# Resolving performance issue
## Tools
- [DBCC](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-showcontig-transact-sql?view=sql-server-ver16)  
Shows each table level scan result, provide value like: Fragmentation, Pages, Avg. Bytes Free per Page, Avg. Page Density (full)  

# Latency Check
## Use SQL Script for checking
Find reference SQL file [Database_File_Latency_Check.sql](https://github.com/chanandrew96/MyLearning/blob/main/MSSQL/LatencyCheck/Database_File_Latency_Check.sql) for getting the average tot latency for each database  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/867617f9-a752-4a24-b42f-1274e2359661)  
> The code reference from [Disk Latency for SQL Server Database and Transaction Log Files](https://www.mssqltips.com/sqlservertip/6125/disk-latency-for-sql-server-database-and-transaction-log-files/) and  
[Identifying SQL Server Disk Latency](https://theserogroup.com/dba/identifying-sql-server-disk-latency/)  
The latency ms and corresponding description  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/59ccae04-c944-4ec8-8e62-4a202fb9f854)  
### Use dbatools for checking
[dbatools.io](https://dbatools.io/) provided tool [Test-DbaDiskSpeed](https://docs.dbatools.io/#Test-DbaDiskSpeed) which can be executed on PowerShell and return the performance and latency on I/O read & write  
``` PowerShell
# Sample from https://theserogroup.com/dba/identifying-sql-server-disk-latency/
Test-DbaDiskSpeed -SqlInstance localhost -SqlCredential sa | Format-Table -Property Database, SizeGB, FileName, FileID, FileType, DiskLocation, Reads, AverageReadStall, ReadPerformance, Writes, AverageWriteStall, WritePerformance, 'Avg Overall Latency' | Out-String -Width 4096 |out-file c:\temp\DbaDiskSpeed.txt
```  

# Fragmentation Check
Find reference SQL file [Table_Index_Fragmentation_Check.sql](https://github.com/chanandrew96/MyLearning/blob/a21143985529b7f0decd75afad4f0ed164653e03/MSSQL/LatencyCheck/Table_Index_Fragmentation_Check.sql)  

## Rebuild Index to decrease the fragmentation percentage and page
``` SQL
-- Format
ALTER INDEX [INDEX_KEY] ON [TABLE_NAME] REBUILD
-- Sample
ALTER INDEX PK__AMDItemD__727E838BA714CE58 ON AMDItemDetail REBUILD
```  

# Performance Issue 
## 碎片問題

## Performance Issue Reference 
[Troubleshoot slow SQL Server performance caused by I/O issues](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-sql-io-performance)  
[RDS SQL Server - 最佳实践 - 高CPU使用率系列之索引缺失](https://developer.aliyun.com/article/72265)  
[RDS SQL Server - 最佳实践 - 高CPU使用率系列之二索引碎片](https://developer.aliyun.com/article/72348)  
[[笔记整理]SQL Server 索引碎片 和 重建索引](https://www.cnblogs.com/hydor/p/4272157.html)  
[对数据库磁盘驱动器SQL Server进行碎片整理](https://learn.microsoft.com/zh-cn/troubleshoot/sql/database-engine/database-file-operations/defragmenting-database-disk-drives)  
[[SQL SERVER][Memo]邏輯碎片這檔事(1)](https://dotblogs.com.tw/ricochen/2013/01/02/86641)  
[Day10_淺談Index與FRAGMENTATION](https://ithelp.ithome.com.tw/articles/10077461)  
[Day1_TempDB特性與效能簡介](https://ithelp.ithome.com.tw/articles/10075394)  
[数据表出现了碎片化，严重影响性能怎么办？](https://www.modb.pro/db/50072)  
[MySQL 碎片问题](https://zhuanlan.zhihu.com/p/534738311)  

# DBCC
To execute DBCC in SSMS, you may need to enable SQLCMD Mode  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/337a483f-c610-48ce-86ef-b80c81910714)  
[Enable SQLCMD Scripting in Query Editor](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/edit-sqlcmd-scripts-query-editor?view=sql-server-ver16#enable-sqlcmd-scripting-in-query-editor)  

## Check Fragmentation
Execute `DBCC SHOWCONTIG`  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/7ae24375-5f9f-4496-bbda-f5c9d1426f75)  
Check the Scan Density (掃描密度) for each table, there are fragmentation if the value is less than 100  
Logical Scan Fragmentation (邏輯掃描碎片) with 0% is the best result  
> If fragmentation is less than 5%, it is not worthy to perform reindex or index defrag  

### Reindex with DBCC
Execute `DBCC DBREINDEX` to perform reindex on all index  
New index will be created and replace the old index  
**Advantages:**
- Rebuild the statistics
- Can work faster with multi-processor on large and table with high fragmentation

**Disadvantage:**
- Take the table to Offline when reindexing
- Require storage space 

### Index Defrag with DBCC
Execute `DBCC INDEXDEFRAG` to perform reindex on specific index  
**Advantages:**
- Smaller performance affect than reindex
- Better work in production environment with no downtime

**Disadvantage:**
- Slow when working with large index
- Dependcy on the server

## FragmentationReferences
[RDS SQL Server - 最佳实践 - 高CPU使用率系列之索引缺失](https://developer.aliyun.com/article/72265)  
[RDS SQL Server - 最佳实践 - 高CPU使用率系列之二索引碎片](https://developer.aliyun.com/article/72348)  
[MySQL表碎片化（Table Fragmentation）以及处理](https://blog.csdn.net/qq_35789269/article/details/111938089)  

# SQL Server Tools for Debug & Monitor
- [ApexSQL (Not Free)](https://www.apexsql.com/)
- [Best FREE SQL Server Tools for Database Developers and Administrators!](https://codingsight.com/free-tools-for-mssql-database-developers-and-administrators/)  

# Create Dummy Data
``` SQL
SELECT *
FROM 
(VALUES ('ID0001', 'Value 1'),
  ('ID0002', 'Value 2'),
  ('ID0003', 'Value 3')
) x([ID],[ValueColumn])
```
