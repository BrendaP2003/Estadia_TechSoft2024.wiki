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