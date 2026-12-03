# Extensión TDD de Hello Server

## Objetivo

Demostrar que el entorno es reproducible y realizar un cambio HTTP mínimo guiado por una prueba. La actividad no evalúa todavía diseño REST, persistencia ni seguridad de acceso.

## Punto de partida

Copia o clona [Hello Server](../../02-ejemplos/hello-server/README.md) en tu espacio de trabajo. No trabajes dentro del ejemplo compartido.

Comprueba la línea base:

```bash
./mvnw --version
./mvnw test
```

Debes obtener Java 25, Maven Wrapper 3.9.11 y tres pruebas verdes.

## Incremento 1 - prueba roja

Añade una prueba MockMvc para `GET /api/info` que exija:

- estado `200`;
- `Content-Type` compatible con JSON;
- `application` igual a `hello-server`;
- `purpose` igual a `observe-server-execution`.

Ejecuta solo la prueba nueva y conserva la salida RED textual y breve. El fallo debe deberse a que el endpoint aún no existe, no a un error de compilación.

## Incremento 2 - implementación mínima

Implementa `GET /api/info` en `HelloController` devolviendo exactamente el contrato probado. No añadas dependencias, capas, base de datos ni configuración adicional.

Ejecuta:

```bash
./mvnw test
```

Las cuatro pruebas deben quedar verdes.

## Incremento 3 - evidencia HTTP

Arranca la aplicación y ejecuta:

```bash
curl --include http://localhost:8080/api/info
```

Explica el recorrido desde Tomcat embebido hasta el conversor JSON y por qué el mapa Java no se envía por la red como un objeto Java.

## Entrega

- commit RED con la prueba;
- commit GREEN con la implementación mínima;
- `README.md` breve con versiones, comandos, salida de pruebas y explicación del recorrido;
- salida HTTP textual y sanitizada.

No entregues `target/`, archivos del IDE ni capturas de toda la pantalla.

## Política de IA

No se permite IA generativa. Esta actividad establece la línea base necesaria para evaluar herramientas de IA de forma crítica en unidades posteriores.

Consulta [rubrica.md](rubrica.md) y [ra-ce.md](ra-ce.md).

### Incremento 1 Evidencia

Primero va la prueba, ya que MockMvc simula un `GET /api/info` sin arrancar Tomcat. La prueba espera un `200` y un JSON con `application` y `purpose`, pero Spring MVC todavía no tiene esa ruta y responde con un `404`.

![FASE RED](img.png)

### Incremento 2 Evidencia

Luego entra en juego `HelloController`, dado que Spring MVC ya encuentra el método `info()`, que devuelve un mapa con los dos valores. El conversor lo pasa a JSON y la respuesta cumple lo que pide la prueba. Al ejecutar `./mvnw test`, pasa la prueba nueva

![FASE GREEN](img_1.png)

### Incremento 3 Evidencia

![EJECUCIÓN CURL](img_2.png)

Cuando curl envía una petición GET /api/info, la recibe Tomcat, el servidor web que Spring Boot arranca dentro del mismo proceso Java de la aplicación. 
Por una parte, Tomcat entrega la petición al DispatcherServlet de Spring MVC, que busca qué método está asociado a esa ruta, en donde en este caso, encuentra el método info() 
de HelloController gracias a la anotación @GetMapping("/api/info") y lo ejecuta.

El método devuelve un Map<String, String> con las claves application y purpose, y como HelloController está anotado con @RestController, Spring MVC utiliza ese valor para 
construir el cuerpo de la respuesta, utilizando un conversor HTTP basado en Jackson que serializa el mapa, ya que transforma sus entradas en campos de un objeto JSON y escribe esa representación como bytes.

Por otra parte, Tomcat envía esos bytes al cliente en una respuesta con estado 200 OK y cabecera Content-Type: application/json.
El mapa Java existe en la memoria del servidor, dentro de su JVM. Por la red viajan los bytes del JSON, que representan los datos del mapa. 
Por eso curl puede mostrar la respuesta sin ejecutar Java ni conocer la clase Map. Una vez recibida la respuesta, curl termina, pero el proceso de la aplicación sigue escuchando nuevas peticiones.
