This page contains common SQL commands used in day-to-day work

## `INNER JOIN`
![INNER JOIN](https://i.imgur.com/rDFeWqd.png)

Syntax:
```sql
SELECT *
FROM left_table
INNER JOIN right_table
ON left_table.id = right_table.id;
```
```sql
SELECT *
FROM left_table
  INNER JOIN right_table
    USING(id)
```