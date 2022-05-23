### COLS
`COLS` prints the header (If available), the column indices and if the column is numerical

### COUNT
* `COUNT 3.14` returns the number of rows that contain `3.14` in at least one column
* `COUNT 3.14 IN 2` returns the number of rows that contain `3.14` in column index 2
* `COUNTEX 3.14` returns the number of rows that contain exactly `3.14` in at least one column
* `COUNTEX 3.14 IN 2` returns the number of rows that contain exactly `3.14` in column index 2

### DELETE
* `DELETE 3.14` removes rows that contain `3.14` in at least one column
* `DELETE 3.14 IN 2` removes rows that contain `3.14` in column index 2
* `DELETEEX 3.14` removes rows that contain exactly `3.14` in at least one column
* `DELETEEX 3.14 IN 2` removes rows that contain exactly `3.14` in column index 2

### REPLACE
* `REPLACE 3.14 999` replaces any appearance of `3.14` with `999`
* `REPLACE 3.14 999 IN 2` replaces any appearance of `3.14` with `999` in column index 2
* `REPLACEEX 3.14 999` replaces any exact appearance of `3.14` with `999`
* `REPLACEEX 3.14 999 IN 2` replaces any exact appearance of `3.14` with `999` in column index 2
* Use `NULL` for empty

### Example Usage

```
0	a	s	d	f
1	a	s	d	f
1.1	a	s	d	g
```

`REPLACE .1 NULL`

```
0	a	s	d	f
1	a	s	d	f
1	a	s	d	g
```

`DELETE 1`

```
0	a	s	d	f
```