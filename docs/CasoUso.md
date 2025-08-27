# PulseSurvey - Documentación Técnica

## 5. Casos de Uso

Continuamos con el quinto documento: **Casos de Uso**

Este documento define todos los casos de uso del sistema PulseSurvey, organizados por actores y módulos funcionales, incluyendo flujos principales, alternativos, precondiciones, postcondiciones y criterios de aceptación.

---

## Actores del Sistema

### Actores Principales
- **Usuario Anónimo**: Persona que responde encuestas sin registro
- **Usuario Registrado**: Usuario con cuenta que puede responder encuestas
- **Creador de Encuestas**: Usuario que puede crear y gestionar encuestas
- **Administrador**: Usuario con permisos completos del sistema

### Actores Secundarios
- **Sistema de Email**: Para envío de notificaciones y verificaciones
- **Sistema de Análisis**: Para procesamiento de estadísticas
- **Sistema de Archivos**: Para gestión de exportaciones y archivos

---

## 1. Módulo de Gestión de Usuarios

### CU-001: Registrar Usuario

**Actor Principal**: Usuario Anónimo  
**Stakeholder**: Sistema, Usuario  
**Precondiciones**: 
- El usuario tiene acceso a internet
- El email no está registrado previamente

**Flujo Principal**:
1. El usuario accede a la página de registro
2. El sistema muestra el formulario de registro
3. El usuario ingresa sus datos (email, contraseña, nombre, apellido)
4. El usuario selecciona el tipo de cuenta (Creator por defecto)
5. El usuario acepta términos y condiciones
6. El usuario envía el formulario
7. El sistema valida los datos ingresados
8. El sistema verifica que el email no exista
9. El sistema encripta la contraseña
10. El sistema crea la cuenta de usuario
11. El sistema envía email de verificación
12. El sistema redirige al dashboard con mensaje de verificación pendiente

**Flujos Alternativos**:
- **3a**: Datos inválidos
  - 3a.1: El sistema muestra errores de validación
  - 3a.2: El usuario corrige los datos
  - 3a.3: Continúa en paso 6
- **8a**: Email ya registrado
  - 8a.1: El sistema muestra error "Email ya registrado"
  - 8a.2: El sistema sugiere "¿Olvidaste tu contraseña?"
  - 8a.3: Regresa al paso 3

**Postcondiciones**: 
- Usuario creado en estado "pendiente de verificación"
- Email de verificación enviado
- Usuario autenticado temporalmente

**Criterios de Aceptación**:
- La contraseña debe tener mínimo 8 caracteres
- El email debe ser válido y único
- Se debe enviar email de verificación en menos de 30 segundos
- El usuario debe poder acceder al dashboard inmediatamente

---

### CU-002: Autenticar Usuario

**Actor Principal**: Usuario Registrado  
**Stakeholder**: Sistema, Usuario  
**Precondiciones**: 
- El usuario tiene una cuenta registrada
- El usuario conoce sus credenciales

**Flujo Principal**:
1. El usuario accede a la página de login
2. El sistema muestra el formulario de autenticación
3. El usuario ingresa email y contraseña
4. El usuario envía el formulario
5. El sistema valida las credenciales
6. El sistema verifica que la cuenta esté activa
7. El sistema genera token JWT
8. El sistema registra el login en auditoría
9. El sistema redirige al dashboard

**Flujos Alternativos**:
- **5a**: Credenciales incorrectas
  - 5a.1: El sistema muestra error "Credenciales inválidas"
  - 5a.2: El sistema incrementa contador de intentos fallidos
  - 5a.3: Regresa al paso 3
- **5b**: Múltiples intentos fallidos (5 intentos)
  - 5b.1: El sistema bloquea temporalmente la cuenta (15 minutos)
  - 5b.2: El sistema envía notificación de seguridad por email
- **6a**: Cuenta desactivada
  - 6a.1: El sistema muestra mensaje "Cuenta desactivada"
  - 6a.2: El sistema ofrece opción de contactar soporte

**Postcondiciones**: 
- Usuario autenticado en el sistema
- Token JWT válido generado
- Sesión activa iniciada

---

### CU-003: Verificar Email

**Actor Principal**: Usuario Registrado  
**Stakeholder**: Sistema, Usuario  
**Precondiciones**: 
- Usuario registrado con email pendiente de verificación
- Token de verificación válido

