## Table Variables
<details>
    <summary><b>Explanation</b></summary>

- <details>
    <summary><u><b>Description</b></u></summary>

    Table variables are used within the scope of the routine or batch within which they are defined. They behave like other variables in their scoping rules. Once out of scope, they are disposed of.
    </details>

- <details>
    <summary><u><b>Problem with Table Variables</b></u></summary>

    **_They don't have distribution statistics and don't trigger recompiles_**. Because of this, SQL Server is not able to estimate the number of rows in a _table variable_ like it does for normal tables. When the optimizer compiles code that contains a _table variable_, prior to 15.x, it assumes the table is empty. This assumption causes the optimizer to compile the query using an expected row count of 1 for the cardinality estimate for a _table variable_.

    Now Because the optimizer thinks a _table variable_ contains a single row, it picks operators for the execution plan that work well with a small set of records, like `NESTED LOOPS` operator for a `JOIN` operation. The operator that works well on a small set of records do not always scale well when a _table variable_ contains a large number of rows. As per Microsoft temp tables might be a better choice than using a _table variable_ that contains more than 100 rows. And it also recommends that if you're joining table variable with other tables than you should consider using the query hint `RECOMPILE` to make sure that _table variable_ gets the correct cardinality estimates.

    Without the proper cardinality estimates, queries with large _table variables_ are known to perform poorly.
    </details>

- <details>
    <summary><u><b>Points to remember</b></u></summary>

    - One cannot change the table definition after the initial `DECLARE` statement.
    - One can use the allowed constraints (`CHECK`, `PRIMARY KEY`, `UNIQUE KEY`, and  `NULL/NOT NULL`) on _table variables_.
    - Distribution Statistics aren't maintained on its columns:  
        Which lead query optimizer to assume that _table variable_ is empty (or contains a single row), so it picks operators for the execution plan that work best with a small set of records, like `NESTED LOOPS` operator for a `JOIN` operation, which result in poor performance on `JOINS`.
    - Private:  
    Not accessible outside the routine or batch they were created, and are disposed of once the routine or batch ends.
    - Triggers fewer recompiles:
        - ✔️ Advantageous if you're expecting rows <= 100 in your _table variable_ and the query in which the _table variable_ is created, is not performing any complex operations using it.
        - ❌ Disadvantageous when vice-versa of the previous statement.
        - Go through the following reference:
            - [Table variable deferred compilation MSDN](https://docs.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing?view=sql-server-ver15#table-variable-deferred-compilation)
            - [Temp Table Recompiles](https://sqlserverplanet.com/optimization/temp-table-recompiles)
    - Requires less locking resources as they are _private_ to the process that created them.
    - Transaction rollbacks do not affect them because _table variables_ have limited scope and are not part of the persistent database.
    </details>

- <details>
    <summary><u><b>Usage</b></u></summary>
    
    - Return a table from a function.
    - Pass a table to a stored procedure.
    - To store a small amount of data in table format and not perform any complex queries on it, including joins.
    </details>
</details>

## Table-Valued Parameters
<details>
    <summary><b>Explanation</b></summary>

The Table-Valued Parameter (TVP) is a special type of table variable that extends its use. When table variables are passed as parameters, the table is materialized in the TempDB system database as a table variable and passed by reference, a pointer to the table in the TempDB.

One can declare table-valued variables, insert data into them, and pass these variables as table-valued parameters to stored procedures and functions. But they are limited by the fact that they are only passed as `READ-ONLY`. One ❌ can't do `UPDATE`, `DELETE`, or `INSERT` statements on table-valued parameter in the body of a routine.

One needs to create a User-Defined Table Type and define the table structure to use them.

    /* Create a table type. */
    CREATE TYPE LocationTableType 
    AS TABLE (
        LocationName VARCHAR(50)
        , CostRate INT
    );
    GO
    
    /* Create a procedure to receive data for the table-valued parameter. */
    CREATE PROCEDURE dbo. usp_InsertProductionLocation
        @TVP LocationTableType READONLY
        AS
        SET NOCOUNT ON
        INSERT INTO AdventureWorks2012.Production.Location
        (
            Name
            , CostRate
            , Availability
            , ModifiedDate
        )
        SELECT *, 0, GETDATE()
        FROM @TVP;
    GO
    
    /* Declare a variable that references the type. */
    DECLARE @LocationTVP AS LocationTableType;
    /* Add data to the table variable. */
    INSERT INTO @LocationTVP (LocationName, CostRate)
        SELECT Name, 0.00
        FROM AdventureWorks2012.Person.StateProvince;
  
    /* Pass the table variable data to a stored procedure. */
    EXEC usp_InsertProductionLocation @LocationTVP;

As the table-variable, the TVP ceases to exist once it is out of scope but the type definition remains until it is explicitly dropped.

The TVP solves the common problem of wanting to pass a local variable to dynamic SQL that is then executed by a `sp_executesql`.

    DECLARE @SeaAreas TABLE (NAME Varchar(20))
    INSERT INTO @SeaAreas (name)
    SELECT 'Viking' UNION SELECT 'North Utsire' UNION SELECT 'South Utsire' UNION SELECT 'Forties' UNION SELECT 'Cromarty' UNION SELECT 'Forth' UNION SELECT 'Tyne' UNION SELECT 'Dogger' UNION SELECT 'Fisher' UNION SELECT 'German Bight' UNION SELECT 'Humber' UNION SELECT 'Thames' UNION SELECT 'Dover' UNION SELECT 'Wight' UNION SELECT 'Portland' UNION SELECT 'Plymouth' UNION SELECT 'Biscay' UNION SELECT 'Trafalgar' UNION SELECT 'Finisterre' UNION SELECT 'Sole' UNION SELECT 'Lundy' UNION SELECT 'Fastnet' UNION SELECT 'Irish Sea' UNION SELECT 'Shannon' UNION SELECT 'Rockall' UNION SELECT 'Malin' UNION SELECT 'Hebrides' UNION SELECT 'Bailey' UNION SELECT 'Fair Isle' UNION SELECT 'Faeroes' UNION SELECT 'Southeast Iceland' 
 
    CREATE TYPE seanames AS TABLE (Name VARCHAR(20)) ;
    DECLARE @SeaAreaNames AS SeaNames ;
    INSERT  INTO @SeaAreaNames (name)
        SELECT  *
        FROM    @SeaAreas
    EXEC sp_executesql N'SELECT * FROM @MySeaAreas', N'@MySeaAreas [dbo].[seanames] READONLY', @MySeaAreas = @SeaAreaNames
</details>

## TempDB
<details>
    <summary><b>Explanation</b></summary>


</details>

## Use Tables in TempDB

## Temp Table
