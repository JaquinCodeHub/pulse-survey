# PulseSurvey - Documentación Técnica

## 3. Mapa de rutas Backend

Continuamos con el tercer documento: **Mapa de rutas Backend**

Este documento define todas las rutas del API REST del backend, organizadas por módulos funcionales, con especificaciones completas de endpoints, métodos HTTP, parámetros, respuestas y códigos de estado.

## Arquitectura del API

- **Base URL**: `https://api.pulsesurvey.com/v1`
- **Autenticación**: JWT Bearer Token
- **Formato de respuesta**: JSON
- **Versionado**: URL path versioning (`/v1/`)
- **Rate Limiting**: 1000 requests/hour por usuario autenticado, 100 requests/hour para anónimos

---

## 1. Módulo de Autenticación y Usuarios

### 1.1 Autenticación

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `POST` | `/auth/register` | Registro de nuevo usuario | No | Público |
| `POST` | `/auth/login` | Inicio de sesión | No | Público |
| `POST` | `/auth/logout` | Cerrar sesión | Sí | Todos |
| `POST` | `/auth/refresh` | Renovar token JWT | Sí | Todos |
| `POST` | `/auth/forgot-password` | Solicitar reset de contraseña | No | Público |
| `POST` | `/auth/reset-password` | Confirmar reset de contraseña | No | Público |
| `POST` | `/auth/verify-email` | Verificar email con token | No | Público |
| `POST` | `/auth/resend-verification` | Reenviar email de verificación | Sí | Todos |

#### Detalles de endpoints de autenticación:

**POST `/auth/register`**
- **Descripción**: Registra un nuevo usuario en el sistema
- **Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "SecurePass123!",
    "firstName": "John",
    "lastName": "Doe",
    "role": "creator" // Optional, default: "creator"
  }
  ```
- **Respuesta 201**:
  ```json
  {
    "success": true,
    "data": {
      "user": {
        "id": "uuid",
        "email": "user@example.com",
        "firstName": "John",
        "lastName": "Doe",
        "role": "creator",
        "isActive": true,
        "emailVerified": false
      },
      "token": "jwt_token_here"
    }
  }
  ```
- **Errores**: 400 (Validation Error), 409 (Email Already Exists)

**POST `/auth/login`**
- **Descripción**: Autentica usuario y retorna JWT
- **Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "SecurePass123!"
  }
  ```
- **Respuesta 200**:
  ```json
  {
    "success": true,
    "data": {
      "user": {
        "id": "uuid",
        "email": "user@example.com",
        "firstName": "John",
        "lastName": "Doe",
        "role": "creator",
        "isActive": true,
        "emailVerified": true
      },
      "token": "jwt_token_here",
      "refreshToken": "refresh_token_here",
      "expiresIn": 3600
    }
  }
  ```
- **Errores**: 401 (Invalid Credentials), 403 (Account Disabled), 423 (Email Not Verified)

### 1.2 Gestión de Usuarios

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/users/me` | Obtener perfil del usuario actual | Sí | Todos |
| `PUT` | `/users/me` | Actualizar perfil del usuario actual | Sí | Todos |
| `PUT` | `/users/me/password` | Cambiar contraseña | Sí | Todos |
| `PUT` | `/users/me/avatar` | Actualizar avatar | Sí | Todos |
| `DELETE` | `/users/me` | Desactivar cuenta propia | Sí | Todos |
| `GET` | `/users` | Listar usuarios (paginado) | Sí | Admin |
| `GET` | `/users/:id` | Obtener usuario específico | Sí | Admin |
| `PUT` | `/users/:id` | Actualizar usuario específico | Sí | Admin |
| `DELETE` | `/users/:id` | Desactivar usuario específico | Sí | Admin |
| `PUT` | `/users/:id/activate` | Reactivar usuario | Sí | Admin |

#### Detalles de endpoints de usuarios:

**GET `/users/me`**
- **Descripción**: Obtiene el perfil completo del usuario autenticado
- **Respuesta 200**:
  ```json
  {
    "success": true,
    "data": {
      "id": "uuid",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "role": "creator",
      "isActive": true,
      "emailVerified": true,
      "avatarUrl": "https://example.com/avatar.jpg",
      "createdAt": "2024-01-01T00:00:00Z",
      "statistics": {
        "totalSurveys": 5,
        "totalResponses": 150,
        "lastLoginAt": "2024-01-01T00:00:00Z"
      }
    }
  }
  ```

---

## 2. Módulo de Encuestas

### 2.1 CRUD de Encuestas

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/surveys` | Listar encuestas del usuario | Sí | Creator, Admin |
| `POST` | `/surveys` | Crear nueva encuesta | Sí | Creator, Admin |
| `GET` | `/surveys/:id` | Obtener encuesta específica | Sí | Creator, Admin |
| `PUT` | `/surveys/:id` | Actualizar encuesta | Sí | Creator, Admin |
| `DELETE` | `/surveys/:id` | Eliminar encuesta | Sí | Creator, Admin |
| `POST` | `/surveys/:id/duplicate` | Duplicar encuesta | Sí | Creator, Admin |
| `GET` | `/surveys/public` | Listar encuestas públicas | No | Público |
| `GET` | `/surveys/code/:code` | Obtener encuesta por código | No | Público |

