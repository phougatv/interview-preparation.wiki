## Temp Table
<details>
    <summary><b>Definition</b></summary>

Temp tables are used to store data temporarily. One can apply JOINs and perform CRUD operations using them.
</details>

<details>
    <summary><b>Types</b></summary>

There are two types of temp tables → Local temp table (LTT) and Global temp table (GTT).
- Local temp table →
    LTT have a single hashtag sign (#) as the first character of their name. They are accessible only by the connection in which they were created and are deleted after the connection is terminated. LTT are created in the `tempdb` with a unique name to avoid the same name conflict because they can be created with the same name by other connections.
- Global temp table →
    GTT must have their name's prefixed with double hashtags (##) and they are accessible across multiple connections. GTT can either be dropped explicitly using the `DROP TABLE ##<global_temp_table>` or automatically when all the connections are no longer actively using it.
</details>

<details>
    <summary><b>Pros</b></summary>

- 
</details>
