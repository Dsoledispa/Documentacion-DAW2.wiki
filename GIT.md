#### Comandos basicos de git
```
git init
git status //muestra el estado del area de trabajo
git add -A //añade todo
git add . //añade todo
git add "filename"
git commit -m "message"
git log //muestra historial (id's) de commits
git show [commit]
```
#### Branches (ramas)
```
git branch //listado de ramos y en que rama estas
git branch "filename" // crear rama nueva
git checkout "branch name"
git branch -m old-branch new-branch //renombrar
git branch -d "branch name" //eliminar branch (tienes que estar fuera de rama)
git reset --hard "commit" //para volver en un punto anterior
git log >> logs //para crear un documento que contenga los logs
// si solo se pone un > se elimina el doc
```
#### Merge (fusion)
```
git merge oneCol (dentro de master)
```
#### Bajar doc
```
git clone "url"
```
#### Subir doc
```
git push origin main
```
#### Hacer un merge desde github
```
pull requests
//eliminar rama secundaria
git pull
git pull origin master --allow-unrelated-histories
git pull --all
```

### ruta en la nube
```
git remote -v
git remote set-url origin new.git.url/here
```