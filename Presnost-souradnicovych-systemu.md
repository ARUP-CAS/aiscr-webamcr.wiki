# Definovana presnost

# Migrace presnosti pro stavajici DB
Pro migraci presnosti stavajicich dat je pouzita funkce [ST_ReducePrecision](https://postgis.net/docs/ST_ReducePrecision.html).

```
SELECT ST_AsText(ST_ReducePrecision('POINT(1.412 19.323)', 0.1));
    st_astext
-----------------
 POINT(1.4 19.3)
```