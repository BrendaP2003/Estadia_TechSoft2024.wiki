# **Minimal Api:**
Una Minimal API en .NET es un enfoque ligero y simplificado para crear APIs HTTP, introducido en .NET 6. Está diseñada para ser fácil de usar, con menos código y una estructura mínima en comparación con las aplicaciones web más complejas, como las que usan MVC (Model-View-Controller) o Web API tradicionales.

## ¿Para que sirve?
Las Minimal APIs son útiles cuando necesitas construir APIs rápidas y ligeras sin necesidad de una estructura robusta o compleja. Es ideal para:


-Microservicios: donde solo se requieren unos pocos endpoints.


-Prototipos o aplicaciones pequeñas que no justifican una estructura completa.


-Aplicaciones serverless que buscan un arranque rápido y con bajo consumo de recursos.

## ¿Como funciona?


Funciona utilizando una estructura más directa y menos ceremoniosa en comparación con Web API. Los desarrolladores definen endpoints directamente en el archivo Program.cs, sin necesidad de crear controladores o configurar rutas complejas.

## Características:


- Menos código: No se requieren clases de controlador, solo métodos mínimos.


- Inicio rápido: Se reduce la cantidad de configuraciones necesarias.


- Interfaz simplificada: Uso de las características esenciales de ASP.NET Core de manera simple.


var builder = WebApplication.CreateBuilder(args);


var app = builder.Build();


app.MapGet("/", () => "Hello World!");  // Define una ruta GET para la raíz.


app.MapGet("/saludar/{nombre}", (string nombre) => $"Hola, {nombre}!");


app.Run();


# **FastEndPoints:**


FastEndpoints es un framework ligero y de alto rendimiento en .NET para construir APIs RESTful. Ofrece una alternativa más sencilla y rápida en comparación con ASP.NET Core tradicional, pero manteniendo la flexibilidad y extensibilidad necesarias para aplicaciones más grandes.

## **Características de FastEndpoints:**

- Rendimiento: Está optimizado para ser más rápido que los controladores tradicionales de ASP.NET Core.


- Simplicidad: Simplifica la definición de endpoints en APIs, eliminando gran parte de la configuración y los atributos que normalmente se usan en ASP.NET.


- Manejo de Requests y Responses: En lugar de definir controladores y rutas de manera tradicional, en FastEndpoints defines clases específicas para cada endpoint que manejan los datos de entrada (requests) y de salida (responses).


- End-to-End Framework: Soporta validación, serialización, autorización y otros aspectos comunes de las APIs sin la necesidad de depender tanto de librerías externas.


- Sin Controllers: No utiliza controladores como el enfoque clásico de ASP.NET Web API. En su lugar, cada endpoint se maneja con una clase dedicada que define el comportamiento específico.


**Ejemplo:**

public class HelloEndpoint : Endpoint<HelloRequest, HelloResponse>
{
    public override void Configure()
    {
        Verbs(Http.GET);
        Routes("/hello/{Name}");
        AllowAnonymous();
    }

    public override async Task HandleAsync(HelloRequest req, CancellationToken ct)
    {
        var response = new HelloResponse
        {
            Message = $"Hello, {req.Name}!"
        };
        await SendAsync(response);
    }
}

public class HelloRequest
{
    public string Name { get; set; }
}

public class HelloResponse
{
    public string Message { get; set; }
}

