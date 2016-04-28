El proyecto consolida todos los desafíos propuestos en la unidad Selenium Avanzado.

Se implementó page objects de la siguiente forma:

Una clase abstracta llamada abstract page con un objeto del tipo WebDriver. De esta clase heredan todas las clases concretas 
que representan las páginas del sitio. Se crearon 3 clases concretas. 
* Página Principal: Representa la home del sitio. Implementa los métodos buscar un producto y obtener todos los productos.
* Página Producto: Representa la página del producto al que se accede. Implementa el método que devuelve el titulo del producto.
* Página Buscador: Representa la página luego de que se busca un producto. Implementa los métodos acceder al primer producto de la lista y título del primer producto.

En relación a los test se implementa un método llamado crear archivo el cual instancia la pagina principal y llama al método buscar todos los productos que devuelve un array de strings con los nombres. El contenido de este array es persistido en un archivo en la ruta C:\\paramemtros_productos.txt 
El método crear archivo es llamado en data1, método que parametriza las pruebas unitarias.
Los test unitarios son 
* testVerificarTitulo: Verifica el titulo del primer producto.
* testVerificarTituloAlAcceder: Verifica el titulo del producto al acceder a su pagina.