**Flujo Principal**:
1. El usuario recibe email con enlace de verificación
2. El usuario hace clic en el enlace
3. El sistema valida el token de verificación
4. El sistema verifica que el token no haya expirado
5. El sistema marca el email como verificado
6. El sistema actualiza el estado del usuario
7. El sistema muestra mensaje de confirmación
8. El sistema redirige al dashboard

**Flujos Alternativos**:
- **3a**: Token inválido
  - 3a.1: El sistema muestra error "Enlace inválido"
  - 3a.2: El sistema ofrece reenviar verificación
- **4a**: Token expirado
  - 4a.1: El sistema muestra error "Enlace expirado"
  - 4a.2: El sistema ofrece generar nuevo enlace

**Postcondiciones**: 
- Email del usuario verificado
- Usuario con acceso completo al sistema

---

## 2. Módulo de Gestión de Encuestas

### CU-004: Crear Encuesta

**Actor Principal**: Creador de Encuestas  
**Stakeholder**: Sistema, Creador  
**Precondiciones**: 
- Usuario autenticado con rol Creator o Admin
- Usuario tiene permisos para crear encuestas

**Flujo Principal**:
1. El usuario accede a la página "Nueva Encuesta"
2. El sistema muestra el formulario de creación
3. El usuario ingresa información básica (título, descripción)
4. El usuario configura opciones generales (pública/privada, anónima, etc.)
5. El usuario establece fechas de inicio y fin (opcional)
6. El usuario guarda la encuesta
7. El sistema valida los datos
8. El sistema genera código único para la encuesta
9. El sistema crea la encuesta en estado "borrador"
10. El sistema redirige al constructor de encuestas

**Flujos Alternativos**:
- **7a**: Datos inválidos
  - 7a.1: El sistema muestra errores de validación
  - 7a.2: El usuario corrige los errores
  - 7a.3: Continúa en paso 6
- **3a**: Usuario cancela creación
  - 3a.1: El sistema pregunta confirmación
  - 3a.2: El sistema descarta cambios y redirige

**Postcondiciones**: 
- Encuesta creada en estado borrador
- Código único generado
- Usuario redirigido al constructor

**Criterios de Aceptación**:
- El título debe tener entre 3 y 255 caracteres
- El código único debe ser alfanumérico de 8 caracteres
- La encuesta debe estar asociada al usuario creador
- Se debe poder configurar la encuesta antes de publicar

---

### CU-005: Construir Encuesta

**Actor Principal**: Creador de Encuestas  
**Stakeholder**: Sistema, Creador  
**Precondiciones**: 
- Encuesta existente en estado borrador
- Usuario es propietario de la encuesta o Admin

**Flujo Principal**:
1. El usuario accede al constructor de encuestas
2. El sistema muestra la interfaz de construcción
3. El usuario crea secciones de la encuesta
4. El usuario agrega preguntas a las secciones
5. El usuario configura cada pregunta (tipo, opciones, validaciones)
6. El usuario ordena preguntas y secciones
7. El usuario guarda cambios
8. El sistema valida la estructura de la encuesta
9. El sistema guarda los cambios
10. El sistema actualiza la vista previa

**Flujos Alternativos**:
- **8a**: Estructura inválida
  - 8a.1: El sistema muestra errores específicos
  - 8a.2: El usuario corrige los errores
  - 8a.3: Continúa en paso 7
- **5a**: Configuración de pregunta inválida
  - 5a.1: El sistema muestra errores de validación
  - 5a.2: El usuario ajusta la configuración

**Postcondiciones**: 
- Encuesta estructurada y configurada
- Cambios guardados en el sistema
- Vista previa actualizada

**Criterios de Aceptación**:
- Debe permitir mínimo 1 sección con 1 pregunta
- Máximo 50 secciones por encuesta
- Máximo 200 preguntas por encuesta
- Debe soportar todos los tipos de pregunta definidos
- Cambios deben guardarse automáticamente cada 30 segundos

---

### CU-006: Publicar Encuesta

**Actor Principal**: Creador de Encuestas  
**Stakeholder**: Sistema, Creador  
**Precondiciones**: 
- Encuesta en estado borrador
- Encuesta tiene al menos una pregunta
- Usuario es propietario o Admin

**Flujo Principal**:
1. El usuario solicita publicar la encuesta
2. El sistema valida que la encuesta esté completa
3. El sistema verifica configuraciones obligatorias
4. El sistema muestra resumen antes de publicar
5. El usuario confirma la publicación
6. El sistema cambia estado a "activa"
7. El sistema genera URL pública
8. El sistema envía notificaciones si están configuradas
9. El sistema muestra opciones para compartir

