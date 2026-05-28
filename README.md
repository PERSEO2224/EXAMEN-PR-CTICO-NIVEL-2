# CoWork API - Sistema de Reservas de Salas

## Datos del Alumno: DAVID EMERSON GUTIERREZ AROTINCO
- **Institución**: TECSUP
- **Curso**: Código · NIVEL 2 - Examen Práctico
- **Tema**: Spring Boot Core · Arquitectura Backend · Spring MVC · Manejo de Requests · JSON y Jackson
- **Proyecto**: Sistema Integrador - Caso CoworkLima S.A.C.

## Descripción
API REST profesional para la gestión de reservas de salas en un edificio de oficinas compartidas. El sistema permite crear, listar, actualizar y eliminar salas de reunión, así como gestionar sus reservas con estados y validaciones de negocio.

## Requisitos Previos
- Java 17 o superior
- Maven 3.8+

## Cómo Ejecutar el Proyecto

### 1. Clonar el repositorio
```bash
git clone https://github.com/PERSEO2224/EXAMEN-PR-CTICO-NIVEL-2.git
cd cowork-api
```

### 2. Compilar el proyecto
```bash
./mvnw clean compile
```

### 3. Ejecutar la aplicación
```bash
./mvnw spring-boot:run
```

La aplicación se iniciará en `http://localhost:9090`

## Estructura del Proyecto

```
com.codigo.cowork/
├─ CoworkApiApplication.java       (Clase principal)
├─ controller/
│  ├─ InfoController.java          (Endpoint de información)
│  ├─ SalaController.java          (CRUD de salas)
│  └─ ReservaController.java       (Gestión de reservas)
├─ service/
│  ├─ SalaService.java             (Lógica de negocio - Salas)
│  └─ ReservaService.java          (Lógica de negocio - Reservas)
├─ repository/
│  ├─ SalaRepository.java          (Acceso a datos - Salas en memoria)
│  └─ ReservaRepository.java       (Acceso a datos - Reservas en memoria)
├─ model/
│  ├─ Sala.java                    (Entidad de dominio)
│  └─ Reserva.java                 (Entidad de dominio)
├─ dto/
│  ├─ SalaRequestDTO.java          (Record para entrada)
│  ├─ SalaResponseDTO.java         (Record para salida)
│  ├─ ReservaRequestDTO.java       (Record para entrada)
│  └─ ReservaResponseDTO.java      (Record para salida)
└─ mapper/
   ├─ SalaMapper.java              (Conversión model ↔ DTO)
   └─ ReservaMapper.java           (Conversión model ↔ DTO)
```

## Responsabilidad de Cada Capa

### Controller
Recibe las peticiones HTTP, valida que los datos lleguen correctamente y delega toda la lógica de negocio al Service. Nunca accede directamente al Repository ni contiene reglas de negocio. Solo se encarga de enrutar, recibir parámetros y devolver respuestas HTTP.

### Service
Contiene toda la lógica de negocio del sistema: validaciones, estados iniciales, reglas de estado válido, eliminación en cascada y filtrado combinado. Coordina la comunicación entre Controller y Repository, usando Mappers para convertir entre DTOs y entidades de dominio.

### Repository
Gestiona el almacenamiento de datos en memoria usando List<> y un AtomicLong para generar IDs secuenciales. Proporciona métodos CRUD básicos y búsquedas por atributos. No contiene lógica de negocio, solo operaciones de persistencia.

### DTO (Data Transfer Object)
Los Records inmutables que definen el contrato de entrada (Request) y salida (Response) de la API. Los Controllers nunca devuelven entidades del modelo directamente; siempre usan DTOs. El campo sensible `passwordInterno` nunca aparece en las respuestas.

### Mapper
Clase con métodos estáticos que realizan todas las conversiones entre entidades del modelo (Model) y objetos de transferencia (DTO). Aquí se calculan campos derivados como la descripción corta de la sala.

## Endpoints

### Información de la API
```
GET  /api/info                        → Obtiene datos de la aplicación
```

### Gestión de Salas
```
GET    /api/salas                     → Listar todas las salas
GET    /api/salas/{id}                → Obtener una sala por ID
POST   /api/salas                     → Crear una nueva sala (201)
PUT    /api/salas/{id}                → Actualizar una sala existente
DELETE /api/salas/{id}                → Eliminar una sala (204)
```

