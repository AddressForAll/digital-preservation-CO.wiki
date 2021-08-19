Welcome to the digital-preservation-CO wiki!

## Rascunho relatórios

```sql
SELECT f.pck_id, substr(f.pck_fileref_sha256,1,7) as hash_prefix,
       f.ftname, (f.feature_asis_summary->>'n')||' '||(f.feature_asis_summary->>'n_unit') AS  features,
       (f.feature_asis_summary->>'size')||' '||(f.feature_asis_summary->>'size_unit') AS size,
       (f.feature_asis_summary->'bbox_km2')::int AS bbox_km2 ,
       f.file_type, f.file_id
FROM ingest.vw03full_layer_file f order by 1, 2;;

SELECT pck_id, substr(pck_fileref_sha256,1,7) as prefix,
       file_meta->>'file' as file,
       file_meta->>'size' as size,
       substr(file_meta->>'modification',1,10) as modification  
FROM ingest.layer_file order by 1,2;

SELECT pck_id, substr(pck_fileref_sha256,1,7) as hash_prefix,
       'http://dl.digital-guard.org/'||pck_fileref_sha256 url_download 
FROM ingest.layer_file order by 1,2;
----

SELECT *, 
  format('CREATE VIEW %s AS SELECT * FROM ingest.feature_asIs WHERE file_id=%s;', vwname, tmp_file_id) AS sql_create 
FROM (
  SELECT f.pck_id, 
     substr(f.pck_fileref_sha256,1,7) as hash_prefix, 
     f.ftname, file_id as tmp_file_id, 
     'vw_pk'||replace(pck_id::text,'.','_') || (regexp_matches(ftname,'^.+(?=_)'))[1] ||'_'||file_id AS vwname
  FROM ingest.vw03full_layer_file f order by 1, 3,4
) t;
```

Faltou UNION, por hora vai


```sql
CREATE VIEW ingest.vw_pk1_001block AS SELECT * FROM ingest.feature_asIs WHERE file_id=3;
CREATE VIEW ingest.vw_pk1_001genericvia AS SELECT * FROM ingest.feature_asIs WHERE file_id=2;
CREATE VIEW ingest.vw_pk1_001geoaddress AS SELECT * FROM ingest.feature_asIs WHERE file_id=4;
CREATE VIEW ingest.vw_pk1_001via AS SELECT * FROM ingest.feature_asIs WHERE file_id=1;
CREATE VIEW ingest.vw_pk2_001geoaddress AS SELECT * FROM ingest.feature_asIs WHERE file_id=6;
CREATE VIEW ingest.vw_pk2_001via AS SELECT * FROM ingest.feature_asIs WHERE file_id=5;
CREATE VIEW ingest.vw_pk3_001block AS SELECT * FROM ingest.feature_asIs WHERE file_id=12;
CREATE VIEW ingest.vw_pk3_001geoaddress_7 AS SELECT * FROM ingest.feature_asIs WHERE file_id=7;
CREATE VIEW ingest.vw_pk3_001geoaddress_8 AS SELECT * FROM ingest.feature_asIs WHERE file_id=8;
CREATE VIEW ingest.vw_pk3_001nsvia_13 AS SELECT * FROM ingest.feature_asIs WHERE file_id=13;
CREATE VIEW ingest.vw_pk3_001via_9 AS SELECT * FROM ingest.feature_asIs WHERE file_id=9;
CREATE VIEW ingest.vw_pk3_001via_10 AS SELECT * FROM ingest.feature_asIs WHERE file_id=10;
```
Depois rodar no terminal:
```sh
pg_dump -n ingest postgres://postgres@localhost/ingest2 | gzip > COLOMBIA_pg_dump_2021-08-16.sql.gz

ls -lh COLOMBIA_pg_dump_2021-08-16.sql.gz
# ...  847M ago 19 09:37 COLOMBIA_pg_dump_2021-08-16.sql.gz
sha256sum  COLOMBIA_pg_dump_2021-08-16.sql.gz
# 757c757eb3b3dbabe31b16e449b19ad8520c56b2ec00fe1c6a33758ba4fe31ec  COLOMBIA_pg_dump_2021-08-16.sql.gz
md5sum  COLOMBIA_pg_dump_2021-08-16.sql.gz
# 227f99625cc8eb3d3da50fd5d93fd203  COLOMBIA_pg_dump_2021-08-16.sql.gz
```
para recuperar para uma base `test` usar ??:

```sh
gunzip COLOMBIA_pg_dump_2021-08-16.sql.gz | psql postgres://postgres@localhost/test
```

```