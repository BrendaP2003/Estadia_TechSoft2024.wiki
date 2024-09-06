## NuGet

NuGet es un administrador de paquetes diseñado para la plataforma .NET, utilizado para compartir y distribuir bibliotecas o herramientas de software entre proyectos. Funciona de manera similar a otros administradores de paquetes, como npm para JavaScript o pip para Python.

Conceptos clave de NuGet:
Paquetes NuGet: Son archivos .nupkg que contienen ensamblados compilados (archivos .dll), junto con archivos adicionales como documentación, recursos y un manifiesto que describe el contenido del paquete (metadatos como nombre, versión, dependencias, etc.).

Repositorio de paquetes: NuGet.org es el repositorio público más grande para compartir estos paquetes, aunque es posible usar otros repositorios privados o locales.

Dependencias: Los desarrolladores pueden definir dependencias entre paquetes, lo que facilita la gestión automática de bibliotecas requeridas por tu proyecto.

¿Cómo funciona NuGet?
Publicación: Los desarrolladores crean y publican paquetes NuGet que otros pueden utilizar. Estos paquetes pueden contener bibliotecas de código reutilizable, herramientas o cualquier recurso relacionado.

Consumo: Para los consumidores, es fácil agregar un paquete NuGet a un proyecto .NET. Esto descarga e instala automáticamente las dependencias y facilita la integración del código.

## Expresión lambda

Una expresión lambda es una función anónima que puede contener expresiones o sentencias, y se utiliza comúnmente en lenguajes como C# para simplificar la escritura de código. Se introdujo en .NET Framework 3.5 como parte de las características avanzadas de LINQ (Language-Integrated Query).

## Características de las expresiones lambda en C#:
Función anónima: No tiene nombre y puede usarse en el lugar donde se necesita una función, sin necesidad de declararla previamente.

## Sintaxis:

(parametros) => expresion

## Ejemplo básico:

Func<int, int> cuadrado = x => x * x;
Console.WriteLine(cuadrado(5));  // Output: 25
## Componentes:

* Parámetros: Entre paréntesis, se especifican los parámetros de entrada. Pueden estar tipados o ser inferidos.
* Operador lambda =>: Este separa los parámetros de la expresión o bloque de código.
* Cuerpo: Puede ser una expresión única o un bloque de código con múltiples sentencias.


## Tipos de Colecciones en C#
En C#, hay varias clases predefinidas que representan diferentes tipos de colecciones. Algunas de las colecciones más comunes son:

* Listas (List<T>): Una lista es una colección ordenada de elementos que permite duplicados y proporciona acceso rápido a los elementos por su índice.
* Diccionarios (Dictionary<TKey, TValue>): Un diccionario es una colección de pares clave-valor en la que cada elemento se accede mediante una clave única.
* Conjuntos (HashSet<T>): Un conjunto es una colección que no permite duplicados y proporciona operaciones eficientes de inserción, eliminación y búsqueda.
* Colas (Queue<T>): Una cola es una colección que sigue el principio FIFO (First In, First Out), donde el primer elemento agregado es el primero en ser eliminado.
* Pilas (Stack<T>): Una pila es una colección que sigue el principio LIFO (Last In, First Out), donde el último elemento agregado es el primero en ser eliminado.