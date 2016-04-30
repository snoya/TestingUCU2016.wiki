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

### Conclusiones:

En primer lugar me pareció muy interesante esta tarea y la materia en general. En la actualidad trabajo como Analista Business Intelligence y trabajo básicamente mucho con clientes, SQL, medir la performance del negocio en indicadores, construir interfaces de visualización de datos, etc. Menciono esto porque no conocía las herramientas y si no hubiera cursado la materia no las hubiera conocido ni por experiencia profesional. Todos los conocimientos aprendidos en esta unidad como automatización del testing de interfaces web los puedo extrapolar a mi trabajo para testear los dashboard y para mi es muy valioso. 

Por otro lado hablando sobre lo que aprendimos y aplicamos en estas tareas, pienso que son herramientas que permiten a los desarrolladores programar y testear más rápido y con seguridad de que las reglas funcionales se están aplicando. Se acortan mucho los tiempos de prueba aunque aumenta la complejidad ya que hay que mantener el código de las pruebas unitarias. Si el código de las pruebas es mantenido y tiene implementadas todas las reglas del funcionales, automatizar pruebas es fundamental para tener software de calidad y ahorrar costos. 
A partir mi experiencia personal en el desarrollo de software pienso que lo más difícil es generar los casos de pruebas y estos tener que repetirlos en todos los test unitarios. Me pareció muy útil utilizar Data-Driven test ya que soluciona este problema. 
Se tiene una base de datos con el set de datos de prueba y lo que deberían ser las salidas. Desde el principio del desarrollo es deseable que las pruebas sean desarrolladas teniendo en cuenta incorporar este método de testing.