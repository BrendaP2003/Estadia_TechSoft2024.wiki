# TechSoft Investigación 

## Principios de la Programación Orientada a Objetos

### Abstracción: 
#### Este principio consiste en simplificar la complejidad del mundo real modelando solo los aspectos relevantes para un propósito particular, mientras se ocultan los detalles innecesarios. La abstracción permite a los desarrolladores concentrarse en lo que es importante para la aplicación, sin necesidad de entender cada detalle del comportamiento o estado interno de los objetos. Esto reduce la complejidad y mejora la comprensibilidad del código.

 ### Encapsulamiento: 
#### El encapsulamiento es el principio que permite proteger los datos y ocultar la información interna de un objeto, de manera que solo se pueda acceder a ellos a través de métodos públicos y seguros.

#### Los datos y métodos privados de un objeto no están disponibles para otros objetos, lo que garantiza la integridad de la información y evita que sea alterada o corrompida accidental o intencionalmente.

#### Cada objeto es responsable de su propia información y de su propio estado, la única forma de que la información se pueda modificar, es mediante los mismos métodos del objeto. por lo tanto, los atributos internos de un objeto deberían ser inaccesibles desde fuera, pudiéndolos modificar solo llamando a las funciones correspondientes.

#### Con esto conseguimos mantener a salvo el estado de usos indebidos que puedan ocasionar resultados inesperados.

### Implementación:

#### Para lograr la encapsulación, se utilizan modificadores de acceso como private, protected y public:
* Private: Los miembros private de una clase solo son accesibles dentro de la misma clase. No pueden ser accedidos ni modificados directamente desde fuera de la clase.
* Protected: Los miembros protected son accesibles dentro de la misma clase y por las clases derivadas (subclases).
* Public: Los miembros public son accesibles desde cualquier parte del programa.

### Polimorfismo:
#### El polimorfismo permite que un objeto tome muchas formas. En el contexto de la POO, se refiere a la capacidad de objetos de diferentes clases de responder a un mismo mensaje de manera única. Esto facilita la flexibilidad y la adaptabilidad del código. Este pilar apunta a cambiar el comportamiento de un objeto por sobrecarga o por sobrescritura de métodos.

### Herencia: 
####La herencia es el principio que permite crear nuevas clases a partir de clases existentes, reutilizando el código y los comportamientos de sus ancestros. La nueva clase se conoce como subclase o derivada, mientras que la clase original se llama superclase o base.

#### La herencia permite crear objetos especializados a partir de objetos más generales, y añadir o modificar sus propiedades y comportamientos de manera independiente. Además, reduce la duplicación de código y aumenta la eficiencia y la legibilidad del programa.

## Principios Solid

### SRP: Cada clase tiene una única responsabilidad.
* OCP: Las clases deben ser extensibles sin necesidad de modificar el código existente.
* LSP: Las subclases deben ser intercambiables con sus superclases.
* ISP: Las interfaces deben ser específicas para evitar la implementación de métodos no utilizados.
* DIP: Los módulos deben depender de abstracciones en lugar de implementaciones concretas.


### 1. S: Responsabilidad única
#### Una clase debe tener una única responsabilidad, es decir, una única función, y por ende, dicha clase debe tener solo una razón para modificarse.

#### Supongamos que tenemos una clase Superheroe, como sabes, los superhéroes tienen habilidades y características muy diferentes, así que podríamos pensar en una clase de este tipo:

#### En la que agregamos métodos como volar, que es una habilidad que tienen casi todos los superhéroes (pero no todos), luego trepar paredes que solo lo tiene spiderman, luego lanzar fuego y así. Esta clase está haciendo demasiadas cosas y tiene demasiadas razones para cambiar, lo que va a originar problemas cuando el código crezca.

#### La manera de resolver este problema es que la clase superhéroe tenga una sola función, por ejemplo, realizar superhabilidades, y que las habilidades individuales sean delegadas a otras clases.

### O: Abierto / Cerrado


#### Este principio está muy relacionado con el anterior porque dice que una clase debe estar cerrada para su modificación y abierta para su extensión. Es decir, que si quieres agregar nuevas funcionalidades a la clase no deberías cambiar el código (porque podrías romper cosas) sino extender esas funcionalidades desde afuera.

#### Ejemplo: Si tu clase Calculadora necesita una nueva operación, como multiplicación, crea una nueva clase Multiplicacion que extienda la funcionalidad sin modificar la clase Calculadora.

### L: Sustitución de Liskov

#### El LSP se centra en la relación entre las clases derivadas y sus clases base. Establece que los objetos de las clases derivadas deben poder ser sustituidos por objetos de las clases base sin afectar a la integridad del programa.
Al aplicar el LSP, garantizamos que la herencia se utiliza correctamente y que las extensiones de clases no rompen el contrato establecido por las clases base.
Según Robert C. Martin incumplir el Liskov Substitution Principle (LSP) implica violar también el principio número 2, el de Abierto/Cerrado.
#### Ejemplo: Tienes una clase Ave con un método volar(). Luego creas una subclase Pingüino que hereda de Ave, pero los pingüinos no vuelan.
Problema: Si intentas usar un Pingüino donde se espera un Ave, el método volar() fallará.
Solución: Reorganiza tu diseño, quizá creando una interfaz Volador que solo implementen las aves que realmente vuelan.

### I: Segregación de interfaces
#### El ISP se enfoca en la creación de interfaces específicas para los clientes, en lugar de una única interfaz grande que contenga métodos no utilizados por todos los clientes.
Esto evita que las clases implementen métodos innecesarios y, en su lugar, define interfaces más pequeñas y cohesivas que se ajusten a las necesidades de cada cliente.
El ISP promueve la modularidad y la flexibilidad, lo que facilita la adaptación del software a diferentes contextos sin la carga de funcionalidades innecesarias.
### Ejemplo:
#### Imagina una interfaz Trabajador con métodos como trabajar(), descansar(), y viajar(). Un empleado remoto tendría que implementar el método viajar() aunque no lo necesite.
Solución: Divide en interfaces más pequeñas como ITrabajador (con trabajar() y descansar()) y IViajero (con viajar()), para que cada clase implemente solo lo que necesita.

### D: Inversión de dependencias
#### El DIP invierte la relación tradicional entre componentes de software de alto y bajo nivel. En lugar de que los módulos de alto nivel dependan de los de bajo nivel, ambos deben depender de abstracciones.
Esto se logra a través de interfaces o clases abstractas. Al seguir el DIP, se promueve la flexibilidad y la facilidad de sustitución de componentes, lo que hace que el sistema sea más resistente a los cambios y más fácil de probar.
El objetivo de este principio consiste en reducir las dependencias entre los módulos del código, es decir, alcanzar un bajo acoplamiento de las clases.
### Ejemplo:
#### Un ControladorDeLuz que controla una Lampara depende directamente de esa clase concreta. Si cambias la Lampara por otro tipo de luz, tendrás que modificar el controlador.
Solución: Crea una interfaz IDispositivoDeIluminacion que defina el comportamiento de cualquier luz. El ControladorDeLuz dependerá de IDispositivoDeIluminacion, y ahora puedes cambiar la implementación concreta de la luz sin modificar el controlador.


