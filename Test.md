Los test para las distintas aplicaciones de la práctica se han realizado de acuerdo al criterio de cobertura de caminos principales según los grafos de los distintos métodos utilizados, adjuntos en la [carpeta grafos](https://github.com/vmtenorio/practica-final-isi-dg/tree/master/Grafos) del repositorio. Hemos escogido ese criterio ya que permite un análisis completo de las características de la aplicación de forma rápida y sencilla.
Además, hay algunos tests que contemplan casos del dominio de las entradas que no se contemplan mediante el anterior método, y la herramienta de cobertura de eclipse y PITclipse nos decían que no estaba todo completamente cubierto o que sobrevivían los bugs provocados por los cambios en PITclipse. Por todo esto hemos añadido algún que otro test, que detallaremos a continuación.

# Programas aportados
## Pathfinder
Los test que tienen puestos los caminos encima cubren los distintos caminos realizables. También hay dos test que prueban el happyPath y que no encuentre uno de los objetos, como casos extras.

## Graph
En este caso los métodos son muy cortos (por ello no tenemos los grafos contemplados). En este caso comprobamos que cubran todas las líneas (herramienta de cobertura) y corrijan todas las mutaciones (PITclipse) de los métodos utilizados en otras clases de la práctica.

# Programas realizados por el grupo
## Parser
En este caso obtenemos 3 caminos principales realizables para los distintos métodos de la clase. No ha hecho falta añadir ningún test extra.

## Queries
En este caso tenemos los distintos test de los caminos principales. No son muchos, pues son métodos cortos. Asimismo, hemos comprobado con algún test más que salte una excepción cuando uno de los argumentos es null.

## ServeHTML
Comprobado mediante las herramientas de eclipse que todo está cubierto. En este caso hemos implementado test utilizando la herramienta mockito, para no tener que leer un fichero que exista al probar el método readInsert, o para lanzar una excepción de BufferedReader.

## Database
Tenemos varios caminos principales dependiendo de qué método sea. También hay algún otro test para comprobar entradas límite y para hacer la cobertura completa. Hay que decir que no están contemplados los caminos que llevan al catch de SQLException, pues no nos podía salir a no ser que la conexión fuese null o algo por el estilo, con lo que nos saltaba antes la excepción (en el mismo test ya saltaba, sin llamar a los métodos de la clase Database).