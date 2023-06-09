## Introducción
**Middleware** es la libraria encargada de conectar la interfaz gráfica de la aplicación con el servidor de base de datos. En general se intenta seguir una Service Oriented Arquitecture (SAO, si...) lo que significa que las funciones estan divididas por servicios (Services) y dichos servicios pueden ser accedidos mediante una instancia del proveedor de servicios (ServiceProvider). 

![Middleware_Infraestructure](https://github.com/Wissenss/AccessControl/assets/66654885/178c31c4-4d20-46ad-b534-df13f4aee232)

## Getting Started
Acceder a las funciones del ServiceProvider es similar para todos los métodos, en el siguiente ejemplo se accede al Servicio de Personas (ServicePersonas) para obtener todas las personas existentes en la base de datos y mostrar sus Ids en la consola.

```cs
ServiceProvider myServiceProvider = ServiceProvider.Instance();

List<Persona> personas;
Error errorRegresado = myServiceProvider.ServicePersonas.GetPersonas(out personas);
if(errorRegresado != Error.NoError)
{
  Console.WriteLine("ocurrió un error!");
}
else
{
  foreach(Persona persona in personas)
  {
    Console.WriteLine(persona.Id);
  }
}
```

### walkthrough
#### Paso 1: Obtener la instancia del ServiceProvider
```cs
ServiceProvider myServiceProvider = ServiceProvider.Instance();
```
El ServiceProvider es un singleton, entonces con el metodo **.Instance()** obtenemos la instancia
#### Paso 2: Invocamos el methodo requerido
```cs
List<Persona> personas;
Error errorRegresado = myServiceProvider.ServicePersonas.GetPersonas(out personas);
```
.GetPersonas es un metodo que obtiene una lista de todos los registros correspondientes a personas, entonces es perfecto para nuestros propósitos. El service provider contiene un atributo por cada servicio y .GetPersonas pertenece al servicio ServicePersonas. Además todo metodo de un servicio regresa un codigo de error que podemos utilizar para conocer el resultado de la petición.
#### Paso 3: Revisamos por errores
```cs
if(errorRegresado != Error.NoError)
{
  Console.WriteLine("ocurrió un error!");
}
```
Si la peticion falló los metodos regresarán un error distino a Error.NoError (Para una lista de todos los errores posibles se puede consultar Middleware/Error.cs) entonces informamos que algo salio mal en ese caso.
#### Paso 4: Desplegamos los ids en pantalla
```cs
else
{
  foreach(Persona persona in personas)
  {
    Console.WriteLine(persona.Id);
  }
}
```
Finalmente, si la petición fue exitosa, iteramos por la lista de personas obtenidas e imprimimos sus Ids a la consola.

## API Reference
### ServicePersonas
Es el servicio encargado de manejar las entidades de persona, contiene metodos para consulta, edicion, alta y baja de registros

***

### GetPersonas
Obtiene la lista de personas y la guarda en la variable personas. Regresa un Enum de Error.
```cs
public Error GetPersonas(out List<Persona> personas);
```

***

### GetPersona
Obtiene un objeto persona correspondiente al personaId proporcionado. Regresa un Enum de Error.
```cs
public Error GetPersona(int personaId, out Persona persona);
```

***

### DeletePersona
Elimina el registro de la persona correpondiente al personaId proporcionado. Regresa un Enum de Error.
```cs
public Error DeletePersona(int personaId);
```

***

### SetPersona
Actualiza o crea un nuevo registro a partir del objeto Persona proporcionado. Regresa un Enum de Error.
```cs
public Error SetPersona(Persona persona, Boolean newPersona);
```

