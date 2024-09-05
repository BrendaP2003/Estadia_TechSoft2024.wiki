# Patrones de diseño


## 1. Observer
### Descripción: El patrón Observer es un patrón de comportamiento que establece una relación uno a muchos entre objetos. Permite que un objeto (llamado sujeto) notifique a una serie de objetos dependientes (llamados observadores) sobre cualquier cambio en su estado.
Uso Común: Este patrón se usa frecuentemente en sistemas de eventos y notificaciones, donde varios componentes deben reaccionar ante cambios en un objeto central. Por ejemplo, en una aplicación de redes sociales, cuando un usuario publica una actualización, todos los seguidores de ese usuario (los observadores) deben ser notificados.
Ejemplo: En Twitter, si sigues a un usuario, te conviertes en un observador de ese usuario. Cada vez que el usuario publica un nuevo tweet, Twitter notifica a todos los seguidores con la actualización.
Componentes Principales:
Sujeto (Subject): Mantiene una lista de observadores y proporciona métodos para añadir y eliminar observadores. Notifica a los observadores de los cambios de estado.
Observador (Observer): Define una interfaz que recibe actualizaciones del sujeto. Cada observador puede reaccionar de manera diferente a las actualizaciones.





## 2. Strategy
### Descripción: El patrón Strategy es un patrón de comportamiento que permite definir una familia de algoritmos, encapsular cada uno de ellos en una clase separada y hacer que estos algoritmos sean intercambiables.
Uso Común: Este patrón se utiliza cuando se tiene una variedad de comportamientos que se pueden intercambiar en tiempo de ejecución. Es útil para evitar el uso de múltiples condicionales y permite que el algoritmo utilizado pueda ser cambiado sin modificar el cliente que lo usa.
Ejemplo: En una aplicación de compresión de archivos, podrías tener diferentes estrategias de compresión (como ZIP, RAR, o GZIP). Usando el patrón Strategy, puedes seleccionar la estrategia adecuada en tiempo de ejecución sin cambiar la lógica que utiliza la compresión.
Componentes Principales:
Contexto (Context): Mantiene una referencia a un objeto de tipo Strategy y puede cambiar el objeto Strategy en tiempo de ejecución.
Estrategia (Strategy): Define una interfaz común para todas las estrategias concretas.
Estrategias Concretas (Concrete Strategies): Implementaciones específicas de la interfaz de Strategy.
## 3. Decorator
### Descripción: El patrón Decorator es un patrón estructural que permite añadir nuevas funcionalidades a un objeto sin modificar su estructura. Esto se logra envolviendo el objeto original con un nuevo objeto que añade las funcionalidades adicionales.
Uso Común: Este patrón se usa cuando se quiere extender la funcionalidad de un objeto de manera flexible y dinámica. Es útil para añadir responsabilidades a objetos de manera incremental y sin necesidad de subclases.
Ejemplo: En un editor de texto, podrías tener un objeto base para un texto simple. Usando el patrón Decorator, podrías añadir funcionalidades como negrita, cursiva o subrayado al texto sin modificar la clase base del texto.
Componentes Principales:
Componente (Component): Define la interfaz para los objetos que pueden tener responsabilidades añadidas.
Componente Concreto (Concrete Component): Implementa la interfaz de Component.
Decorador (Decorator): Mantiene una referencia a un objeto de tipo Component y proporciona una interfaz igual.
Decoradores Concretos (Concrete Decorators): Añaden responsabilidades adicionales al componente.
## 4. Bridge
### Descripción: El patrón Bridge es un patrón estructural que divide una clase grande o un grupo de clases estrechamente relacionadas en dos jerarquías separadas: abstracción e implementación. Esto permite que ambas jerarquías evolucionen de manera independiente.
Uso Común: Este patrón se usa para evitar la proliferación de clases derivadas cuando se tienen múltiples variantes de abstracciones e implementaciones. Permite que una implementación pueda cambiar sin afectar a las abstracciones y viceversa.
Ejemplo: En una aplicación gráfica, podrías tener una jerarquía de clases para diferentes tipos de formas (círculo, cuadrado) y otra jerarquía para diferentes métodos de renderizado (ventana, consola). El patrón Bridge permitiría cambiar el tipo de forma o el método de renderizado sin afectar al otro.
Componentes Principales:
Abstracción (Abstraction): Define la interfaz y mantiene una referencia a un objeto de Implementación.
Refinamiento de Abstracción (Refined Abstraction): Extiende la interfaz definida en la Abstracción.
Implementación (Implementor): Define la interfaz para la implementación.
Implementación Concreta (Concrete Implementor): Implementa la interfaz de Implementor.
## 5. Composite
### Descripción: El patrón Composite es un patrón estructural que permite componer objetos en estructuras de árbol y tratar estas estructuras como si fueran objetos individuales. Es útil para trabajar con jerarquías de objetos donde se puede tratar a los objetos compuestos y los objetos individuales de manera uniforme.
Uso Común: Este patrón se utiliza en situaciones donde se necesita manejar objetos individuales y composiciones de objetos de manera uniforme. Es útil en sistemas que manejan estructuras jerárquicas, como sistemas de archivos o interfaces de usuario.
Ejemplo: En un sistema de gestión de archivos, puedes tener archivos y carpetas. Las carpetas pueden contener otros archivos o carpetas, creando una estructura en árbol. Usando el patrón Composite, puedes tratar a las carpetas y archivos de manera uniforme al operar sobre ellos, como al mostrar una vista de árbol de archivos.
Componentes Principales:
Componente (Component): Define la interfaz común para todos los objetos que pueden formar parte de una composición.
Hoja (Leaf): Representa los objetos finales que no pueden tener otros objetos como hijos.
Compuesto (Composite): Implementa la interfaz de Component y define el comportamiento para los objetos que pueden tener hijos.
# Antipatrones 
Los antipatrones son soluciones comúnmente aceptadas que, a pesar de ser ampliamente usadas, terminan causando más problemas que beneficios a largo plazo. A continuación, se detallan algunos antipatróns comunes en el desarrollo de software y en el diseño de sistemas:
## 1. God Object (Objeto Dios)
Descripción: Un "Objeto Dios" es un objeto que sabe demasiado y hace demasiado. En lugar de seguir el principio de responsabilidad única, este objeto asume muchas responsabilidades, lo que resulta en un código difícil de mantener y escalar.
Problemas:
Difícil de Mantener: Los cambios en el Objeto Dios pueden afectar a muchas otras partes del sistema.
Dificultad en las Pruebas: Probar un objeto con demasiadas responsabilidades es complicado.
Baja Flexibilidad: Hacer modificaciones o agregar nuevas funcionalidades puede ser complejo y arriesgado.
Solución: Dividir el Objeto Dios en varios objetos con responsabilidades específicas y bien definidas, siguiendo el principio de responsabilidad única.
## 2. Spaghetti Code
### Descripción: El código espagueti es aquel que está desorganizado y carece de una estructura clara, lo que hace que sea difícil de leer, entender y mantener.
Problemas:
Dificultad de Comprensión: El código desorganizado es difícil de seguir y entender.
Baja Mantenibilidad: Los cambios y correcciones pueden llevar a errores imprevistos y a un aumento en la complejidad.
Solución: Refactorizar el código para mejorar su estructura, aplicar principios de diseño como la modularidad y el uso de patrones de diseño adecuados.
## 3. Singleton Overuse (Uso Excesivo del Singleton)
### Descripción: El patrón Singleton asegura que una clase tenga solo una instancia y proporciona un punto de acceso global a ella. El uso excesivo de este patrón puede llevar a problemas de acoplamiento y dificultades en las pruebas.
Problemas:
Acoplamiento: Las clases que dependen de Singletons pueden volverse fuertemente acopladas.
Dificultades en Pruebas: Los Singletons pueden complicar la realización de pruebas unitarias, especialmente si mantienen estado global.
Solución: Usar Singletons con moderación y considerar alternativas como la inyección de dependencias para manejar la gestión de instancias.
## 4. Magic Numbers (Números Mágicos)
### Descripción: Los números mágicos son valores numéricos literales que aparecen en el código sin una explicación clara. Usarlos puede hacer que el código sea difícil de entender.
Problemas:
Falta de Claridad: El propósito de los números mágicos no está claro sin una explicación.
Difícil de Mantener: Cambiar un número mágico puede requerir modificaciones en varios lugares del código.
Solución: Definir constantes con nombres descriptivos para representar valores numéricos y mejorar la legibilidad del código.
## 5. Premature Optimization (Optimización Prematura)
### Descripción: La optimización prematura ocurre cuando se realiza una optimización en una parte del sistema antes de que sea necesario, basándose en suposiciones en lugar de datos reales.
Problemas:
Desperdicio de Recursos: Optimizar antes de que sea necesario puede desperdiciar tiempo y recursos.
Complejidad Innecesaria: La optimización temprana puede introducir complejidad innecesaria en el sistema.
Solución: Enfocarse primero en escribir un código funcional y claro, y luego identificar y optimizar las áreas que realmente necesitan mejora basándose en datos y métricas reales.

