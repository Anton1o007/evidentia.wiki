## Política de commits y creación de ramas
Durante el desarrollo del proyecto, se creará una rama por cada funcionalidad definida en el backlog del proyecto, cuyo nombre será del tipo **"RI-idTarea/nombre-funcionalidad"**. Esta rama se creará en base a develop.

Para los commits de las subramas se deberá seguir un esquema simple, como el que se indica a continuación:

**git commit -m "Funcionalidad: Incremento/Cambio realizado"**

Cuando se vaya a realizar el último commit de dicha subrama se procederá:

**git commmit -m "Funcionalidad: Done"**

Una vez se haya terminado la funcionalidad, se creará una pull request, en la que se detallará la funcionalidad implementada, los incrementos llevados a cabo, y los cambios realizados sobre el proyecto. En caso de que al realizar la pull request surjan errores, será el integrante que esté realizando la tarea, el encargado de solucionar dichos errores.

Finalmente, otro integrante del grupo, revisará la pull request y, en caso de que no haya errores, aceptará dicha pull request, quedando finalizada la implementación de dicha funcionalidad.

Por otro lado, en caso de que surjan errores en develop, se creará una subrama con el esquema **"hotfix/nombre-problema"**, en la que se corregirá el error, y se mergeará siguiendo la política de commits definida anteriormente.

También, a la hora de realizar el testeo, se creará una nueva rama tomando como base develop con el nombre **"test/tipo-de-testeo"**.

## Creación de release

Para la creación de release se seguirá la siguiente estructura:

* Creación de una etiqueta con la estructura: vx.y.z
* Título: Version x.y.z
* Explicación detallada de las distintas funcionalidades implementadas para la release.

### Nota sobre el versionado
* x: Conjunto de funcionalidades que cambian significativamente el funcionamiento de la aplicación web.
* y: Funcionalidades nuevas que amplían la aplicación web
* z: Arreglo de errores, bugs,...