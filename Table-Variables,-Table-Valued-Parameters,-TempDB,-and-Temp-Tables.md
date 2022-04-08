## Table Variables
<details>
    <summary><b>Description</b></summary>

Table variables are used within the scope of the routine or batch within which they are defined. They behave like other variables in their scoping rules. Once out of scope, they are disposed of.
</details>

<details>
    <summary><b>Pros</b></summary>

- Pretty secure
- Trigger fewer recompiles in the routines where they are used than if you were to use temporary tables.
- Require less locking resources as they are _private_ to the process that created them.
- Transaction rollbacks do not affect them because table variables have limited scope and are not part of the persistent database.
</details>

<details>
    <summary><b>Cons</b></summary>


</details>

<details>
    <summary><b>Usage</b></summary>


</details>

## Table-Valued Parameters

## TempDB

## Use Tables in TempDB

## Temp Table