## Qué es una Página MPA 
### Una Página MPA (Multi-Page Application) es un tipo de aplicación web en la que cada acción o interacción del usuario genera una solicitud al servidor y produce una carga completa de una nueva página. En este modelo, cada página tiene su propio archivo HTML, y el servidor envía una nueva página completa en respuesta a cada solicitud.


Características Principales de una MPA:
* Múltiples Páginas: Cada vista o sección de la aplicación corresponde a una página HTML diferente.
* Navegación Completa: Al navegar entre páginas, se realiza una carga completa del documento HTML, lo que significa que el navegador recarga todo el contenido.
* SEO: Las MPAs suelen ser más fáciles de optimizar para motores de búsqueda (SEO), ya que cada página tiene su propia URL única y se puede indexar fácilmente.
* Recursos Pesados: Debido a que cada cambio de página implica la recarga de todo el contenido (HTML, CSS, JavaScript, imágenes, etc.), pueden ser menos eficientes en términos de rendimiento comparadas con las SPA (Single-Page Applications).
* Tradicional: Este enfoque es común en sitios web tradicionales, donde el contenido principal cambia por completo con cada acción del usuario.
## Ejemplo de MPA:
### Un típico sitio web de comercio electrónico es un ejemplo de MPA. Si estás navegando en la página de inicio y haces clic en una categoría de productos, el servidor enviará una nueva página con los productos de esa categoría. Luego, si seleccionas un producto, se cargará una página nueva con los detalles de ese producto.


