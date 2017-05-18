Actualmente para este projecto hay repositorios de git (Servidor privado dentro de la UCR), github (Público) y el servidor web (Desarrollo/Pruebas). Actualmente github se utliza para desarrollo y se suben los cambios solamente cuando estan listos al servidor pasando previamente por el Servidor git.

## Agregando otro repositorio remoto de Git desde un computadora local
Asumiendo que el projecto que se clono es el de github, hay que agregar otro repositorio de git. Para hacer esto nos posicionamos en el directorio donde esta el projecto y ponemos
```bash
git remote add upstream <repo de git>
```
**upstream** es simplemente el nombre que le vamos a dar al repositorio. Tenemos que reemplazar **<repo de git>** por el url real de repositorio de git que esta en el servidor. Este paso solamente hay que hacerlo una vez por computadora.


## Subir los cambios al Servidor Git Privado desde una computadora local
> Las instrucciones a continuación asumen que se siguió el [flujo de trabajo](https://github.com/PreventecUCR/monitorsngr/wiki/Flujo-de-trabajo).

Primero nos posicionamos en el directorio donde esta el projecto y bajamos los cambios que estan en master
```bash
git pull origin master
```
> **IMPORTANTE** el branch master es una copia de lo que esta en el servidor y no se debe de mezclar cambios incompletos.
Para subir los cambios al repositorio del servidor, simplemente ponemos
```bash
git push upstream master
```

## Bajar los cambios al servidor y hacer un deployment
Actualmente hay 2 usuarios linux en el servidor. El usuario `root` esta encargado de bajar los cambios y el usuario `desarrollo` de usar drush y hacer los hacer deployments de los features.

### Bajar los cambios
1. Ingresar al servidor como root `ssh root@<ip del servidor>`
2. Ingresar al directorio donde esta el projecto `cd /home/e-smith/files/primary/html/monitorsngr/`
3. Bajar los cambios con git `git pull origin master`

### Deployment
1. Ingresar como el usuario desarrollo al servidor `ssh desarrollo@<ip del servidor>`
2. Habilitar bash en caso de que no este habilitado `bash`
3. Ingresar al directorio donde esta el projecto `cd files/primary/html/monitorsngr/`
4. Ejecutar este comando de drush `drush master-scope local; drush master-execute -y; drush fra -y; drush cc all`.

### Drush
Esta es una pequeña explicación de cada parte del comando de drush usado para hacer deployment:
1. `drush master-scope local; drush master-execute -y`: Habilita/Desabilita los modulos especificados en el settings.php
2. `drush fra -y`: Revierte todo los [features](https://www.mikestiv.com/blog/features-module-explained).
3. `drush cc all`: Limpia todos los caches.