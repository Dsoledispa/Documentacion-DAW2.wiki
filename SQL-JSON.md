## leer algo del json
```
SELECT JSON_VALUE(curriculum, '$.idiomas') FROM tbl_trabajador where id_usuario="2"
```
```
SELECT curriculum->'$.idiomas' FROM tbl_trabajador where id_usuario="2"
```

### que campo del JSON no tiene la propiedad idiomas
```
SELECT curriculum FROM tbl_trabajador where JSON_VALUE(curriculum, '$.idiomas') IS NULL
```