#### Detalles de endpoints de encuestas:

**POST `/surveys`**
- **Descripción**: Crea una nueva encuesta
- **Body**:
  ```json
  {
    "title": "Encuesta de Satisfacción",
    "description": "Evaluación del servicio al cliente",
    "isPublic": true,
    "allowAnonymous": true,
    "showResults": false,
    "startDate": "2024-01-01T00:00:00Z",
    "endDate": "2024-12-31T23:59:59Z",
    "settings": {
      "requireLogin": false,
      "oneResponsePerUser": true,
      "allowEditResponse": false,
      "showProgressBar": true,
      "timeLimit": 1800
    }
  }
  ```
- **Respuesta 201**:
  ```json
  {
    "success": true,
    "data": {
      "id": "uuid",
      "title": "Encuesta de Satisfacción",
      "description": "Evaluación del servicio al cliente",
      "uniqueCode": "ABC123XY",
      "status": "draft",
      "isPublic": true,
      "allowAnonymous": true,
      "showResults": false,
      "creatorId": "uuid",
      "createdAt": "2024-01-01T00:00:00Z",
      "publicUrl": "https://app.pulsesurvey.com/s/ABC123XY",
      "qrCodeUrl": "https://api.pulsesurvey.com/v1/surveys/uuid/qr"
    }
  }
  ```

### 2.2 Gestión de Estado de Encuestas

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `PUT` | `/surveys/:id/publish` | Publicar encuesta (draft → active) | Sí | Creator, Admin |
| `PUT` | `/surveys/:id/close` | Cerrar encuesta (active → closed) | Sí | Creator, Admin |
| `PUT` | `/surveys/:id/archive` | Archivar encuesta | Sí | Creator, Admin |
| `PUT` | `/surveys/:id/reopen` | Reabrir encuesta (closed → active) | Sí | Creator, Admin |

### 2.3 Configuración Avanzada

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/surveys/:id/settings` | Obtener configuraciones | Sí | Creator, Admin |
| `PUT` | `/surveys/:id/settings` | Actualizar configuraciones | Sí | Creator, Admin |
| `GET` | `/surveys/:id/qr` | Generar código QR | Sí | Creator, Admin |
| `POST` | `/surveys/:id/preview` | Generar vista previa | Sí | Creator, Admin |

---

## 3. Módulo de Secciones y Preguntas

### 3.1 Gestión de Secciones

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/surveys/:surveyId/sections` | Listar secciones de encuesta | Sí | Creator, Admin |
| `POST` | `/surveys/:surveyId/sections` | Crear nueva sección | Sí | Creator, Admin |
| `GET` | `/sections/:id` | Obtener sección específica | Sí | Creator, Admin |
| `PUT` | `/sections/:id` | Actualizar sección | Sí | Creator, Admin |
| `DELETE` | `/sections/:id` | Eliminar sección | Sí | Creator, Admin |
| `PUT` | `/sections/:id/reorder` | Reordenar secciones | Sí | Creator, Admin |

