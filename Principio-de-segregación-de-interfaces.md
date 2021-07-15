# Principio de segregación de interfaces
Trata sobre las desventajas de las interfaces "pesadas", y guarda una estrecha relación con el nivel de cohesión de las aplicaciones.
Básicamente lo que nos quiere decir este principio es que "las clases que implementen una interfaz o una clase abstracta no deberían estar obligadas a utilizar partes que no van a utilizar".

Las interfaces nos ayudan a desacoplar módulos entre sí. Esto es así porque si tenemos una interfaz que explica el comportamiento que el módulo espera para comunicarse con otros módulos, nosotros siempre podremos crear una clase que lo implemente de modo que cumpla las condiciones.
### Ejemplos
Hay casos de proyectos que se han vuelto inmantenibles debido a la violación de este principio al crearse una clase en la que se va metiendo casi toda la funcionalidad en lugar de ir extrayéndola en diferentes clases. 
Esto va provocando que casi todos los cambios y bugs se encuentren siempre en la misma clase.
### En la siguiente imagen vamos a tomar a como ejemplo de sobrecarga hacía una solo interfaz
* ![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-GeraldJT/blob/main/Captura%20de%20pantalla%20(393).png)
### Cuando lo correcto sería crear interfaces más pequeñas y relacionarlas con las diferentes métodos.
* ![](https://github.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-GeraldJT/blob/main/Captura%20de%20pantalla%20(394).png)
Bibliografía
1. -https://www.adictosaltrabajo.com/2014/10/27/solid-4/
2. -https://tech.tribalyte.eu/blog-principios-solid-interface-segregation 