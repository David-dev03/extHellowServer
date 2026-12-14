# Extensión Hello Server

Actividad de extensión con TDD sobre el ejemplo `hello-server` para añadir el endpoint `GET /api/info`.

## Versiones y entorno

Comprobado desde terminal con Maven Wrapper (`./mvnw`), que permite usar exactamente Maven `3.9.11` sin depender de la versión instalada en el sistema, junto con Java 25, Spring Boot `4.0.5`, JUnit 5 y `MockMvc` para probar las rutas MVC sin tener que levantar el servidor completo en cada test:

```text
$ ./mvnw --version
Apache Maven 3.9.11 (3e54c93a704957b63ee3494413a2b544fd3d825b)
Maven home: ~/.m2/wrapper/dists/apache-maven-3.9.11/a2d47e15
Java version: 25.0.2, vendor: Oracle Corporation
Default locale: es_ES, platform encoding: UTF-8
OS name: "mac os x", arch: "aarch64", family: "mac"
```

## Comandos ejecutados

```bash
./mvnw --version
./mvnw test
./mvnw test -Dtest=HelloControllerTest#servesInfo
./mvnw spring-boot:run
curl --include http://localhost:8080/api/info
```

## Salida de las pruebas

### Línea base

```text
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0 -- in edu.iesrafaelalberti.dwes.helloserver.HelloControllerTest
[INFO] BUILD SUCCESS
```

### Prueba en rojo (RED)

Ejecutando solo el test nuevo antes de crear el método en el controlador, compila bien y falla con `404` porque la ruta `/api/info` todavía no existe:

```text
$ ./mvnw test -Dtest=HelloControllerTest#servesInfo
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0 <<< FAILURE! -- in edu.iesrafaelalberti.dwes.helloserver.HelloControllerTest
[ERROR] edu.iesrafaelalberti.dwes.helloserver.HelloControllerTest.servesInfo <<< FAILURE!
java.lang.AssertionError: Status expected:<200> but was:<404>

[ERROR] Failures:
[ERROR]   HelloControllerTest.servesInfo:45 Status expected:<200> but was:<404>
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

### Suite en verde (GREEN)

Tras añadir `GET /api/info` en `HelloController`:

```text
$ ./mvnw test
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0 -- in edu.iesrafaelalberti.dwes.helloserver.HelloControllerTest
[INFO] BUILD SUCCESS
```

## Evidencia HTTP con cURL

Con la aplicación arrancada en local:

```http
$ curl --include http://localhost:8080/api/info
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 67
Date: Mon, 14 Dec 2026 10:55:32 GMT

{"purpose":"observe-server-execution","application":"hello-server"}
```

## Recorrido de la petición y paso a JSON

Cuando ejecutamos `./mvnw spring-boot:run`, se queda abierto un proceso Java en el servidor con Tomcat embebido (`11.0.20`) escuchando peticiones en el puerto `8080`. Al lanzar `curl --include http://localhost:8080/api/info` en otra terminal, `curl` actúa como cliente HTTP externo: abre la conexión al puerto `8080`, manda la petición `GET /api/info` y espera la respuesta.

Tomcat recibe esos bytes de entrada y monta los objetos `HttpServletRequest` y `HttpServletResponse` para pasárselos al `DispatcherServlet` de Spring MVC. El `DispatcherServlet` comprueba qué controlador tiene mapeada la ruta `GET /api/info` y ejecuta el método `info()` de `HelloController`.

Ese método devuelve un `Map<String, String>` con las claves `application` y `purpose`. Como la clase tiene `@RestController`, Spring no busca una plantilla HTML, sino que pasa el valor devuelto al conversor de mensajes JSON (Jackson). Este conversor lee las claves y valores del mapa, genera el texto `{"purpose":"observe-server-execution","application":"hello-server"}`, pone la cabecera `Content-Type: application/json` y escribe esos bytes en la respuesta que Tomcat devuelve a `curl`.

El `Map` no se envía por la red directamente como un objeto Java porque solo es una estructura en la memoria de la JVM del servidor (con sus referencias internas de Java). Por la red mediante HTTP solo se transmiten bytes, no objetos en memoria, y además el cliente que recibe la respuesta (`curl`, un navegador u otro programa) es un proceso aparte que no comparte memoria con el servidor ni tiene por qué ejecutar Java. Por eso antes de enviarlo hay que serializarlo a una representación en texto estándar como JSON.