### 3.2 Gestión de Preguntas

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/sections/:sectionId/questions` | Listar preguntas de sección | Sí | Creator, Admin |
| `POST` | `/sections/:sectionId/questions` | Crear nueva pregunta | Sí | Creator, Admin |
| `GET` | `/questions/:id` | Obtener pregunta específica | Sí | Creator, Admin |
| `PUT` | `/questions/:id` | Actualizar pregunta | Sí | Creator, Admin |
| `DELETE` | `/questions/:id` | Eliminar pregunta | Sí | Creator, Admin |
| `PUT` | `/questions/:id/reorder` | Reordenar preguntas | Sí | Creator, Admin |

#### Detalles de endpoints de preguntas:

**POST `/sections/:sectionId/questions`**
- **Descripción**: Crea una nueva pregunta en una sección
- **Body**:
  ```json
  {
    "title": "¿Cómo calificarías nuestro servicio?",
    "description": "Por favor selecciona una opción",
    "type": "single_choice",
    "isRequired": true,
    "points": 10,
    "options": [
      {"text": "Excelente", "value": "excellent", "points": 5},
      {"text": "Bueno", "value": "good", "points": 4},
      {"text": "Regular", "value": "average", "points": 3},
      {"text": "Malo", "value": "bad", "points": 2},
      {"text": "Pésimo", "value": "terrible", "points": 1}
    ],
    "validationRules": {
      "required": true
    }
  }
  ```

### 3.3 Validaciones y Opciones

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/questions/types` | Listar tipos de preguntas disponibles | Sí | Creator, Admin |
| `POST` | `/questions/:id/validate` | Validar configuración de pregunta | Sí | Creator, Admin |
| `GET` | `/questions/:id/options` | Listar opciones de pregunta | Sí | Creator, Admin |
| `POST` | `/questions/:id/options` | Crear opción de pregunta | Sí | Creator, Admin |
| `PUT` | `/options/:id` | Actualizar opción | Sí | Creator, Admin |
| `DELETE` | `/options/:id` | Eliminar opción | Sí | Creator, Admin |

---

## 4. Módulo de Respuestas

### 4.1 Gestión de Respuestas

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `POST` | `/surveys/:id/responses` | Iniciar nueva respuesta | Opcional | Público |
| `GET` | `/responses/:id` | Obtener respuesta específica | Opcional | Público |
| `PUT` | `/responses/:id/questions/:questionId` | Guardar respuesta a pregunta | Opcional | Público |
| `POST` | `/responses/:id/complete` | Completar respuesta | Opcional | Público |
| `PUT` | `/responses/:id/abandon` | Abandonar respuesta | Opcional | Público |
| `GET` | `/responses/:id/progress` | Obtener progreso de respuesta | Opcional | Público |

#### Detalles de endpoints de respuestas:

**POST `/surveys/:id/responses`**
- **Descripción**: Inicia una nueva sesión de respuesta para una encuesta
- **Headers**: `Authorization: Bearer token` (opcional para encuestas anónimas)
- **Body**:
  ```json
  {
    "sessionId": "session_uuid", // Required for anonymous responses
    "metadata": {
      "timezone": "America/Mexico_City",
      "language": "es"
    }
  }
  ```
- **Respuesta 201**:
  ```json
  {
    "success": true,
    "data": {
      "id": "response_uuid",
      "surveyId": "survey_uuid",
      "userId": "user_uuid", // null for anonymous
      "sessionId": "session_uuid",
      "status": "in_progress",
      "startedAt": "2024-01-01T00:00:00Z",
      "progress": 0,
      "currentSection": 1,
      "totalSections": 3,
      "estimatedTimeRemaining": 900
    }
  }
  ```

**PUT `/responses/:id/questions/:questionId`**
- **Descripción**: Guarda la respuesta a una pregunta específica
- **Body**:
  ```json
  {
    "answer": "excellent", // For single choice
    "answerText": "Texto libre", // For text questions
    "answerNumeric": 8.5, // For numeric/rating questions
    "answerData": ["option1", "option2"], // For multiple choice
    "answerDate": "2024-01-01T00:00:00Z" // For date questions
  }
  ```

### 4.2 Consulta de Respuestas para Creadores

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/surveys/:id/responses` | Listar respuestas de encuesta | Sí | Creator, Admin |
| `GET` | `/surveys/:id/responses/export` | Exportar respuestas | Sí | Creator, Admin |
| `GET` | `/surveys/:id/responses/summary` | Resumen de respuestas | Sí | Creator, Admin |
| `DELETE` | `/responses/:id` | Eliminar respuesta específica | Sí | Creator, Admin |

---

## 5. Módulo de Análisis y Estadísticas

### 5.1 Análisis de Encuestas

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/surveys/:id/analytics` | Obtener análisis general | Sí | Creator, Admin |
| `GET` | `/surveys/:id/analytics/real-time` | Datos en tiempo real | Sí | Creator, Admin |
| `GET` | `/surveys/:id/analytics/questions` | Análisis por pregunta | Sí | Creator, Admin |
| `GET` | `/surveys/:id/analytics/demographics` | Análisis demográfico | Sí | Creator, Admin |
| `GET` | `/surveys/:id/analytics/trends` | Tendencias temporales | Sí | Creator, Admin |
| `PUT` | `/surveys/:id/analytics/refresh` | Recalcular estadísticas | Sí | Creator, Admin |