**Flujos Alternativos**:
- **2a**: Encuesta incompleta
  - 2a.1: El sistema muestra lista de elementos faltantes
  - 2a.2: El usuario completa elementos pendientes
- **5a**: Usuario cancela publicación
  - 5a.1: La encuesta permanece en borrador

**Postcondiciones**: 
- Encuesta activa y disponible públicamente
- URL pública generada
- Notificaciones enviadas

**Criterios de Aceptación**:
- Solo encuestas válidas pueden publicarse
- La URL debe ser accesible inmediatamente
- Debe generar código QR automáticamente
- No se puede despublicar accidentalmente

---

## 3. Módulo de Participación en Encuestas

### CU-007: Responder Encuesta

**Actor Principal**: Usuario Anónimo / Usuario Registrado  
**Stakeholder**: Sistema, Usuario, Creador de Encuesta  
**Precondiciones**: 
- Encuesta publicada y activa
- Usuario tiene enlace o código de acceso

**Flujo Principal**:
1. El usuario accede a la encuesta mediante enlace o código
2. El sistema verifica que la encuesta esté disponible
3. El sistema muestra información de la encuesta
4. El usuario inicia la participación
5. El sistema crea registro de respuesta
6. El sistema muestra la primera sección/pregunta
7. El usuario responde las preguntas
8. El sistema valida cada respuesta
9. El usuario navega entre secciones
10. El usuario completa todas las secciones obligatorias
11. El usuario envía la encuesta completa
12. El sistema procesa y guarda las respuestas
13. El sistema actualiza estadísticas en tiempo real
14. El sistema muestra página de agradecimiento

**Flujos Alternativos**:
- **2a**: Encuesta no disponible
  - 2a.1: El sistema muestra mensaje de error apropiado
  - 2a.2: El sistema sugiere contactar al creador
- **8a**: Respuesta inválida
  - 8a.1: El sistema muestra error de validación
  - 8a.2: El usuario corrige la respuesta
- **7a**: Usuario abandona encuesta
  - 7a.1: El sistema guarda progreso parcial
  - 7a.2: El sistema permite reanudar más tarde (si está configurado)
- **4a**: Encuesta requiere invitación
  - 4a.1: El sistema solicita token de invitación
  - 4a.2: El sistema valida el token

**Postcondiciones**: 
- Respuesta completa registrada
- Estadísticas actualizadas
- Usuario en página de agradecimiento

**Criterios de Aceptación**:
- Debe funcionar en dispositivos móviles y desktop
- Respuestas deben guardarse progresivamente
- Tiempo límite debe respetarse si está configurado
- Validaciones deben ejecutarse en tiempo real
- Debe mostrar progreso visual

---

### CU-008: Reanudar Encuesta

**Actor Principal**: Usuario Anónimo / Usuario Registrado  
**Stakeholder**: Sistema, Usuario  
**Precondiciones**: 
- Respuesta parcial existente
- Encuesta permite reanudar
- Usuario tiene forma de identificarse (sesión/login)

**Flujo Principal**:
1. El usuario accede nuevamente a la encuesta
2. El sistema identifica al usuario (sesión o login)
3. El sistema detecta respuesta parcial existente
4. El sistema pregunta si desea continuar o empezar de nuevo
5. El usuario elige continuar
6. El sistema carga las respuestas guardadas
7. El sistema posiciona al usuario en la pregunta siguiente
8. El usuario continúa respondiendo
9. Sigue flujo normal de CU-007

**Flujos Alternativos**:
- **5a**: Usuario elige empezar de nuevo
  - 5a.1: El sistema confirma que se perderán respuestas
  - 5a.2: El sistema reinicia la participación
- **3a**: No se detecta respuesta parcial
  - 3a.1: Continúa como nueva participación

**Postcondiciones**: 
- Usuario continúa desde donde se quedó
- Respuestas anteriores preservadas

---

## 4. Módulo de Análisis y Reportes

### CU-009: Visualizar Resultados en Tiempo Real

**Actor Principal**: Creador de Encuestas  
**Stakeholder**: Sistema, Creador  
**Precondiciones**: 
- Encuesta publicada con respuestas
- Usuario es propietario o Admin
- Encuesta configurada para mostrar resultados

**Flujo Principal**:
1. El usuario accede a la sección de análisis
2. El sistema carga estadísticas actualizadas
3. El sistema muestra métricas principales
4. El sistema presenta gráficos y visualizaciones
5. El usuario filtra datos por fechas o criterios
6. El sistema actualiza visualizaciones
7. El usuario explora análisis por pregunta
8. El sistema muestra distribuciones de respuestas

