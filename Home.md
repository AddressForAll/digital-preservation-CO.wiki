Welcome to the digital-preservation-CO wiki!

## Rascunho relatórios

```sql
SELECT f.pck_id, substr(f.pck_fileref_sha256,1,7) as hash_prefix,
       f.ftname, (f.feature_asis_summary->>'n')||' '||(f.feature_asis_summary->>'n_unit') AS  features,
       (f.feature_asis_summary->>'size')||' '||(f.feature_asis_summary->>'size_unit') AS size,
       (f.feature_asis_summary->'bbox_km2')::int AS bbox_km2 ,
       f.file_type
FROM ingest.vw03full_layer_file f order by 1, 2;;

SELECT pck_id, substr(pck_fileref_sha256,1,7) as prefix,
       file_meta->>'file' as file,
       file_meta->>'size' as size,
       substr(file_meta->>'modification',1,10) as modification  
FROM ingest.layer_file order by 1,2;

SELECT pck_id, substr(pck_fileref_sha256,1,7) as hash_prefix,
       'http://dl.digital-guard.org/'||pck_fileref_sha256 url_download 
FROM ingest.layer_file order by 1,2;

```

