Esta clase de java contiene métodos para responder a las distintas queries que aparecen en la página.
# FilmQuery / ActorQuery
Reciben el título de una película o el nombre y apellido de un actor y devuelven los actores que trabajan en la película / películas en las que ha trabajado dicho actor.
Si no lo encuentra en la base de datos, devuelve una NoSuchFieldException, y si está en la base de datos pero no en el grafo devuelve una IllegalArgumentException. En la página Base de datos/Grafo de la wiki explicamos el por qué de esta decisión.

# DistanceQuery
Recibe dos actores en formato "Apellido, Nombre" y devuelve el objeto PathFinder para el cálculo de la distancia entre ellos y el camino entre los mismos. Devuelve las excepciones de la misma forma que filmQuery y actorQuery.

# YearQuery
Devuelve un iterable con las películas del año especificado como argumento, mediante un método de la clase Database.