#### Detalles de endpoints de análisis:

**GET `/surveys/:id/analytics`**
- **Descripción**: Obtiene el análisis completo de una encuesta
- **Query Parameters**: 
  - `dateFrom`: Fecha inicio filtro (ISO 8601)
  - `dateTo`: Fecha fin filtro (ISO 8601)
  - `includeAbandoned`: Incluir respuestas abandonadas (boolean)
- **Respuesta 200**:
  ```json
  {
    "success": true,
    "data": {
      "surveyId": "uuid",
      "totalResponses": 1250,
      "completedResponses": 1100,
      "abandonedResponses": 150,
      "completionRate": 88.0,
      "averageTimeMinutes": 8.5,
      "responsesByDay": [
        {"date": "2024-01-01", "count": 45},
        {"date": "2024-01-02", "count": 67}
      ],
      "dropOffPoints": [
        {"sectionId": "uuid", "sectionTitle": "Datos Personales", "dropOffRate": 15.2}
      ],
      "lastCalculatedAt": "2024-01-01T00:00:00Z"
    }
  }
  ```

### 5.2 Visualización de Datos

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/surveys/:id/charts/completion` | Gráfico de finalización | Sí | Creator, Admin |
| `GET` | `/surveys/:id/charts/responses-time` | Gráfico de respuestas por tiempo | Sí | Creator, Admin |
| `GET` | `/questions/:id/charts/distribution` | Distribución de respuestas | Sí | Creator, Admin |
| `GET` | `/questions/:id/charts/correlation` | Análisis de correlación | Sí | Creator, Admin |

---

## 6. Módulo de Exportación

### 6.1 Gestión de Exportaciones

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `POST` | `/surveys/:id/exports` | Solicitar nueva exportación | Sí | Creator, Admin |
| `GET` | `/exports/:id` | Obtener estado de exportación | Sí | Creator, Admin |
| `GET` | `/exports/:id/download` | Descargar archivo exportado | Sí | Creator, Admin |
| `DELETE` | `/exports/:id` | Eliminar exportación | Sí | Creator, Admin |
| `GET` | `/users/me/exports` | Listar exportaciones del usuario | Sí | Creator, Admin |

#### Detalles de endpoints de exportación:

**POST `/surveys/:id/exports`**
- **Descripción**: Solicita una nueva exportación de datos
- **Body**:
  ```json
  {
    "format": "excel", // csv, excel, pdf, json
    "includeMetadata": true,
    "includeAbandoned": false,
    "dateFrom": "2024-01-01T00:00:00Z",
    "dateTo": "2024-12-31T23:59:59Z",
    "questions": ["uuid1", "uuid2"], // Optional: specific questions
    "options": {
      "includeCharts": true, // For excel/pdf
      "includeComments": true,
      "separateSheets": true // For excel
    }
  }
  ```
- **Respuesta 202**:
  ```json
  {
    "success": true,
    "data": {
      "id": "export_uuid",
      "status": "processing",
      "format": "excel",
      "requestedAt": "2024-01-01T00:00:00Z",
      "estimatedCompletionTime": "2024-01-01T00:05:00Z",
      "progress": 0
    }
  }
  ```

---

## 7. Módulo de Invitaciones

### 7.1 Gestión de Invitaciones

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `POST` | `/surveys/:id/invitations` | Enviar invitaciones | Sí | Creator, Admin |
| `GET` | `/surveys/:id/invitations` | Listar invitaciones | Sí | Creator, Admin |
| `PUT` | `/invitations/:id/resend` | Reenviar invitación | Sí | Creator, Admin |
| `DELETE` | `/invitations/:id` | Cancelar invitación | Sí | Creator, Admin |
| `POST` | `/invitations/:token/accept` | Aceptar invitación | No | Público |
| `POST` | `/invitations/:token/decline` | Rechazar invitación | No | Público |

#### Detalles de endpoints de invitaciones:

**POST `/surveys/:id/invitations`**
- **Descripción**: Envía invitaciones por email para encuesta privada
- **Body**:
  ```json
  {
    "emails": ["user1@example.com", "user2@example.com"],
    "message": "Te invito a participar en esta encuesta",
    "maxResponsesPerInvitation": 1,
    "expiresIn": 2592000 // 30 days in seconds
  }
  ```
- **Respuesta 201**:
  ```json
  {
    "success": true,
    "data": {
      "invitationsSent": 2,
      "invitationsCreated": [
        {
          "id": "invitation_uuid",
          "email": "user1@example.com",
          "token": "invitation_token",
          "status": "pending",
          "expiresAt": "2024-02-01T00:00:00Z"
        }
      ]
    }
  }
  ```

---

## 8. Módulo de Administración

### 8.1 Panel de Administración

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/admin/dashboard` | Dashboard de administración | Sí | Admin |
| `GET` | `/admin/users` | Gestión de usuarios | Sí | Admin |
| `GET` | `/admin/surveys` | Gestión de encuestas | Sí | Admin |
| `GET` | `/admin/system/health` | Estado del sistema | Sí | Admin |
| `GET` | `/admin/analytics/global` | Estadísticas globales | Sí | Admin |

