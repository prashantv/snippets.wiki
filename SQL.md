## Count how many rows match some criteria

```
SELECT
  group_key,
  COUNT(CASE WHEN len(key) > 0 THEN 1 END) AS count_key1_not_empty,
  COUNT(CASE WHEN key = value THEN 1 END) AS count_key_equal_value
FROM
  your_table
GROUP BY
  group_key;
```