### Gestión de Reservas
```
POST   /api/reservas                  → Crear una reserva (201)
GET    /api/reservas/{id}             → Obtener una reserva por ID
GET    /api/reservas                  → Listar reservas con filtros opcionales
                                         ?estado=CONFIRMADA&fecha=2026-06-10&salaId=5
GET    /api/reservas/sala/{salaId}    → Listar todas las reservas de una sala
PUT    /api/reservas/{id}/estado      → Cambiar estado de una reserva
                                         ?nuevoEstado=CONFIRMADA
DELETE /api/reservas/{id}             → Eliminar una reserva (204)
POST   /api/reservas/{id}/comprobante → Subir comprobante PDF (con header X-Cliente-Id)
```

## Ejemplos de Uso

### 1. Crear una Sala
```bash
curl -X POST http://localhost:9090/api/salas \
  -H "Content-Type: application/json" \
  -d '{
    "codigo": "SALA-A1",
    "nombre": "Sala Andes",
    "capacidad": 12,
    "ubicacion": "Piso 3"
  }'
```
**Respuesta (201 Created):**
```json
{
  "id": 1,
  "codigo": "SALA-A1",
  "nombre": "Sala Andes",
  "capacidad": 12,
  "ubicacion": "Piso 3",
  "activa": true,
  "descripcionCorta": "SALA-A1 - Sala Andes (cap. 12)"
}
```

### 2. Crear una Reserva
```bash
curl -X POST http://localhost:9090/api/reservas \
  -H "Content-Type: application/json" \
  -d '{
    "salaId": 1,
    "responsable": "María López",
    "email": "maria@cowork.pe",
    "fecha": "2026-06-10",
    "horaInicio": "09:00",
    "horaFin": "10:30"
  }'
```
**Respuesta (201 Created):**
```json
{
  "id": 1,
  "salaId": 1,
  "responsable": "María López",
  "email": "maria@cowork.pe",
  "fecha": "2026-06-10",
  "horaInicio": "09:00",
  "horaFin": "10:30",
  "estado": "PENDIENTE"
}
```

### 3. Listar Salas
```bash
curl -X GET http://localhost:9090/api/salas
```

### 4. Cambiar Estado de Reserva
```bash
curl -X PUT "http://localhost:9090/api/reservas/1/estado?nuevoEstado=CONFIRMADA"
```

### 5. Listar Reservas con Filtros
```bash
curl -X GET "http://localhost:9090/api/reservas?estado=CONFIRMADA&fecha=2026-06-10"
```

### 6. Subir Comprobante
```bash
curl -X POST "http://localhost:9090/api/reservas/1/comprobante" \
  -H "X-Cliente-Id: cliente-001" \
  -F "file=@comprobante.pdf"
```

### 7. Eliminar una Sala
```bash
curl -X DELETE http://localhost:9090/api/salas/1
```

## Reglas de Negocio Implementadas

1. **Estado inicial de Reserva**: Al crear una reserva, el estado siempre es "PENDIENTE", independientemente de lo que envíe el cliente.

2. **Campo activa en Salas**: Al crear una sala, si no se envía el campo `activa`, se inicializa en `true` automáticamente.

3. **Estados válidos**: Al cambiar el estado de una reserva, solo se aceptan: `PENDIENTE`, `CONFIRMADA`, `CANCELADA`. Otros valores lanzan una excepción.

4. **Eliminación en cascada**: Al eliminar una sala, se eliminan automáticamente todas sus reservas asociadas.

5. **Filtros combinados**: Al listar reservas, si se envían múltiples filtros (estado, fecha, salaId), se aplican todos (intersección).

## Tecnologías Utilizadas

- **Java 17**: Lenguaje de programación
- **Spring Boot 3.3.0**: Framework web
- **Maven**: Gestor de dependencias y build
- **Jackson**: Serialización/deserialización JSON
- **Spring MVC**: Arquitectura de capas
- **Almacenamiento**: En memoria (List<>, AtomicLong)

## Notas Adicionales

- El campo `passwordInterno` del modelo Reserva NUNCA aparece en el JSON de respuesta.
- Los DTOs son Records immutables (Java 16+).
- Los IDs se generan automáticamente usando AtomicLong.
- La API no requiere base de datos; usa almacenamiento en memoria para esta fase inicial.
- Se implementa la arquitectura de capas con responsabilidades claramente separadas.

## Autor
Desarrollador - DAVID EMERSON GUTIERREZ AROTINCO

## Estado
✅ Proyecto completado con todos los requerimientos implementados.