**Flujos Alternativos**:
- **2a**: Sin respuestas disponibles
  - 2a.1: El sistema muestra mensaje informativo
  - 2a.2: El sistema sugiere estrategias de promoción
- **5a**: Filtros no devuelven datos
  - 5a.1: El sistema muestra mensaje "Sin datos para filtros"
  - 5a.2: El sistema sugiere ajustar filtros

**Postcondiciones**: 
- Usuario visualiza análisis actualizado
- Datos filtrados según criterios seleccionados

**Criterios de Aceptación**:
- Los datos deben actualizarse cada 30 segundos
- Debe mostrar mínimo: total respuestas, tasa de finalización, tiempo promedio
- Gráficos deben ser interactivos
- Debe permitir exportar visualizaciones

---

### CU-010: Exportar Datos de Encuesta

**Actor Principal**: Creador de Encuestas  
**Stakeholder**: Sistema, Creador  
**Precondiciones**: 
- Encuesta con respuestas
- Usuario es propietario o Admin

**Flujo Principal**:
1. El usuario solicita exportación de datos
2. El sistema muestra opciones de exportación
3. El usuario selecciona formato (Excel, CSV, PDF)
4. El usuario configura opciones específicas
5. El usuario confirma la exportación
6. El sistema inicia procesamiento asíncrono
7. El sistema muestra progreso de exportación
8. El sistema completa el archivo
9. El sistema notifica al usuario
10. El usuario descarga el archivo

**Flujos Alternativos**:
- **6a**: Error en procesamiento
  - 6a.1: El sistema notifica el error
  - 6a.2: El sistema ofrece reintentar
- **4a**: Exportación de gran volumen
  - 4a.1: El sistema advierte sobre tiempo de procesamiento
  - 4a.2: El sistema ofrece notificación por email

**Postcondiciones**: 
- Archivo de exportación generado
- Usuario notificado de completación
- Archivo disponible para descarga

**Criterios de Aceptación**:
- Debe soportar mínimo 10,000 respuestas
- Archivos deben expirar después de 7 días
- Debe incluir metadatos de exportación
- Proceso debe ser cancelable

---

## 5. Módulo de Colaboración

### CU-011: Enviar Invitaciones

**Actor Principal**: Creador de Encuestas  
**Stakeholder**: Sistema, Creador, Invitados  
**Precondiciones**: 
- Encuesta configurada como privada
- Usuario es propietario o Admin

**Flujo Principal**:
1. El usuario accede a gestión de invitaciones
2. El sistema muestra interfaz de invitaciones
3. El usuario ingresa lista de emails
4. El usuario personaliza mensaje de invitación
5. El usuario configura límites de respuesta
6. El usuario envía invitaciones
7. El sistema valida emails
8. El sistema genera tokens únicos por invitación
9. El sistema envía emails personalizados
10. El sistema registra invitaciones enviadas

**Flujos Alternativos**:
- **7a**: Emails inválidos
  - 7a.1: El sistema muestra emails con errores
  - 7a.2: El usuario corrige emails
- **9a**: Error en envío de email
  - 9a.1: El sistema reintenta envío
  - 9a.2: El sistema marca invitaciones fallidas

**Postcondiciones**: 
- Invitaciones enviadas a emails válidos
- Tokens únicos generados
- Registro de invitaciones creado

**Criterios de Aceptación**:
- Debe validar formato de emails
- Máximo 500 invitaciones por lote
- Tokens deben expirar según configuración
- Debe permitir reenvío de invitaciones

---

## 6. Módulo de Administración

### CU-012: Gestionar Usuarios (Admin)

**Actor Principal**: Administrador  
**Stakeholder**: Sistema, Administrador, Usuarios  
**Precondiciones**: 
- Usuario autenticado con rol Admin

**Flujo Principal**:
1. El administrador accede al panel de usuarios
2. El sistema muestra lista de usuarios
3. El administrador busca/filtra usuarios
4. El administrador selecciona usuario
5. El administrador realiza acción (editar, desactivar, etc.)
6. El sistema solicita confirmación si es destructiva
7. El administrador confirma la acción
8. El sistema ejecuta la acción
9. El sistema registra en auditoría
10. El sistema notifica al administrador

**Flujos Alternativos**:
- **5a**: Acción no permitida
  - 5a.1: El sistema muestra error de permisos