### 8.2 Auditoría y Logs

| Método | Endpoint | Descripción | Auth | Roles |
|--------|----------|-------------|------|-------|
| `GET` | `/admin/audit-logs` | Logs de auditoría | Sí | Admin |
| `GET` | `/admin/audit-logs/:userId` | Logs de usuario específico | Sí | Admin |
| `GET` | `/admin/security/events` | Eventos de seguridad | Sí | Admin |
| `POST` | `/admin/security/alerts` | Configurar alertas | Sí | Admin |

---

## 9. Parámetros de Consulta Comunes

### 9.1 Paginación
- `page`: Número de página (default: 1)
- `limit`: Elementos por página (default: 20, max: 100)
- `sort`: Campo de ordenamiento (default: createdAt)
- `order`: Dirección de ordenamiento (asc/desc, default: desc)

### 9.2 Filtros Generales
- `search`: Búsqueda por texto libre
- `status`: Filtrar por estado
- `dateFrom`: Fecha inicio (ISO 8601)
- `dateTo`: Fecha fin (ISO 8601)
- `include`: Incluir relaciones (comma-separated)

### 9.3 Formatos de Respuesta
- `format`: Formato de respuesta (json, csv para algunos endpoints)
- `timezone`: Zona horaria para fechas (default: UTC)

---

## 10. Códigos de Estado HTTP

### 10.1 Respuestas Exitosas
- `200 OK`: Operación exitosa
- `201 Created`: Recurso creado exitosamente
- `202 Accepted`: Petición aceptada para procesamiento
- `204 No Content`: Operación exitosa sin contenido

### 10.2 Errores del Cliente
- `400 Bad Request`: Datos de entrada inválidos
- `401 Unauthorized`: No autenticado
- `403 Forbidden`: Sin permisos
- `404 Not Found`: Recurso no encontrado
- `409 Conflict`: Conflicto de datos (ej: email duplicado)
- `422 Unprocessable Entity`: Error de validación
- `429 Too Many Requests`: Rate limit excedido

### 10.3 Errores del Servidor
- `500 Internal Server Error`: Error interno del servidor
- `502 Bad Gateway`: Error de gateway
- `503 Service Unavailable`: Servicio no disponible
- `504 Gateway Timeout`: Timeout de gateway

---

## 11. Middleware y Seguridad

### 11.1 Autenticación JWT
- Header: `Authorization: Bearer <token>`
- Expiración: 1 hora (configurable)
- Refresh token: 30 días
- Algoritmo: RS256

### 11.2 Rate Limiting
- Usuarios autenticados: 1000 req/hora
- Usuarios anónimos: 100 req/hora
- Endpoints críticos: límites específicos

### 11.3 CORS
- Dominios permitidos: configurables por ambiente
- Métodos: GET, POST, PUT, DELETE, OPTIONS
- Headers: Content-Type, Authorization

### 11.4 Validación
- Sanitización de inputs
- Validación de tipos de datos
- Límites de tamaño de payload
- Protección contra inyección SQL y XSS