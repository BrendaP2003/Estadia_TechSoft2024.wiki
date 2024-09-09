# 1- ¿Qué es un ORM?

Un ORM (Object Relational Mapping o Mapeo Objeto-Relacional en castellano) es una herramienta que nos permite mapear, o lo que es lo mismo, convertir los objetos de tu aplicación a un formato adecuado para ser almacenados en cualquier base de datos, creándo para ello una base de datos virtual donde los datos disponibles en nuestra aplicación quedan vinculados con la base de datos final. 

Lo que hace un ORM es mapear las bases de datos a objetos (por eso su nombre) y estos objetos tendrán métodos para interactuar con ellos y hacer el CRUD sin comunicarte directamente a la base de datos.

Lo que podemos obtener de la definición anterior, es que además de convertir, los ORM nos ayudan a eliminar todo el lenguaje tedioso de sentencias SQL necesario para realizar las acciones CRUD (Create, Read, Update, Delete) en nuestro código, ya que es el propio ORM quien se encarga de ello. 
 
Aquí un sencillo ejemplo sin entrar a profundizar, basado en el lenguaje C#, para la persistencia de datos: 

Como podemos ver, el código queda mucho más comprensible e integrado en el global de la aplicación. Pero el punto más importante es que gracias a usar un ORM no tenemos que preocuparnos de actualizar una tabla en nuestra base de datos o incluso de cambiar el motor de la misma, ya que será el propio ORM el que se encargará de hacer el mapeo pertinente. En cambio, si no utilizáramos un ORM, tendríamos que actualizar nuestros métodos de creación y actualización con los cambios en nuestras tablas, y habría que revisar la sintaxis general de todas las sentencias si decidimos cambiar de base de datos.

## 2 - Qué es un micro ORM?
“Micro ORM” viene de las siglas “object relational mapper”, esto quiere decir que un ORM es el responsable de mapear de la base de datos a nuestros objetos en C#.
 un micro ORM se centra únicamente en el trabajo de hacer el mapeo entre la base de datos y los objetos. 
##  Micro ORM
Un Micro ORM es una versión más ligera y simplificada de un ORM tradicional. Su objetivo es ser más eficiente y rápido, con menos características y menor sobrecarga que los ORM completos. Los micro ORM no ofrecen la misma cantidad de funcionalidades como manejo de relaciones, migraciones automáticas o validaciones de datos, pero son ideales para proyectos donde la eficiencia es crítica y las operaciones son sencillas.

## Ventajas:

Mayor rendimiento debido a su simplicidad.
Menor sobrecarga en comparación con los ORM completos.
Más control sobre las consultas SQL.
## Desventajas:

Menos características y automatización.
Requiere que el desarrollador escriba más código para operaciones complejas.

# 3. Entity Framework (EF)
Entity Framework (EF) es un ORM completo desarrollado por Microsoft para .NET. Es uno de los ORM más populares en el ecosistema de .NET, permitiendo a los desarrolladores trabajar con bases de datos usando objetos de clase C# en lugar de consultas SQL.

## Características:

Code First: Genera la base de datos a partir de las clases del modelo.
Database First: Genera clases a partir de una base de datos existente.
Soporte de LINQ: Permite escribir consultas usando LINQ en lugar de SQL.
Soporte para migraciones automáticas de bases de datos.
Manejo de relaciones entre entidades.
### Ventajas:

* Facilidad de uso, especialmente para proyectos grandes.
* Soporta operaciones complejas de bases de datos.
* Reduce la cantidad de SQL que el desarrollador necesita escribir.
### Desventajas:

* Puede ser más lento que otras alternativas debido a la sobrecarga que introduce.
* Genera consultas SQL que no siempre son las más eficientes.

# 4. Dapper
Dapper es un Micro ORM para .NET, desarrollado por Stack Overflow. Dapper es conocido por ser extremadamente rápido y eficiente, ya que realiza el mapeo entre clases de C# y los resultados de las consultas SQL, pero sin la sobrecarga de un ORM completo como Entity Framework.

## Características:

Muy eficiente y rápido.
* Fácil de usar, proporcionando un mapeo directo entre los resultados de SQL y los objetos.
* Soporte para consultas personalizadas y operaciones SQL complejas.
* Ligero y fácil de integrar en proyectos ya existentes.
### Ventajas:

