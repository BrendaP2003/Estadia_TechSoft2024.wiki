# Factory Method 
El Factory Method es otro patrón creacional, pero a diferencia del patrón Factory normal (fábrica simple), en el Factory Method se delega la responsabilidad de creación a subclases. Es decir, el Factory Method permite que las clases herederas decidan qué objeto concreto instanciar. Esto proporciona mayor flexibilidad y extensión, porque en lugar de tener una fábrica central que gestiona todo, cada subclase puede manejar sus propias creaciones.

## Propósito del Factory Method
El objetivo del patrón Factory Method es permitir que las clases deleguen la creación de objetos a subclases, lo que te permite agregar nuevos tipos de objetos sin modificar las clases que ya existen. Esto favorece el principio de abierto/cerrado (Open/Closed Principle), ya que puedes añadir nuevas implementaciones sin tocar las clases existentes.

## Estructura
El patrón generalmente tiene:

* Producto (Product): Es una interfaz o clase abstracta que define el tipo de objetos que la fábrica creará.
* Creador (Creator): Una clase abstracta que declara el método de fábrica (FactoryMethod) que las subclases deben implementar.
* Producto Concreto (ConcreteProduct): Las clases que implementan la interfaz Producto.
* Creador Concreto (ConcreteCreator): Subclases del Creador, que implementan el Factory Method para instanciar los productos concretos.

# El patrón Singleton 

 El patrón Singleton es un patrón de diseño creacional que asegura que una clase solo tenga una única instancia y proporciona un punto de acceso global a esa instancia. Este patrón es útil en situaciones donde solo debe existir un único objeto de una clase, por ejemplo, un logger, un gestor de conexiones de base de datos, o un gestor de configuración global en una aplicación.

## ¿Cuándo usar el patrón Singleton?
Cuando necesitas que exista solo una instancia de una clase en todo el ciclo de vida de la aplicación.
Cuando la instancia debe ser accesible globalmente en el sistema.
Cuando quieres controlar estrictamente el acceso y la creación de un objeto (por ejemplo, para gestionar recursos compartidos).
## Características del Singleton
* Unicidad: Asegura que una clase solo pueda tener una instancia.
* Acceso global: La instancia es accesible de manera global a través de un punto de acceso público (generalmente un método estático).
* Control de instancias: Evita la creación adicional de instancias innecesarias.
## Componentes clave
* Instancia única: Una referencia privada y estática de la clase en sí misma.
* Constructor privado: Para evitar que el objeto sea creado directamente desde fuera de la clase.
* Método estático público: Proporciona acceso a la instancia única y controla su creación.