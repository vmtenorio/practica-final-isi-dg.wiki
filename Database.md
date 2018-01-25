Esta clase contiene los distintos métodos para el manejo de los datos de la base de datos de la asignatura.

# filmIsInDB / actorIsInDB
Devuelven true o false según encuentre la película o el actor en la base de datos. Para ello ejecuta la query, y si el string que devuelve el ResultSet está vacío, suponemos que no está en la base de datos.

# selectFilmYear
Devuelve un iterable, en este caso una pila, con las distintas películas que se han realizado en el año especificado como argumento, mediante una query a la base de datos.

# selectFilmTitle
Recibe como argumento **el título** de una película y devuelve las películas encontradas (idealmente una) en la base de datos en formato "Título (Año)". Esto nos permite buscarlo en el grafo posteriormente, pues es como está guardado en él.

# selectActor
Recibe como argumento el nombre y el apellido de un actor y devuelve los actores que encuentre en la base de datos (idealmente uno) en formato "Apellido, Nombre", para poder buscarlo en el grafo.

# insertFilm
Recibe una película en formato "Título (Año)", la parsea y la añade a la base de datos. Si el formato no es correcto, coge el nombre entero como título y de año pone 0.

# insertActor
Recibe un actor en formato "Apellido, Nombre", lo parsea, y lo añade en la base de datos. Si el formato no es correcto, coge lo que recibe como nombre y de apellido pone un string vacío.