# Reglas Estándar de Uso

Para estandarizar el código y evitar un impedance mismatch entre los cambios introducidos por diferentes personas en el grupo, se sugiere ~~obliga a~~ seguir lo siguiente:

* Se utilizará **CamelCase** para definir nombres y el idioma **inglés** para *todo* el código (si, incluso los comentarios).

* Se adoptará la convención de nombres estándar de Java para los packages: *todo.en.minuscula.separado.por.puntos.pudiendo.usarse.numeros.v1*

* Todos los mensajes y textos deben ser referencias al archivo strings.xml correspondiente.

* Los cambios *no* pueden ser impactados en `dev` directamente, deben ser desarrollados en una branch bajo la siguiente denominación: `dev_YYYYY`, siendo `YYYYY` un nombre significativo al feature que se está realizando.

![](https://i.imgur.com/M5R0KEC.jpg)

* El ciclo de desarrollo de una feature es:
  * Creación de una `Branch` bajo las reglas prácticas anterioriores y trabajar sobre ella.
  * Creación de un `Pull Request` o **PR** referenciando en su nombre.
  * Ante una necesidad de merge por consola, pararse en la `branch` de desarrollo y utilizar el comando: `git rebase dev` para traer los cambios y luego ajustar el feature a los nuevos cambios.
  * Esperar a que un (o varios) integrante(s) del grupo `valide` la **PR** y señale posibles errores u observaciones. Si existen observaciones, seguir `arreglarlas` y esperar a una nueva `validación`.
  * Si tanto el *automatic merge*, como el *CI* instalado, como una persona fisica validan el **PR**, mergearlo con el mensaje: `Resolves dev_YYYYY`. 
  * Finalmente, eliminar la `branch` si no se va a usar más, y volver al inicio.
 