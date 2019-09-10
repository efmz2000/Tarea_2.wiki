# Propósito
El facade se utiliza para crear una sola interfaz de un conjunto de subsistemas. Definiendo una interfaz de alto nivel facilitando el manejo de los subsistemas.
# Contexto
* Se utiliza cuando hay mucha dependencia entre las clases de una abstracción y un cliente. En estos casos se utiliza una fachada para desacoplar los clientes y el subsistema, creando independencia entre subsistemas y portabilidad.
* El facade también se puede utilizar cuando se quieren dividir capas en el subsistema. Utilizando el facade para establecer un único punto de acceso a cada capa del subsistema. Y debido a esto se simplifican las dependencias entre subsistemas haciendo que se comuniquen mediante el facade
# Estructura


