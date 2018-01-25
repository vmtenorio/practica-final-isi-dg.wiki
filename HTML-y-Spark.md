Hemos querido realizar una interfaz gráfica para la práctica partiendo de una plantilla. La funcionalidad de esta parte está implementada en Main parcialmente (todos los métodos serve) y en la clase ServeHtml.java.

# Métodos clase ServeHtml
## Makefile
Proporciona un objeto File a partir del nombre de un fichero.

## ReadInsert
Este método recibe un buffer de donde leer, que viene de la plantilla html de donde tenga que leer en cada caso. Además, si encuentra un comentario de insertar aquí, inserta contenido (tipo plantilla). Esto se podría hacer con otras funciones de Spark pero escapaba de la práctica.

## serveHtml
Llama a readInsert con el fichero a devolver y devuelve un String con el resultado de la petición.

## imageToBytes
Para servir una imagen.

## parseIterable
Pasa de un iterable de strings a una lista html.