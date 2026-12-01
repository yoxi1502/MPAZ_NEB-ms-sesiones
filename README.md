# MPAZ_NEB-ms-sesiones

Sesiones de práctica supervisada: genera el código `MPAZ-XXXXXX`, recibe los resultados de cada intento y guarda la observación pedagógica.

Microservicio en **Spring Boot + JPA + H2**, puerto **8082**.

## Endpoints

| Método | Endpoint | Uso |
|---|---|---|
| GET | `/api/sesiones?estudiante=` | Historial (filtro opcional) |
| GET | `/api/sesiones/{id}` | Sesión con sus resultados |
| POST | `/api/sesiones` | Crear sesión y generar el código (409 si ya hay una abierta) |
| POST | `/api/sesiones/ingreso` | El estudiante entra con su código |
| POST | `/api/sesiones/{id}/resultados` | Guardar el resultado de un intento |
| PATCH | `/api/sesiones/{id}/observacion` | Observación pedagógica (rechaza RUT) |
| PATCH | `/api/sesiones/{id}/finalizar` | Cerrar la sesión |
| DELETE | `/api/sesiones/{id}` | Eliminar una sesión finalizada (409 si está abierta) |

## Cómo ejecutarlo

Requisito: Android Studio (trae el JDK en `jbr`). No hay que instalar Java ni bases de datos aparte.

```powershell
git clone https://github.com/yoxi1502/MPAZ_NEB-ms-sesiones.git
cd MPAZ_NEB-ms-sesiones
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
.\gradlew.bat bootRun
```

Está listo cuando aparece `Started MsSesionesApplication`. Base de datos: **H2 en archivo** (`data/`), así los datos no se pierden al apagarlo. Consola: `http://localhost:8082/h2-console` (JDBC URL `jdbc:h2:file:./data/sesiones`, usuario `sa`, sin contraseña).

## Pruebas

```powershell
.\gradlew.bat test
```

28 pruebas con JUnit 5, Mockito y MockMvc: servicio, controlador e integración (H2 en memoria).

## Estructura

```
src/main/java/com/mpazneb/sesiones/
├── controller/   recibe la petición y responde
├── service/      reglas de negocio
├── repository/   acceso a la base de datos (JPA)
├── model/        entidades y enums
├── dto/          lo que viaja en el JSON
├── mapper/       entidad <-> DTO
└── exception/    errores con su código HTTP
```

Parte del proyecto **MPAZ NEB** (DSY1105, Duoc UC · Equipo 2). App Android: [yoxi1502/MPAZ_NEB](https://github.com/yoxi1502/MPAZ_NEB). Solo usa datos ficticios.