* Muy eficiente en cuanto a rendimiento.
* Mayor control sobre las consultas SQL.
* Compatible con cualquier consulta SQL, proporcionando flexibilidad.
### Desventajas:

Menos automatización que un ORM completo.
No maneja automáticamente las relaciones entre tablas.
No ofrece características como migraciones automáticas o validación de datos.
# 1 - Qué es el Patrón Repositorio?
El patrón de repositorio es una abstracción de la capa de datos. En esencia, un repositorio es como una caja negra que puede recibir y enviar datos de y a tu base de datos. Lo bueno del  patrón repositorio es que, desde la perspectiva del resto de tu código, no importa qué tipo de base de datos estés utilizando o cómo esté implementada. O en otras palabras, estamos abstrayendo la implementación.

 

Digamos que tienes una aplicación con una base de datos MySQL. Tu aplicación necesita recuperar y guardar datos en esta base de datos. En lugar de dispersar consultas SQL en todo tu código, puedes encapsular todas estas operaciones en un repositorio. Así, si en un futuro quieres cambiar de base de datos, el proceso es mucho más sencillo. 

 

## 2 - Por qué es útil el Patrón Repositorio?
Un beneficio obvio del patrón de repositorio es que hace que tu código sea mucho más limpio y más fácil de mantener. 
Pero también tiene otras ventajas. Por ejemplo, si en algún momento en el futuro decides cambiar a una base de datos diferente, sólo necesitarás actualizar tus repositorios, no todo tu código. (Aunque en verdad nunca nadie cambia la base de datos).
Además, el patrón repositorio hace que tu código sea mucho más fácil de probar. Puedes usar un 'mock' de tu repositorio en los test unitarios, que simula el comportamiento de tu base de datos. Esto te permite probar tu lógica de negocio sin tener que preocuparte de configurar una base de datos de prueba.
## Beneficios:
* Abstracción: Desacopla la lógica de negocio del acceso a datos.
* Reutilización: Facilita el uso de código en varias partes de la aplicación.
* Pruebas: Hace más fácil realizar pruebas unitarias.

## Ejemplo simple:

public interface IRepositorio<T> {
    IEnumerable<T> GetAll();
    T GetById(int id);
    void Add(T entity);
    void Update(T entity);
    void Delete(int id);
}
## Desventajas:
* Puede ser innecesario en proyectos pequeños o con ORMs avanzados que ya abstraen el acceso a datos.

# Patrón Fábrica

El Patrón Fábrica es un patrón de diseño creacional que proporciona una interfaz para crear objetos en una clase base, pero permite a las subclases modificar el tipo de objeto que se va a crear. Este patrón se utiliza cuando el proceso de creación de un objeto es complejo o requiere variabilidad, evitando que el código cliente conozca los detalles exactos de cómo se crea un objeto.

## Características clave:
* Encapsulamiento de la lógica de creación: Separamos la creación de objetos del código que los usa.
* Simplicidad para el código cliente: El cliente no necesita saber qué clase específica instanciar.
* Flexibilidad: Permite crear diferentes tipos de objetos sin modificar el código que los solicita.
# Ejemplo básico en C#:

// Clase base

public abstract class Producto {
    public abstract string ObtenerNombre();
}

// Subclase concreta

public class ProductoConcreto : Producto {
    public override string ObtenerNombre() => "Soy un Producto Concreto";
}

// Fábrica

public class Fabrica {
    public Producto CrearProducto() {
        return new ProductoConcreto();
    }
}

// Uso

Fabrica fabrica = new Fabrica();
Producto producto = fabrica.CrearProducto();
Console.WriteLine(producto.ObtenerNombre());

## Beneficios:
* Desacoplamiento: El código que usa el objeto no necesita saber qué clase específica instanciar.
* Mantenibilidad: Cambios en el proceso de creación no afectan al código cliente.
## Desventajas:
* Complejidad: Puede añadir sobrecarga innecesaria en casos simples donde una instanciación directa sería suficiente.
El Patrón Fábrica es ideal cuando necesitas flexibilidad en la creación de objetos sin acoplar tu código a clases concretas.
# SQLite 
SQLite es un sistema de gestión de bases de datos relacional, ligero y autocontenido, ideal para aplicaciones que no requieren un servidor dedicado de bases de datos. Es ampliamente utilizado debido a su simplicidad, portabilidad y eficiencia.