## Qué es una pagina SPA
### Una Página SPA (Single-Page Application) es un tipo de aplicación web que carga una única página HTML y luego actualiza dinámicamente su contenido a medida que el usuario interactúa con la aplicación, sin requerir recargas completas de la página.

## Características Principales de una SPA:
* Carga Inicial Única: La aplicación carga un solo archivo HTML en la primera visita, junto con los archivos CSS y JavaScript necesarios. Después de esto, la navegación dentro de la aplicación se maneja mediante JavaScript.

* Actualización Dinámica: Cuando el usuario navega o realiza acciones dentro de la aplicación, solo ciertas partes de la página se actualizan en lugar de recargar todo el documento. Esto se logra utilizando tecnologías como AJAX o Fetch API.

* Experiencia de Usuario Fluida: Como no hay recargas completas de página, la experiencia del usuario es más rápida y suave, similar a la de una aplicación nativa de escritorio o móvil.

* Routing en el Lado del Cliente: La navegación entre diferentes "vistas" o secciones de la aplicación se maneja en el navegador mediante el enrutamiento del lado del cliente, donde el historial del navegador se gestiona para dar la sensación de cambiar de página sin una recarga real.

* SEO Desafiante: Las SPAs pueden ser más difíciles de optimizar para motores de búsqueda (SEO) porque, por defecto, no generan diferentes URLs para cada vista. Sin embargo, con técnicas como la renderización en el servidor (SSR) o el uso de metaetiquetas dinámicas, se puede mejorar el SEO.

## Diferencia de una pagina MPA y SPA
#### La principal diferencia entre una SPA (Single-Page Application) y una MPA (Multi-Page Application) es cómo manejan la navegación y la carga de contenido:

## SPA (Single-Page Application):

#### Carga una única página HTML al inicio, y luego actualiza dinámicamente el contenido sin recargar la página completa. Esto ofrece una experiencia de usuario más rápida y fluida, similar a una aplicación nativa.
## MPA (Multi-Page Application):

#### Cada vez que el usuario navega, se carga una nueva página completa desde el servidor, lo que implica recargar todo el contenido (HTML, CSS, JavaScript) para cada vista. Esto puede resultar en tiempos de carga más largos entre páginas.

## Refactorizacion de codigo
La refactorización siempre tiene el sencillo y claro propósito de mejorar el código. Con un código más efectivo, puede facilitarse la integración de nuevos elementos sin incurrir en errores nuevos. Además, cuanto más fácil les resulte a los programadores leer el código, más rápido se familiarizarán con él y podrán identificar y evitar los bugs de forma más eficiente. Otro objetivo de la refactorización es mejorar el análisis de errores y la necesidad de mantenimiento del software.

