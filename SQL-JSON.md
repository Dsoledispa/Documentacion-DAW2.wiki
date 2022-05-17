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

##JSON_SET
```
update tbl_trabajador set curriculum = JSON_SET(curriculum, '$.idiomas[0].nivel_idioma', "loco") where id_usuario=10
```
##JSON_INSERT
```
update tbl_trabajador set curriculum = JSON_SET(curriculum, '$.idiomas[0].nivel_idioma', "loco") where id_usuario=10
```
##JSON_REPLACE
```
update tbl_trabajador set curriculum = JSON_SET(curriculum, '$.idiomas[0].nivel_idioma', "loco") where id_usuario=10
```