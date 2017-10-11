# SQL

[CREATE](#create)  
[SELECT](#select)  
[APPEND](#append)  
 [TABLE INTO TABLE](#table-into-table)  
 [APPEND VALUE](#append-value)  
[UPDATE](#update)   
[DELETE](#delete)  
[DROP](#drop)  
[MAKE TABLE](#make-table)  
[UNION](#union)  
[IF](#if)  
[TABLE Exits And Drop](#table-exits-and-drop)  

## CREATE

    /*
    SQL SERVER MULTI LINE COMMENT
    */

    USE database; 
    
    CREATE TABLE database.dbo.table (
      [FieldNameX] Varchar(MAX),
      [FieldNameY] Varchar(MAX)
    )

    /* FIELD TYPES  
    bigint numeric  
    bit smallint  
    decimal smallmoney  
    int tinyint  
    money   
    float real  
    Date and time  
    date datetimeoffset   
    datetime2 smalldatetime   
    datetime time    
    char varchar  
    text  
    nchar nvarchar   
    ntext   
    binary varbinary   
    image   
    cursor rowversion  
    hierarchyid uniqueidentifier  
    sql_variant xml  
    Spatial Geometry Types Spatial Geography Types  
    table  



## SELECT

## APPEND 
### TABLE INTO TABLE

    -- SQL SERVER TYPE [includes conversion from "uk date text" to "date" AND adds CURRENT Timestamp 

    USE Database

    INSERT INTO database.dbo.tableInto  ([Field1_Name], [Field2_Name],.......[Fieldn_Name],[TimestampField])
    SELECT [tmpField1_Name], [tmpField2_Name],CONVERT(date,[9],103)..........[tmpFieldn_Name],CURRENT_TIMESTAMP
    FROM database.dbo.tableFrom


### APPEND VALUE

    INSERT INTO database.dbo.table ( Field1,Field2 )
    SELECT m AS Expr1,n AS Expr2;


## UPDATE

    -- HERE VALE SET TO PREVIOUS VALUE WITH " REMOVED (CAN BE ONE QUERY)  

    USE Database  
    UPDATE [database].[dbo].[table] SET [FieldX]=REPLACE([FieldX],'"','')  
    UPDATE [database].[dbo].[table] SET [FieldY]=REPLACE([FieldY],'"','')  


## DELETE

    USE Database  
    DELETE  FROM [database].[dbo].[table] WHERE [FieldX] IS NULL OR [FieldY] IS NULL OR [FieldZ]='string'  

## DROP

    USE Database  
    DROP TABLE [database].[dbo].[table] 

## MAKE TABLE

    SELECT 1 AS Field1,'String' AS Field2 INTO NEW;  

## UNION 

    SELECT STATEMENT1  
    UNION ALL  
    SELECT STATEMENT2  

## IF

Basic SQL Server IF

    IF 1=2
    BEGIN
     SELECT * FROM [databaseName].[dbo].[Table1];  
     SELECT '1';
    END;
    ELSE
    BEGIN
     SELECT * FROM [databaseName].[dbo].[Table2];
     SELECT '2';
    END;

    SELECT 'OK';

## TABLE Exits And Drop

In a batch file using sqlcmd

    SET TEMPTABLE=table1  

    SET SQL=USE [databaseName];  
    SET SQL=%SQL% if (EXISTS(SELECT * FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_SCHEMA = 'dbo' AND  TABLE_NAME = '%TEMPTABLE%')) DROP TABLE [databaseName].[dbo].%TEMPTABLE%;  

    sqlcmd -S SERVER\SQLINSTANCE -E -Q "%SQL%"

In SQL

    USE [databaseName];  
    if (EXISTS(SELECT * FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_SCHEMA = 'dbo' AND  TABLE_NAME = 'table1')) DROP TABLE [databaseName].[dbo].[table1];  
