# Interfaces en Java
Un interfaz es una lista de acciones que puede llevar a cabo un determinado objeto, es una colección de métodos abstractos y propiedades constantes. En una clase además de aparecer los métodos aparecía el código para dichos métodos, en cambio en un interfaz sólo existe el prototipo de una función.
La principal diferencia entre interface y abstract es que un interface proporciona un mecanismo de encapsulación de los protocolos de los métodos sin forzar al usuario a utilizar la herencia

### ¿Cómo se usan las interfaces?
Para el uso de interfaces proporciona dos palabras reservadas para trabajar con interfaces: interface e implements.
![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-GeraldJT/blob/main/Captura%20de%20pantalla%20(389).png)
![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-GeraldJT/blob/main/Captura%20de%20pantalla%20(390).png)
    Debemos crear una clase que implementa la interfaz. Implementarla en cada uno de los métodos de la interfaz.
    Podemos definir métodos que usen como parámetro objetos que implementen la interfaz. 
    Basta unir el nombre de la interfaz como el tipo del parámetro.
    Luego, las instancias de una clase que implemente la Interfaz, pueden tomar el lugar del argumento donde se espere alguien que implemente la interfaz.
###   EJEMPLO DE INTERFAZ
![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-GeraldJT/blob/main/Captura%20de%20pantalla%20(385).png)
### Variables en interfaces
Las variables se pueden declarar en una interfaz, pero son implícitamente públicas, estáticas y finales (public, static, y final).
Para definir un conjunto de constantes compartidas, cree una interfaz que contenga solo estas constantes, sin ningún método. Cada archivo que necesita acceso a las constantes simplemente “implementa” la interfaz. 
### EJEMPLO
![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-GeraldJT/blob/main/Captura%20de%20pantalla%20(387).png)
Ventajas:
El uso de las interfaces Java proporciona las siguientes ventajas:

- Organizar la programación.
- Permiten declarar constantes que van a estar disponibles para todas las clases que queramos (implementando esa interfaz)
- Obligar a que ciertas clases utilicen los mismos métodos (nombres y parámetros).
- Establecer relaciones entre clases que no estén relacionadas.

Bibliografía
-https://javadesdecero.es/intermedio/interfaces-ejemplos/
-https://es.wikipedia.org/wiki/Interfaz_(Java)