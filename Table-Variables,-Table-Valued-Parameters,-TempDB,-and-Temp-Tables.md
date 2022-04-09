## Table Variables
<details>
    <summary><b>Description</b></summary>

Table variables are used within the scope of the routine or batch within which they are defined. They behave like other variables in their scoping rules. Once out of scope, they are disposed of.
</details>

<details>
    <summary><b>The Problem with Table Variables</b></summary>

**They don't have distribution statistics and don't trigger recompiles**. Because of this, SQL Server is not able to estimate the number of rows in a _table variable_ like it does for normal tables. When the optimizer compiles code that contains a _table variable_, prior to 15.x, it assumes the table is empty. This assumption causes the optimizer to compile the query using an expected row count of 1 for the cardinality estimate for a _table variable_.

Now Because the optimizer thinks a _table variable_ contains a single row, it picks operators for the execution plan that work well with a small set of records, like `NESTED LOOPS` operator for a `JOIN` operation. The operator that works well on a small set of records do not always scale well when a _table variable_ contains a large number of rows. As per Microsoft temp tables might be a better choice than using a _table variable_ that contains more than 100 rows. And it also recommends that if you're joining table variable with other tables than you should consider using the query hint `RECOMPILE` to make sure that _table variable_ gets the correct cardinality estimates.

Without the proper cardinality estimates, queries with large _table variables_ are known to perform poorly.
</details>

<details>
    <summary><b>Few important points to remember</b></summary>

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

<details>
    <summary><b>Usage</b></summary>

- Return a table from a function
- To store a small amount of data in table format and not perform any complex queries on it including joins.
</details>

## Table-Valued Parameters

## TempDB

## Use Tables in TempDB

## Temp Table
