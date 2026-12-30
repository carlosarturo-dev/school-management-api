# School Management API

API REST para administrar la operación académica de una escuela: desde el registro de alumnos y maestros hasta la asignación de horarios, inscripciones y calificaciones.

La construí para practicar algo que va más allá de un CRUD: relacionar entidades entre sí y hacer que las reglas del negocio se respeten. Un aula no puede tener dos clases a la misma hora, y un alumno no puede inscribirse dos veces al mismo grupo.

## Tecnologías

- Java 17 y Spring Boot 4
- Spring Data JPA y Bean Validation
- Oracle Database
- OpenAPI / Swagger UI
- Lombok y Maven

## Reglas de negocio

- **Horarios:** la hora de fin debe ser posterior a la de inicio, y no se permiten traslapes en el mismo grupo ni en la misma aula.
- **Grupos:** no se repite la combinación de curso, maestro, aula y periodo.
- **Inscripciones:** un alumno solo puede inscribirse una vez en cada grupo.
- **Calificaciones:** van de 0 a 10, y cada inscripción tiene una sola.
- **Maestros:** el correo y el teléfono son únicos.
- **Alumnos:** la matrícula y el correo se generan automáticamente al registrarlos.
- **Eliminaciones:** no se borra un registro del que dependen otros; por ejemplo, un curso con grupos asignados.

## Endpoints

| Recurso | Ruta base |
|---|---|
| Alumnos | `/api/alumnos` |
| Maestros | `/api/maestros` |
| Cursos | `/api/cursos` |
| Aulas | `/api/aulas` |
| Grupos | `/api/grupos` |
| Horarios | `/api/horarios` |
| Inscripciones | `/api/inscripciones` |
| Calificaciones | `/api/calificaciones` |

Todos comparten las mismas operaciones: `GET /`, `GET /{id}`, `POST /`, `PUT /{id}` y `DELETE /{id}`.

Ejemplo para crear un horario:

```http
POST /api/horarios
Content-Type: application/json

{
  "idGrupo": 1,
  "dia": "Lunes",
  "horaInicio": "07:00",
  "horaFin": "09:00"
}
```

## Cómo ejecutarlo

Necesitas JDK 17 o superior y una base de datos Oracle.

1. Clona el repositorio:

   ```bash
   git clone https://github.com/carlosarturo-dev/school-management-api.git
   cd school-management-api
   ```

2. Prepara la base de datos. La aplicación valida el esquema al iniciar, pero no lo crea: las tablas y las funciones `GENERAR_MATRICULA` y `GENERAR_EMAIL` ya deben existir. Los scripts SQL todavía no están incluidos en este repositorio.

3. Define las variables de entorno:

   ```bash
   export PORT=8080
   export DB_URL=jdbc:oracle:thin:@//localhost:1521/FREEPDB1
   export DB_USER=tu_usuario
   export DB_PASS=tu_contraseña
   ```

4. Inicia la aplicación:

   ```bash
   ./mvnw spring-boot:run
   ```

La documentación interactiva queda disponible en `http://localhost:8080/swagger-ui.html`.

## Estructura

```text
src/main/java/com/carlos/escuela
├── controller     Endpoints REST
├── services       Reglas de negocio
├── repositories   Acceso a datos
├── entities       Modelo de dominio
├── dto            Datos de entrada y salida
├── mappers        Conversión entre entidades y DTO
└── exceptions     Manejo global de errores
```

## Próximos pasos

- [ ] Incluir los scripts SQL de tablas y funciones
- [ ] Agregar pruebas para las reglas de negocio
- [ ] Incorporar autenticación y roles

## Autor

**Carlos Arturo Romero** · [@carlosarturo-dev](https://github.com/carlosarturo-dev)
