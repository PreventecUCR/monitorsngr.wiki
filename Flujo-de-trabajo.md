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
