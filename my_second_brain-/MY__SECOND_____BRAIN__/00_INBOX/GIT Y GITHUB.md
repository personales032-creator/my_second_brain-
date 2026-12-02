
Ok ya sabemos a nivel intermedio de como se usa **git** y **github** , sin embargo es bueno tener a la nota todo lo relacionado con este sistema y como funciona por lo cual vamos desde el inicio , cuales son sus mejores herramientas que debo explotar al máximo y como esto me ayudara día a día .

---
## RESUMEN PRACTICO 

Primero una precisión clave: **Git** es el sistema de control de versiones local/distribuido (los comandos que corres en tu terminal) y **GitHub** es la plataforma en la nube donde alojas repositorios remotos, haces _pull requests_, _issues_ y _actions_ (además existe el CLI `gh`). Para trabajar de verdad sin tropezar, los que tienes que saberte de memoria son los de **Git** y el flujo con **remotos (GitHub)**.

![[Pasted image 20261202155611.png]]

---
## Comandos principales de configuración inicial y creación de repositorios 

-   git config --global user.name "Tu nombre del repositorio como aparece" (Define tu nombre en los commits quien lo hizo y a que horas)

-  git config --global user.email "Tu correo el cual hiciste la cuenta github" (Define el correo el cual debe coincidir con la cuenta **github** si quieres vincular los commits que es lo ideal  ) 

- git config --list  (Muestra la configuración activa )

- git init (Convierte la carpeta actual en un repositorio git )

- git clone "url del repositorio" (descarga un repositorio remoto de **GITHUB** a mi computador)

---
## Ciclo diario : estado , staging y commit

-  git status (muestra los archivos modificados , sin seguimiento (untracked)) y listo para commit (staged) 

- git add .  **O** git add "nombre del archivo " ( pasa un archivo al área de preparación )

- git commit -m "un mensaje que necesites decir para lo que estas subiendo" (Guarda una instantánea de todos los cambios preparados en la historia local )

- git commit  --amend -m "nuevo mensaje para el local storage" (modifica el ultimo commit **O** añade cambios olvidados si existen **git add** antes)

- git diff (Muestra cambios no preparados unstage)

- git diff --staged (Muestra lo que ya esta listo para el ultimo commit ) 

---
## Ramas (Branches) y navegación

- git branch  (Lista de ramas locales también indica la actual  ) 

- git branch "nombre " (crea una nueva rama sin cambiar a ella )

- git switch "nombre" / git checkout "nombre" (Cambia a otra rama )

- git switch -c "nombre" / git checkout -b "nombre " (Crea una rama y cambia a ella en un paso )

- git branch -d "nombre" (Borra una rama ya fusionada de forma segura)

- git branch  -D "nombre" (Fuerza el borrado de una rama aunque no este fusionada)

- git branch -m "nombre" (Renombra rama actual)

---
## Sincronizacion con Github (Remotos)

- git remote -v  (Lista los remotos configurados **origin** suele ser el principal y sus **URLS**)

- git remote add origin "URL de tu repositorio" (vincula tu repo local con el repositorio de github que pusiste )

- git fetch (Descarga ramas , etiquetas y commits nuevos de github sin tocar tu código de trabajo ) 

- git pull (ejecuta **fetch** y fusiona **merge** los cambios de la rama remota con tu rama actual )

- git pull --rebase (Trae cambios remotos y re ubica tus commits locales encima para mantener un historial lineal )

-  git push -u origin "rama" (Sube la rama **GITHUB** y configura el seguimiento upstream para futuros **git push / git pull**) 

- git push (sube tus commits locales a **GITHUB** )

---
## Fusión (merge) , rebase y cherry pick

- git merge "rama" (Fusiona "rama x" dentro de la rama en la que estas parado )

- git merge --abort (cancela una fucion si hay conflictos y quiero volver atras)

- git rebase "rama base" (Replica los commits de tu rama actual sobre la punta de "rama-base ")

- git  rebase --continue / git rebase --abort  (Continua o cancela un rebase tras resolver conflictos )

- git cherry-pick "hash-commit" (Copia y aplica un commit especifico de otra rama a tu rama actual ) 

---
## Historial , Inspección y Búsqueda

- git log --oneline --graph --decorate --all (Muestra el historial compacto , ramas y fusiones de forma visual )

- git show "hash"  (Muestra los detalles y el diff de un commit concreto )

- git log -S "texto" (Busca en el historial commits que añadieron  o eliminaron ese texto )

---
## Guardar cambios temporales (stash) y limpiar 

- git stash (Guarda temporalmente cambios sin commit y limpia el directorio de trabajo )

- git stash push -m "nota" (Guarda el stash con una etiqueta descriptiva)

- git stash list (Lista los stashes guardados)

- git stash pop (Recuperar el ultimo stash y lo elimina de la pila)

- git stash apply  (Recuperar el stash manteniendo una copia guardada)

- git clean -fd  (Elimina archivos y carpetas untracked que no están ignorados )

---
## Deshacer errores (Seguros y destructivos)

- git restore "archivo" (Descarta los cambios locales no preparados en un archivo )

- git restore --staged "archivo" (Saca un archivo de staging sin borrar tus cambios en el disco )

- git revert "hash"  (Crea un nuevo commit que invierte los cambios de "hash". Es la forma segura de deshacer algo ya publicado en ramas compartidas )

- git reset --soft HEAD~1 (Deshace el ultimo commit pero mantiene los cambios en staging )

- git  reset --mixed HEAD~1 (Deshace el ultimo commit y deja los cambios sin preparar en tu carpeta)

- git reset --hard  HEAD~1  (Deshace el ultimo commit y borra los cambios asociados , evitalo en ramas compartidas ) 

---
## Etiquetas (tags) y GITHUB CLI (gh)

- git tag v1.0.0 (Crea una etiqueta ligera útil para releases)

- git push origin v1.0.0 (Sube una etiqueta a GITHUB)

- gh pr create / gh pr list / gh pr checkout "numero" (comandos clave de GITHUB CLI para crear , listar o probar pull requests desde la terminal sin abrir el navegador)



