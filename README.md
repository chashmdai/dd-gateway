# API Gateway - Atacama Domes

Gateway basico para el MVP de Atacama Domes. Es el punto unico de entrada para el frontend y redirige las peticiones hacia los microservicios de reservas y operaciones.

## Stack

- Java 21
- Spring Boot 3.5.x
- Spring Cloud Gateway
- Spring Boot Actuator
- Maven

## Puerto

```text
http://localhost:8080
```

## Rutas

El gateway recibe peticiones con prefijo `/api` y las envia a los servicios locales.

```text
/api/reservas/**      -> http://localhost:8081
/api/operaciones/**   -> http://localhost:8082
```

Se usa `StripPrefix=2`, por lo tanto:

```text
/api/reservas/domos          -> /domos en reservas-service
/api/operaciones/tours       -> /tours en operaciones-service
```

## CORS

Permite llamadas desde el frontend Vite:

```text
http://localhost:5173
```

## Ejecutar

Desde esta carpeta:

```powershell
.\mvnw.cmd spring-boot:run
```

O usando el jar:

```powershell
.\mvnw.cmd -DskipTests package
java -jar target\api-gateway-0.0.1-SNAPSHOT.jar
```

## Health check

```powershell
Invoke-RestMethod http://localhost:8080/actuator/health
```

Respuesta esperada:

```json
{
  "status": "UP"
}
```

## Pruebas

```powershell
.\mvnw.cmd test
```

## Prueba rapida via gateway

Con `reservas-service` y `operaciones-service` levantados:

```powershell
Invoke-RestMethod http://localhost:8080/api/reservas/domos
Invoke-RestMethod http://localhost:8080/api/operaciones/tours
```

## Notas

- No usa Eureka ni service discovery.
- No implementa autenticacion JWT todavia.
- No tiene logica de negocio.
- Las URLs de servicios estan hardcodeadas en `src/main/resources/application.properties`.
