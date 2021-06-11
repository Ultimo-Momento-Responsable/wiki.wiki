# ¿Cómo sé desde qué branch fue creada mi branch?

La respuesta corta es que no se puede. GitHub no tiene esa feature, y GIT no tiene una forma fácil de hacerlo. 

Los siguientes comandos sólo funcionan en el `git bash` o en cualquier consola de linux:

```bash
git show-branch \
| sed "s/].*//" \
| grep "\*" \
| grep -v "$(git rev-parse --abbrev-ref HEAD)" \
| head -n1 \
| sed "s/^.*\[//" 
```

```bash
git show-branch -a \
| grep '\*' \
| grep -v `git rev-parse --abbrev-ref HEAD` \
| head -n1 \
| sed 's/[^\[]*//' \
| awk 'match($0, /\[[a-zA-Z0-9\/-]+\]/) { print substr( $0, RSTART+1, RLENGTH-2 )}'
```

No garantizo que ninguno de los dos funciones. Aparentemente algunas personas están teniendo problemas, y no pude hacerlo andar en todos los casos.

Source: https://stackoverflow.com/questions/3161204/how-to-find-the-nearest-parent-of-a-git-branch