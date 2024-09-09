# Principio DRY
Por sus siglas DRY significa Don’t Repeat Yourself, en español “No te repitas” llama a aplicar la práctica de no repetir el mismo código en el sistema. Básicamente una pieza de código en el sistema tiene que ser única, no ambigua, tener un objetivo único y no puede repetirse. 

## Ventajas

* Mejora la mantenibilidad: Esta es la principal ventaja de aplicar este principio, nos permitirá que cuando tengamos que realizar cambios en el código o refactorización, los ajustes los tengamos que realizar en un solo lugar. Adicionalmente corregir un bug será una tarea más sencilla ya que solo tendremos ese defecto solo en ese segmento de código y no duplicado en cada lugar donde se encuentra esa pieza de código.
* Permite crear un código más legible y fácil de entender para todo el equipo.
* Otra ventaja importante es la reusabilidad, esta es inherente a la aplicación de esta práctica, al fusionar varios bloques de código en una solo, con un objetivo definido, podremos reusarlo en el ámbito de la aplicación cada vez que lo necesitemos.
* Mejora el testeo del software (unitario, integración) al no tener duplicados. 
* Mayor velocidad en el desarrollo como consecuencia de la reusabilidad.
# Principio KISS
KISS es un principio aplicado al desarrollo de software y a otros ámbitos. Significa «Keep It Simple, Stupid», en español “Mantenlo simple y estúpido”, y nos quiere decir que las cosas sencillas funcionan mejor, a nivel de código, que lo mantengamos simple.

El principio KISS aplicado al desarrollo de software en particular implica que nuestra solución tanto en diseño como en implementación debe ser sencilla, no excederse en sobre-diseño o sobre-arquitectura cuando no sea necesario. Evitar el nivel de complejidad de la solución cuando no sea estrictamente necesario.

## Ventajas:

* Mejora la legibilidad y comprensión del sistema.
* Facilita el mantenimiento y probablemente disminuya la deuda técnica.
* Podrás centrarte en resolver otros problemas.
* Produce código de mayor calidad.

## ¿Cómo aplicar KISS?

La clave para aplicar este principio, radica en la capacidad nuestra para poder descomponer un problema hasta sus elementos más indivisibles, y desde esa base poder aplicar esta práctica sin perder de vista claramente su objetivo como sistema.

## Algunas sugerencias son: 

Divide el problema en muchos pequeños problemas. Cada problema debe poder resolverse en una o muy pocas clases.
Mantener los métodos pequeños, donde cada método nunca debe tener más de 30-40 líneas. Cada método sólo debería resolver un pequeño problema, no muchos casos de uso.
Si tiene muchas condiciones en su método, dividirlas en métodos más pequeños.
Los dos puntos anteriores deben mantenerse tan simple como sea posible mientras codifica