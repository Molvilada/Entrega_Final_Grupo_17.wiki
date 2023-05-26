# Estrategia
La estrategia utilizada para escribir pruebas automatizadas se basó en diferentes enfoques dependiendo de los escenarios a validar.

## Pool de datos A-priori
En primer lugar, se tomó la decisión de utilizar pruebas A-priori para los escenarios que requerían validar los límites superiores e inferiores de las entradas. Esta elección se basó en el hecho de que, al probar los límites, no es necesario que los caracteres utilizados sean diferentes en cada iteración, lo que importa realmente es que los datos tengan la cantidad de caracteres requeridos para hacer las pruebas.

Para implementar esta estrategia, se generaron archivos JSON utilizando Schemas creados en Mockaroo. Estos archivos se crearon con los valores límite y se almacenaron junto con los archivos de pruebas. De esta manera, se pudo verificar si el sistema respondía correctamente ante los límites establecidos.

## Pool de datos (pseudo) aleatorio dinámico
En segundo lugar, se decidió utilizar APIs generadas con Mockaroo para los escenarios en los que se deseaba validar el soporte o restricción de una variedad de entradas, como caracteres especiales. Esta elección nos permitió generar automáticamente diferentes combinaciones de datos de prueba y evaluar cómo el sistema respondía ante ellas. Esta estrategia resultó especialmente útil para garantizar que el sistema pudiera manejar una amplia gama de casos de manera efectiva.

## Aleatorio
Por último, para los escenarios en los que se buscaba validar el correcto funcionamiento de cada funcionalidad de Ghost, se optó por pruebas aleatorias utilizando Faker. Al utilizar esta herramienta, se crearon datos ficticios y se ejecutaron pruebas con ellos para verificar que todas las funcionalidades del sistema respondían adecuadamente.

# Incidencias
A medida que se encontraban incidencias de error en la plataforma Ghost, se crearon incidencias en GitHub. Se identificaron dos tipos diferentes de incidencias durante el proceso. El primero de ellos fue cuando las pruebas no fallaban, pero se evidenciaba algo erróneo en la plataforma. Estas incidencias ayudaron a identificar áreas de mejora o posibles problemas en la interfaz o el comportamiento del sistema. El segundo tipo de incidencia fue cuando las pruebas fallaban debido a un error específico de Ghost. Estas incidencias permitieron identificar errores en el sistema que requerían corrección para asegurar un funcionamiento adecuado.