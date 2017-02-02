# Flujo de trabajo

## Branches

Se trabajará siguiendo la metodología [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

* Branch de producción: `master` - Todas las ramas de features son mergeadas aquí
* Prefijo para feature branches: `feature/` - creadas a partir de `master`
* Prefijo para ramas de Hotfix: `hotfix/` - creadas a partir de `master`

Los nombres de las ramas deben iniciar con el identificador del caso (si existe), seguido por un guión y luego una breve descripción. Ejemplo:

    feature/SNGR-42-ficha-tecnica-compromisos

Las ramas deben borrarse tanto de forma local como remota una vez mergeadas.

## Commits

Haga commits tan pronto sea posible, tan frecuentemente como sea posible y haga push con regularidad. Mantenga sus commits [tan atómicos como sea posible](http://seesparkbox.com/foundry/atomic_commits_with_git).

### Mensajes de commit

Los mensajes de commit deben iniciar con el identificador del caso (si existe), seguido por dos puntos (:) y luego una breve descripción de lo que se está incluyendo en el commit. Ejemplo:

     SNGR-42: Se agrega tipo de contenido "Ficha técnica de compromisos."

##Trabajando con git desde la terminal.

Para trabajar con git primero tenemos que estar ubicados en el directorio del repositorio, para eso tenemos que navegar por terminal hasta dicho directorio, una vez en el directorio procedemos a verificar en que rama de git nos encontramos, para esto podemos utilizar el siguiente comando de git:

  `git branch`

este comando nos dará el listado de las ramas que actualmente existen en nuestro repositorio local y además destacará la rama en la que nos encontramos actualmente.

###Crear una nueva rama.

Siempre que vamos a empezar a trabajar es recomendado siempre crear una nueva rama a partir de la rama base que para este proyecto es la rama `master`, si ya empezamos a trabajar sin crear una rama no hay mucho problema igual podemos crear una nueva rama, los cambios que hemos realizado que esten fuera un commit se moverán automáticamente a la nueva rama.

Pasos a seguir:

 - Estar en la rama `master`, debemos que verificar que estemos en la rama `master` para esto hacemos uso del comando ya anteriormente mencionado `git branch` de no estar en la rama `master` debemos ejecutar:

  `git checkout master`

- Crear la nueva rama: para crear una nueva rama simplemente ejecutamos el comando `git checkout` con el parámetro `-b`
  `git checkout -b feature/PREV-mi-nombre-de-rama`

- Para cambiar de rama: si estamos en la rama master y queremos cambiar a la rama que creamos, se utiliza el comando git checkout -b "nombre de la rama creada".


###Pasar mis cambios al server de git (github, preventec, etc...)

Una vez modificados los archivos el siguiente paso es agregar los nuevos cambios a nuestra rama tanto localmente como remotamente.

Pasos a seguir:

- Siempre en el repositorio local, verificamos el estado actual del repositorio para ello hacemos uso del comando `git status`, este comando nos dirá cuales archivos están modificados, cuales aún no han sido agregados al repositorio, cuales han sido eliminados y además cuales ya han sido al estado intermedio _staging_

- Una vez verificados los archivos hacemos uso del comando `git add` este comando agrega los archivos al estado intermedio _staging_, en otras palabras los deja listo para ser "commiteados", básicamente lo que hacemos es un agrupamiento de los cambios que queremos que vayan en un `commit` especifico, ejemplo:

  `git add nombre_archivo.module`

- Ahora lo que queda es crear el `commit` con los cambios anteriormente agrupados para esto hacemos uso del comando `git commit` y haciendo uso del parametro `-m` para que este nuevo `commit` lleve una descripción precisa de los cambios realizados para nosotros en los archivos agregados al `commit` esta descripción debe ser escrita por nosotros, ejemplo:

  `git commit -m "PREV: se agregó nuevo hook_form_alter en module_example.module para poder autogenerar el titulo del nodo"`

- Ya con nuestro o nuestro `commits` listos lo único faltante es mandar estos cambios al servidor de git, para esto solamente es necesario ejecutar el comando `git push`, lo que hace este comando es básicamente es mandar los cambios al server, normalmente  cuando hacemos `git push` tenemos que especificar al `remote` (server) al cual queremos mandar la información, normalmente el nombre del server cuando clonamos un sitio es `origim`, además hay que pasar un tercer parametro que es el nombre de la rama de git en la cual queremos subir nuestros nuevos cambios, sabiendo lo anterior pasemos al ejemplo:

  `git push origin feature/PREV-mi-nombre-de-rama`

Como se puede ver en el ejemplo estamos apuntando al `remote` (server) *origin*  dentro del cual vamos a mandar nuestro cambios a la rama `feature/PREV-mi-nombre-de-rama`

El resto del proceso se lleva a cabo desde github, desde este sitio creamos el pull request y una vez pasado el proceso de revisión se hace merge a la rama master.