## Características principales de SQLite:
* Autocontenido: Toda la base de datos se guarda en un único archivo de disco.
* Servidor embebido: No requiere instalar ni configurar un servidor de bases de datos.
* Ligero: Ocupa poco espacio y tiene bajos requisitos de recursos.
* Transacciones ACID: Garantiza consistencia y seguridad en las operaciones con transacciones atómicas, consistentes, aisladas y duraderas.
* Soporte de SQL estándar: Utiliza un subconjunto del lenguaje SQL estándar para consultas y manipulación de datos.
## Usos comunes:
* Aplicaciones móviles (Android, iOS): SQLite es la base de datos predeterminada en muchas aplicaciones móviles.
* Aplicaciones de escritorio: Ideal para almacenar datos localmente en aplicaciones como navegadores web, editores de texto, etc.
* Prototipos y pruebas rápidas de bases de datos, por su simplicidad de configuración.
## Ventajas:
* Fácil de usar: No requiere configuración, ideal para pequeños proyectos.
* Portátil: La base de datos es transportable en un solo archivo.
* Rendimiento eficiente: Muy rápido para operaciones de bajo a mediano volumen de datos.
* Multiplataforma: Funciona en diferentes sistemas operativos sin cambios.
## Desventajas:
* Limitada en concurrencia: No es adecuada para aplicaciones con muchos usuarios simultáneos.
* Escalabilidad limitada: No soporta grandes volúmenes de datos como otros sistemas de bases de datos (e.g., MySQL, SQL Server).
* Sin características avanzadas: Carece de algunas funcionalidades que se encuentran en bases de datos más robustas (replicación, manejo avanzado de permisos, etc.).

# SQL Server 
SQL Server es un sistema de gestión de bases de datos relacional (RDBMS) desarrollado por Microsoft, diseñado para aplicaciones empresariales de gran escala que requieren alta concurrencia, seguridad avanzada y capacidades de gestión robustas.

## Características principales de SQL Server:
* Servidor centralizado: Requiere la instalación de un servidor que actúa como intermediario para gestionar las conexiones a la base de datos.
* Escalabilidad: Soporta grandes volúmenes de datos y un alto número de usuarios concurrentes.
* Transacciones ACID: Garantiza la consistencia y seguridad de los datos mediante el uso de transacciones atómicas, consistentes, aisladas y duraderas.
* Consultas SQL avanzadas: Permite la creación de consultas complejas, así como el uso de procedimientos almacenados, triggers, vistas y funciones.
* Seguridad avanzada: Ofrece autenticación de usuarios, permisos detallados, encriptación de datos y auditoría de seguridad.
## Usos comunes:
* Aplicaciones empresariales: Sistemas ERP, CRM y aplicaciones críticas que requieren manejo de grandes cantidades de datos y alta concurrencia.
* Sistemas de comercio electrónico: Donde se necesita fiabilidad, escalabilidad y operaciones complejas con transacciones.
* Análisis de datos y BI (Business Intelligence): SQL Server tiene soporte para análisis de datos mediante herramientas como SQL Server Analysis Services (SSAS).
## Ventajas:
* Alto rendimiento y escalabilidad: Capaz de gestionar grandes bases de datos y múltiples transacciones simultáneas.
* Características avanzadas: Incluye soporte para replicación, particionamiento, backups automáticos y alta disponibilidad (AlwaysOn).
* Integración con herramientas de Microsoft: Funciona de manera óptima con aplicaciones como Microsoft Power BI, Visual Studio y Azure.
* Soporte para múltiples tipos de datos: Maneja datos estructurados, semiestructurados (JSON, XML) y grandes volúmenes de datos no relacionales.
## Desventajas:
* Requiere más recursos: Necesita un servidor dedicado, lo que implica más memoria, CPU y almacenamiento.
* Costos: Las versiones empresariales pueden ser costosas, especialmente en comparación con otras opciones de bases de datos de código abierto.
* Complejidad: La configuración, gestión y mantenimiento pueden ser más complicados que en sistemas más simples como SQLite.
