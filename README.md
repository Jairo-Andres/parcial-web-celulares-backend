# Inventario de celulares · backend

![Java](https://img.shields.io/badge/Java-17-E76F00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.1-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-JPA-4169E1?logo=postgresql&logoColor=white)

**API REST para registrar, consultar, editar y eliminar celulares. Es el backend de un parcial de desarrollo web.**

[Frontend en Angular](https://github.com/Jairo-Andres/parcial-web-celulares-frontend) · [Correrlo](#correrlo) · [Rutas](#rutas) · [English](#english)

## Cómo funciona

```mermaid
flowchart LR
    A[Frontend<br/>Angular] -->|JSON| C[Controlador]
    C --> S[Servicio]
    S --> M[ModelMapper<br/>entidad ↔ DTO]
    S --> R[Repositorio JPA]
    R --> D[(PostgreSQL)]
```

## Correrlo

Necesitas Java 17. Maven viene incluido.

**Rápido, sin instalar una base de datos.** Usa H2 en memoria: los datos se borran al cerrar.

```bash
git clone https://github.com/Jairo-Andres/parcial-web-celulares-backend.git
cd parcial-web-celulares-backend
sh mvnw -DskipTests package
java -jar target/web-0.0.1-SNAPSHOT.jar \
  --spring.datasource.url=jdbc:h2:mem:parcial \
  --spring.datasource.username=sa \
  --spring.datasource.password= \
  --spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect
```

**Con PostgreSQL.** Ajusta la conexión en [`application.properties`](src/main/resources/application.properties) y ejecuta `sh mvnw spring-boot:run`. La tabla se crea sola.

La API queda en `http://localhost:8080/parcial/celulares`.

## Rutas

| Método | Ruta | Qué hace |
|---|---|---|
| `GET` | `/parcial/celulares` | Lista todos |
| `GET` | `/parcial/celulares/{id}` | Consulta uno |
| `POST` | `/parcial/celulares` | Crea uno |
| `PUT` | `/parcial/celulares` | Reemplaza el que indique `id` en el cuerpo |
| `DELETE` | `/parcial/celulares/{id}` | Elimina uno |

```bash
curl -X POST http://localhost:8080/parcial/celulares \
  -H 'Content-Type: application/json' \
  -d '{"marca":"Samsung","serial":"SM-0001","fechaCompra":"2024-02-10","anoLanzamiento":2023,"precio":1850000,"sistemaOperativo":"Android","gama":"Media"}'
```

## Límites conocidos

- Pedir un celular que no existe responde 500 en vez de 404.
- `PUT` reemplaza todo: los campos que no se envían quedan vacíos.
- La única prueba comprueba que la aplicación arranca y necesita PostgreSQL.
- `ParcialWEB` y `backendParcial` son enlaces a carpetas que no se publicaron. Se pueden ignorar.

## English

REST API to manage a phone inventory, built for a web development exam in May 2024. It pairs with an [Angular frontend](https://github.com/Jairo-Andres/parcial-web-celulares-frontend).

- **Stack:** Java 17, Spring Boot 3.1, Spring Data JPA, ModelMapper, Lombok and PostgreSQL, with H2 for a quick run.
