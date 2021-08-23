**# Programación orientada a objetos**

La programación orientada a objetos es un modelo de programación informática que organiza el diseño de software en torno a datos u objetos, en lugar de funciones y lógica. Un objeto se puede definir como un campo de datos que tiene atributos y comportamiento únicos.
Los objetos serán las instancias de la clase, teniendo en cuenta que una clase es el molde de lo que serán los objetos. Por ejemplo si queremos crear un video juego de futbol, la clase seria el molde de cada jugador y los objetos , serian cada jugador creado con sus distintas habilidades e indumentarias.

Las clases nos permitirán crear tantos objetos como queramos, en nuestro ejemplo tantos jugadores como se necesiten para conformar los equipos.
 La clase,  contendrá atributos y métodos.
Los atributos serán todas las propiedades que correspondan al jugador ( color de camiseta, color de pantalones, velocidades, etc) y los métodos serán todas las acciones que deberán hacer esos jugadores(correr, saltar, trotar, patear la pelota, etc)
La programación orientada a objetos se centra en los objetos que los desarrolladores quieren manipular en lugar de enfocarse en la lógica necesaria para manipularlos. Este enfoque de programación es adecuado para programas que son grandes, complejos y se actualizan o mantienen activamente.
La organización de un programa orientado a objetos también hace que el método sea beneficioso para el desarrollo colaborativo, donde los proyectos se dividen en grupos.

El primer paso en POO es recopilar todos los objetos que un programador desea manipular e identificar cómo se relacionan entre sí, un ejercicio que a menudo se conoce como modelado de datos.
Una vez que se conoce un objeto, se etiqueta con una clase de objetos que define el tipo de datos que contiene y cualquier secuencia lógica que pueda manipularlo. Cada secuencia lógica distinta se conoce como método. Los objetos pueden comunicarse con interfaces bien definidas llamadas mensajes.

## Pilares principales de POO:

La programación orientada a objetos se basa en los siguientes principios:

•	Encapsulación. La implementación y el estado de cada objeto se mantienen de forma privada dentro de un límite definido o clase. En nuestro 
        ejemplo podríamos querer ocultar a qué velocidad corren nuestros jugadores.
        Otros objetos no tienen acceso a esta clase o la autoridad para realizar cambios, pero pueden llamar a una lista de funciones o métodos 
        públicos. Esta característica de ocultación de datos proporciona una mayor seguridad al programa y evita la corrupción de datos no 
        intencionada.

•	Abstracción. Los objetos solo revelan mecanismos internos que son relevantes para el uso de otros objetos, ocultando cualquier código de 
        implementación innecesario. Este concepto ayuda a los desarrolladores a realizar cambios y adiciones más fácilmente a lo largo del tiempo.

•	Herencia. Se pueden asignar relaciones y subclases entre objetos, lo que permite a los desarrolladores reutilizar una lógica común sin 
        dejar de mantener una jerarquía única. Esta propiedad de POO obliga a un análisis de datos más completo, reduce el tiempo de desarrollo y 
        asegura un mayor nivel de precisión.
        En nuestro ejemplo de la clase jugadores, necesitaríamos la subclase, arbitro y la subclase arquero que tendrán características muy 
        similares.

•	Polimorfismo. 
        Los objetos pueden adoptar más de una forma según el contexto. El programa determinará qué significado o uso es necesario para cada 
        ejecución de ese objeto, reduciendo la necesidad de duplicar código.
        Polimorfismo significa muchas formas ,en nuestro ejemplo el entrenador podría indicarle un mensaje a cada jugador y cada uno de los 
        jugadores , ira al cancha a ejecutar lo que interpreto de ese mensaje.
.
[Programacion orientada a objetos](Vjencina/CursoDeJava/ProgramacionOrientadaAObjetos)
