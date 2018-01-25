Parser recibe como argumentos los nombre de las películas y de los actores en el formato que vienen en los archivos de texto y devuelve la información que será guardada en la base de datos. Para ello hace uso de las clases Pattern y Matcher de java.util.regex, y de expresiones regulares. Devuelven un IllegalArgumentException si el formato es incorrecto.

# Métodos de film
Recibe películas en formato: "Título (Año)" y devuelven el título (getFilmTitle) o el año (getFilmTitle).

# Métodos de actor
Recibe actores en formato: "Apellido, Nombre" y devuelven el nombre (getActorName) o el apellido (getActorSurname).