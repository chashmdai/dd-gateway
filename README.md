# API Gateway — Atacama Domes

Puerta de entrada unificada para los microservicios del sistema de reservas del lodge boutique Atacama Domes.

## Stack
- Java 21 · Spring Boot 3.5 · Spring Cloud Gateway (WebFlux)
- Puerto: **8080**

## Rutas configuradas

| Prefijo externo | Servicio destino | Puerto |
|---|---|---|
| `/api/reservas/**` | reservas-service | 8081 |
| `/api/operaciones/**` | operaciones-service | 8082 |

El filtro `StripPrefix=2` elimina `/api/<servicio>` antes de reenviar la petición.

## Ejecutar en local

```bash
./mvnw spring-boot:run
```

> Requiere que `reservas-service` y `operaciones-service` estén corriendo en `localhost:8081` y `localhost:8082`.

## Docker

```bash
docker build -t dd-gateway .
```

En producción se usa junto a `docker-compose.yml` en la raíz del proyecto. Los URIs de destino usan nombres de red Docker (`reservas-service:8081`, `operaciones-service:8082`).

## Health check

```
GET http://localhost:8080/actuator/health
```
