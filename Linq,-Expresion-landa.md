# **1. Expresión Lambda:**
Una expresión lambda es una forma concisa de definir funciones anónimas que pueden ser utilizadas en lugares donde normalmente se espera un delegado o una función.

## Ejemplo básico de lambda:

Func<int, int> cuadrado = x => x * x;
Console.WriteLine(cuadrado(5)); // Output: 25

En ASP.NET Core, se suelen utilizar lambdas para definir rutas en MapGet, MapPost, etc.:

app.MapGet("/saludo", () => "Hola Mundo");

# **2. LINQ (Language Integrated Query):**
LINQ es un lenguaje que permite hacer consultas sobre colecciones, bases de datos, etc., de manera sencilla y expresiva. Combina expresiones lambda para realizar operaciones como Select, Where, GroupBy, OrderBy, etc.

## Ejemplo de LINQ con expresiones lambda:


var numeros = new List<int> { 1, 2, 3, 4, 5 };
var numerosPares = numeros.Where(x => x % 2 == 0).ToList(); // { 2, 4 }

# **3. Métodos de Extensión:**
Los métodos de extensión te permiten añadir métodos a tipos existentes sin modificarlos directamente. Son muy útiles para reutilizar lógica en clases como DTOs, servicios, etc.

Se definen como métodos estáticos en una clase estática, y el primer parámetro lleva la palabra clave this para indicar el tipo que extienden.

## Ejemplo de un método de extensión:

public static class StringExtensions
{
    public static string PrimeraLetraMayuscula(this string input)
    {
        if (string.IsNullOrEmpty(input)) return input;
        return char.ToUpper(input[0]) + input.Substring(1);
    }
}
## Uso:


string nombre = "juan";
string nombreConMayuscula = nombre.PrimeraLetraMayuscula(); // "Juan"

# **4. DTO (Data Transfer Object):**

Un DTO es un objeto que se utiliza para transferir datos entre distintas capas de la aplicación. Los DTO suelen mapearse a entidades de base de datos o viceversa.

## Ejemplo de DTO:

public class AlumnoDTO
{
    public string Nombre { get; set; }
    public string Apellido { get; set; }
    public string Email { get; set; }
}
# Scopes:
En Programación Orientada a Objetos (POO), el concepto de scope o ámbito se refiere a la región del código en la que una variable, función, objeto o clase es accesible y visible. El scope determina qué partes del código pueden interactuar con ciertos elementos. Existen varios tipos de scopes comunes en POO:
 
 
## Scope local:
 
Las variables o funciones definidas dentro de un bloque de código (como un método, un bucle, o una estructura condicional) solo son accesibles dentro de ese bloque. Fuera de ese bloque, esas variables no existen.
 
 
**Ejemplo:** variables dentro de un método de una clase._
 
 
class Ejemplo {
 
 
    public void Metodo() {
 
 
        int x = 10; // x solo es accesible dentro de este método
 
 
    }
 
}
 
 
## Scope de instancia (o de objeto):
 
Variables y métodos que pertenecen a una instancia específica de una clase, también conocidos como miembros de instancia. Son accesibles siempre que la instancia del objeto exista y se pueda referenciar.
 
 
**Ejemplo:** campos o propiedades de un objeto._
 
 
class Persona {
 
 
    public string nombre; // Es un miembro de instancia
 
 
    
    public void Saludar() {
 
 
        Console.WriteLine("Hola, " + nombre);
 
 
    }
 
}
 
 
## **Scope de clase (o estático): **
 
Los miembros estáticos son compartidos por todas las instancias de una clase y pertenecen a la clase en sí misma. Son accesibles a través del nombre de la clase y no necesitan que se cree una instancia.
 
Ejemplo: variables o métodos static en una clase.
 
 
class Calculadora {
 
 
    public static int contador = 0; // Accessible sin instanciar la clase
 
 
    public static void Sumar(int a, int b) {
 
 
        contador++;
 
 
        Console.WriteLine(a + b);
 
 
    }
 
}
 
 
**## Scope global (en algunos lenguajes):**
 
Algunas variables o funciones pueden tener un ámbito global, es decir, son accesibles desde cualquier parte del programa. Esto es menos común en POO, ya que va en contra del principio de encapsulación.