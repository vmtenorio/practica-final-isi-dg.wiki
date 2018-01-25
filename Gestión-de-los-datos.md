En esta práctica guardamos los datos en dos estructuras, en un grafo y en una base de datos utilizando PostgreSQL en heroku.
# Grafo
En el grafo se guardan las películas en formato "Título (Año)" y los actores en formato "Apellido, Nombre".
El grafo se utiliza para calcular las películas en las que ha participado un actor o los actores que han participado en una película, y también para calcular la distancia entre actores.

# Base de datos
Tenemos dos tablas, una para películas en la que guardamos el título y el año de la misma, y otra para actores, en la que guardamos el nombre y el apellido del mismo.

La función del grafo es irrealizable con base de datos en nuestro caso ya que tenemos una limitación de 10.000 filas en la misma, y para poder hacer esto necesitaríamos una tabla que relacione película y actor, es decir, tendría una entrada por cada pareja película-actor, lo que nos generaría muchas filas. Esto es porque es una relación muchos a muchos, ya que en una película participan muchos actores y un actor puede participar en muchas películas.

La función de la base de datos en nuestro caso es que es más persistente que el grafo, dado que el grafo heroku lo borra en cuestión de minutos. Por ello la solución implementada es que cuando recibe una query de algo que tiene en la base de datos pero no en el grafo, carga el grafo en memoria a partir del fichero resources/movies.txt. Esto es mejor que cargarlo todo en la base de datos cada vez pues es muy lento, en el grafo es muy rápido.
La implementación de esto es la siguiente: al llegar una query de una película/actor/distancia que esté en la base de datos pero no en el grafo, los métodos de queries devuelven una IllegalArgumentException como podemos ver en la [página de Queries](https://github.com/vmtenorio/practica-final-isi-dg/wiki/Queries). El método de serve en cada caso carga de nuevo el grafo en memoria y vuelve a realizar la query.

Otra de las funciones de la base de datos es guardar por separado título y año de la película, y nombre y apellido del actor, para poder realizar distintas queries.