- **7a**: Administrador cancela
  - 7a.1: El sistema cancela la operación

**Postcondiciones**: 
- Acción ejecutada sobre usuario
- Cambio registrado en auditoría
- Administrador notificado de resultado

---

### CU-013: Monitorear Sistema (Admin)

**Actor Principal**: Administrador  
**Stakeholder**: Sistema, Administrador  
**Precondiciones**: 
- Usuario autenticado con rol Admin

**Flujo Principal**:
1. El administrador accede al panel de monitoreo
2. El sistema muestra métricas del sistema
3. El administrador revisa estadísticas globales
4. El administrador identifica posibles problemas
5. El administrador puede configurar alertas
6. El sistema actualiza métricas en tiempo real

**Flujos Alternativos**:
- **4a**: Se detectan problemas críticos
  - 4a.1: El sistema muestra alertas prominentes
  - 4a.2: El sistema sugiere acciones correctivas

**Postcondiciones**: 
- Administrador informado del estado del sistema
- Alertas configuradas si es necesario

---

## 7. Casos de Uso del Sistema

### CU-014: Procesar Análisis Automático

**Actor Principal**: Sistema de Análisis  
**Stakeholder**: Sistema, Creadores  
**Precondiciones**: 
- Encuestas activas con respuestas nuevas

**Flujo Principal**:
1. El sistema detecta nuevas respuestas
2. El sistema programa recálculo de estadísticas
3. El sistema procesa análisis en background
4. El sistema actualiza métricas de la encuesta
5. El sistema actualiza gráficos y visualizaciones
6. El sistema notifica cambios significativos

**Postcondiciones**: 
- Estadísticas actualizadas
- Visualizaciones refrescadas
- Notificaciones enviadas si aplica

---

### CU-015: Limpiar Datos Expirados

**Actor Principal**: Sistema  
**Stakeholder**: Sistema  
**Precondiciones**: 
- Archivos de exportación o datos temporales expirados

**Flujo Principal**:
1. El sistema ejecuta tarea programada
2. El sistema identifica archivos expirados
3. El sistema elimina archivos caducados
4. El sistema limpia registros huérfanos
5. El sistema actualiza estadísticas de almacenamiento

**Postcondiciones**: 
- Archivos expirados eliminados
- Espacio de almacenamiento liberado
- Sistema optimizado

---

## 8. Matriz de Trazabilidad

| Caso de Uso | Requerimientos Funcionales | Entidades del ERD |
|-------------|---------------------------|-------------------|
| CU-001 | Registro de usuarios, Verificación email | USERS, AUDIT_LOGS |
| CU-002 | Autenticación JWT, Auditoría | USERS, AUDIT_LOGS |
| CU-003 | Verificación email | USERS |
| CU-004 | Crear encuestas, Códigos únicos | SURVEYS, USERS |
| CU-005 | Constructor encuestas | SURVEYS, SURVEY_SECTIONS, QUESTIONS |
| CU-006 | Publicar encuestas | SURVEYS |
| CU-007 | Responder encuestas | SURVEY_RESPONSES, QUESTION_RESPONSES |
| CU-008 | Reanudar respuestas | SURVEY_RESPONSES |
| CU-009 | Análisis tiempo real | SURVEY_ANALYTICS |
| CU-010 | Exportar datos | EXPORTS |
| CU-011 | Invitaciones | SURVEY_INVITATIONS |
| CU-012 | Gestión usuarios | USERS, AUDIT_LOGS |
| CU-013 | Monitoreo sistema | AUDIT_LOGS, Sistema |
| CU-014 | Procesamiento automático | SURVEY_ANALYTICS |
| CU-015 | Limpieza automática | EXPORTS, Sistema |

---

## 9. Criterios de Aceptación Globales

### Performance
- Tiempo de carga de páginas: < 3 segundos
- Tiempo de respuesta API: < 500ms (95% de requests)
- Actualización tiempo real: < 30 segundos

### Usabilidad
- Compatible con navegadores modernos (Chrome, Firefox, Safari, Edge)
- Responsive design para móviles y tablets
- Accesibilidad WCAG 2.1 AA

### Seguridad
- Autenticación JWT segura
- Validación de datos en cliente y servidor
- Protección contra ataques comunes (XSS, CSRF, SQL Injection)
- Auditoría completa de acciones críticas

### Disponibilidad
- Uptime: 99.9%
- Backup automático diario
- Recuperación ante desastres: < 4 horas