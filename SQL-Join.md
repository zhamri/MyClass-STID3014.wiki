## Inner Join

#### Join Two Tables
```sql
SELECT <select_list>
FROM TableA A
INNER JOIN TableB B 
ON A.Key = B.Key;
```

#### Join Three Tables
```sql
SELECT <select_list>
FROM TableA A
INNER JOIN TableB B ON A.Key = B.Key
INNER JOIN TableC C ON B.Key = C.Key;
```

## Left Join

```sql
SELECT <select_list>
FROM TableA A
LEFT JOIN TableB B 
ON A.Key = B.Key;
```

```sql
SELECT <select_list>
FROM TableA A
LEFT JOIN TableB B 
ON A.Key = B.Key
WHERE B.Key IS NULL;
```
>Remember --> WHERE B.Key IS NULL

## Right Join

```sql
SELECT <select_list>
FROM TableA A
RIGHT JOIN TableB B 
ON A.Key = B.Key;
```

```sql
SELECT <select_list>
FROM TableA A
RIGHT JOIN TableB B 
ON A.Key = B.Key
WHERE A.Key IS NULL;
```
>Remember --> WHERE A.Key IS NULL

## Outer Join

```sql
SELECT <select_list>
FROM TableA A
FULL OUTER JOIN TableB B 
ON A.Key = B.Key;
```

```sql
SELECT <select_list>
FROM TableA A
FULL OUTER JOIN TableB B 
ON A.Key = B.Key
WHERE A.Key IS NULL OR B.Key IS NULL;
```
>Remember --> WHERE A.Key IS NULL OR B.Key IS NULL
