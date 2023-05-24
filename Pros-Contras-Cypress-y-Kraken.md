# Pros y Contras
## Pros de Cypress:
* Dispone de una mayor cantidad de documentación con respecto a Kraken.
* Su interfaz de usuario resulta más amigable y fácil de usar.
* La curva de aprendizaje es menos pronunciada, con respecto a Kraken.
* Resulta más sencillo localizar los elementos HTML que se necesita.
* Implementar el patrón Given When Then es mucho más sencillo para el programador (solo es comentar donde se encuentran los pasos Given, Then y When en el código).

## Contras de Cypress:
* La implementación del patrón Given-When-Then se aleja del lenguaje natural que se pretende alcanzar.

## Pros de Kraken:
* La implementación del patrón Given-When-Then se acerca al lenguaje natural que se desea alcanzar.
* El informe HTML es muy fácil de entender y utilizar.
* El código es altamente reutilizable, ya que los "steps" (pasos) pueden ser utilizados en múltiples escenarios sin tener que reprogramarlos.

## Contras de Kraken
* Compatibilidad con diferentes entornos.
* Puede resultar más complicado encontrar los elementos HTML deseados.
* La interfaz de usuario de pruebas no es tan amigable como la de Cypress, y el seguimiento paso a paso de la prueba puede ser más difícil.
* Sólo se puede ejecutar un archivo *.feature* a la vez.
* Durante la ejecución de las pruebas, el navegador siempre está en primer plano, lo que impide utilizar la máquina para otras tareas.
* La curva de aprendizaje es más pronunciada.
* Hay poca documentación disponible.
* Pocas funcionalidades faker disponibles.