## Variables Primitivas
Las variables primitivas son los tipos de datos más básicos y fundamentales en muchos lenguajes de programación. Representan valores simples que no se dividen en componentes más pequeños, y generalmente se manejan de manera eficiente en términos de memoria y procesamiento.
### Tipos Comunes de Variables Primitivas:
*  int (Entero):
* Descripción: Almacena números enteros sin decimales.
* Ejemplo: int edad = 25; (Aquí, edad es una variable de tipo entero que almacena el valor 25).
* float y double (Números con punto flotante):
* Descripción: Almacenan números con decimales. float tiene menor precisión que double.
* E jemplo: float temperatura = 36.5f; (Aquí, temperatura es una variable de tipo float que almacena 36.5).
* Ejemplo con double: double pi = 3.14159; (Mayor precisión que float).
* char (Carácter):
* Descripción: Almacena un único carácter.
* Ejemplo: char inicial = 'M'; (Aquí, inicial es una variable de tipo char que almacena el carácter 'M').
* boolean (Booleano):
* Descripción: Almacena un valor de verdad, es decir, true (verdadero) o false (falso).
* Ejemplo: boolean esMayorDeEdad = true; (Aquí, esMayorDeEdad es una variable de tipo boolean que almacena el valor true).
* byte, short, long (Variantes de enteros):
* Descripción: Almacenan números enteros, pero con diferentes rangos de valores:
* byte: Ocupa 8 bits. Rango: -128 a 127.
* short: Ocupa 16 bits. Rango: -32,768 a 32,767.
* long: Ocupa 64 bits. Rango muy grande.
* Ejemplo con long: long distanciaEstrella = 123456789L; (El sufijo L indica que es un long).
### Características de las Variables Primitivas:
* Eficiencia: Son rápidas y ocupan menos memoria en comparación con estructuras más complejas.
* Inmutabilidad: Generalmente, los valores de las variables primitivas son inmutables, lo que significa que su valor se guarda directamente en la memoria.
* Manipulación directa: Al ser tipos de datos básicos, se pueden manipular directamente mediante operadores aritméticos y lógicos.
### Uso de Variables Primitivas:
Las variables primitivas se utilizan cuando se necesitan representar y manipular datos básicos como números, caracteres, y valores booleanos. Son esenciales para realizar operaciones simples en un programa y constituyen la base sobre la cual se construyen estructuras de datos más complejas.
### Objeto complejo
Objetos Complejos Un objeto complejo es una estructura de datos que puede contener múltiples tipos de datos, incluyendo variables primitivas y otros objetos. A diferencia de las variables primitivas que representan datos simples como números o caracteres, los objetos complejos agrupan varios datos relacionados y pueden tener comportamientos específicos a través de métodos (funciones).
### Ejemplo de un Objeto Complejo: Persona
Imaginemos que queremos representar la información de una persona, incluyendo su nombre, edad, dirección, y algunas acciones que puede realizar.
#### 1. Atributos de un Objeto Complejo:
nombre (String): El nombre de la persona.
edad (int): La edad de la persona.
direccion (Objeto): La dirección de la persona, que podría ser otro objeto complejo con atributos como calle, ciudad, y código postal.
telefono (String): El número de teléfono de la persona.
#### 2. Métodos de un Objeto Complejo:
saludar(): Un método que imprime un saludo.
cumplirAnios(): Un método que incrementa la edad de la persona en 1 año.
### Inmutabilidad y statelessness
#### Inmutabilidad y statelessness son dos conceptos importantes en el diseño de software que se relacionan con la gestión de estado y la eficiencia de los sistemas. Aunque ambos conceptos están relacionados, tienen enfoques y objetivos distintos.
### Inmutabilidad
#### Definición: La inmutabilidad se refiere a la característica de un objeto cuyo estado no puede cambiar una vez que ha sido creado. En otras palabras, los objetos inmutables no se pueden modificar después de su construcción. Si necesitas cambiar el estado, se crea un nuevo objeto con el nuevo estado.
### Ventajas de la Inmutabilidad:
* Seguridad de Hilo:
* Los objetos inmutables son naturalmente seguros para el uso en entornos concurrentes, ya que no hay riesgo de cambios inesperados en el estado de los objetos compartidos entre múltiples hilos.
* Facilidad de Depuración:
* La inmutabilidad puede simplificar la depuración, ya que no es necesario rastrear cómo y dónde un objeto puede haber sido modificado.
* Optimización:Los objetos inmutables pueden ser fácilmente compartidos y reutilizados, lo que puede mejorar la eficiencia de memoria y el rendimiento mediante técnicas como el interning.
## Statelessness (Sin Estado)
### Definición: Statelessness se refiere a la ausencia de estado persistente en un sistema o componente. Un sistema sin estado no almacena información sobre las solicitudes anteriores; cada solicitud se trata de manera independiente y no tiene conocimiento de solicitudes anteriores.
#### Ventajas del Statelessness:
* Escalabilidad:Al no tener que mantener el estado entre las solicitudes, los sistemas stateless son más fáciles de escalar horizontalmente. Los servidores pueden manejar solicitudes de manera independiente sin necesidad de coordinar el estado entre ellos.
* Simplicidad: La falta de estado simplifica el diseño y la implementación del sistema, ya que no es necesario gestionar el almacenamiento, recuperación o sincronización del estado.
* Resiliencia:Los sistemas sin estado son más resilientes a fallos. Si un servidor falla, otro puede asumir la carga sin necesidad de transferir el estado o realizar recuperación compleja.
## Ejemplo de Statelessness:
HTTP: El protocolo HTTP es un protocolo sin estado. Cada solicitud HTTP es independiente y no depende de ninguna solicitud anterior. Si necesitas mantener el estado (como en un carrito de compras), se utilizan mecanismos externos como cookies o almacenamiento en el servidor.
Comparación de Inmutabilidad y Statelessness:
Inmutabilidad: Se refiere a la capacidad de un objeto o dato para no cambiar una vez creado. Es un concepto a nivel de datos y objetos.
Statelessness: Se refiere a la capacidad de un sistema o servicio para operar sin mantener información entre interacciones. Es un concepto a nivel de arquitectura y diseño de sistemas.
## Markdown
Markdown es un lenguaje que permite escribir texto de manera fácil y ordenada, y luego convertirlo en formato HTML para usar en la web.
### ¿Qué es Markdown?
Markdown es como un formato de texto plano que usa símbolos especiales para dar formato al texto. Es fácil de escribir y leer antes de convertirlo en una página web.
### ¿Para qué se usa?
* Documentos y notas: Crear archivos README para proyectos de software o escribir notas.
* Blogs: Redactar publicaciones para blogs y sitios web.
* Wikis: Crear y organizar contenido en sistemas de gestión de conocimiento.
### ¿Cómo se usa Markdown?
Aquí tienes algunos ejemplos sencillos:
Encabezados:
# Encabezado 1 (más grande)
## Encabezado 2 (más pequeño)
Negritas y Cursivas:
**negrita** se convierte en negrita
*cursiva* se convierte en cursiva
Listas:
- Elemento de lista para una lista sin orden.
1. Primer elemento para una lista numerada.
Enlaces e Imágenes:
[Texto del enlace](http://ejemplo.com) para enlaces.
![Texto alternativo](http://url-de-la-imagen.com/imagen.jpg) para imágenes.
Código:
`código en línea` para resaltar código en una línea.
código para bloques de código.
### ¿Por qué usar Markdown?
* Simplicidad: Fácil de escribir y entender.
* Legibilidad: El texto es claro incluso sin conversión a HTML.
* Versatilidad: Se puede convertir fácilmente en HTML para usar en la web.

Un archivo README.md es un archivo de texto en formato Markdown utilizado comúnmente en proyectos de software para proporcionar información esencial y documentación. Aquí está una explicación simple:
###  ¿Qué es un archivo README.md?
* README: Es una abreviatura de "read me" (léeme en inglés). El archivo README.md contiene información importante que los usuarios deben conocer sobre el proyecto.
* .md: La extensión .md indica que el archivo está escrito en Markdown, un formato de texto que se puede convertir en HTML para presentaciones web.
### ¿Para qué se usa?
Documentación: Explicar el propósito del proyecto, cómo instalarlo, usarlo, y cómo contribuir.
Instrucciones: Proveer detalles sobre la configuración y uso del software.
Resumen: Dar una visión general rápida del proyecto a los desarrolladores y usuarios.
### ¿Qué puedes encontrar en un archivo README.md?
* Descripción del Proyecto: Explica qué hace el proyecto y por qué es útil.
* Instalación: Instrucciones sobre cómo instalar el software en tu sistema.
### Uso:
* Ejemplos de cómo usar el software o la aplicación.
* Contribución: Guías para quienes deseen colaborar con el proyecto.
* Licencia: Información sobre la licencia bajo la cual se distribuye el proyecto.



