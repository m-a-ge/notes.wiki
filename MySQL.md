Just wanted to create a quick note regarding this RDBMS

## Examples of SQL queries

TIMESTAMP and DATATIME format - `'0000-00-00 00:00:00'`

```sql
SELECT * FROM playercounts WHERE metric_datetime BETWEEN "2016-05-19 09:50:00" AND "2016-05-19 10:30:00";
```