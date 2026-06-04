# Documentación del Proyecto - Plataforma de Certificación IDSA/BAIDATA

## Información General del Proyecto

**Nombre del Tema:** IDSA Certification  
**Versión:** 1.4  
**Autor:** CBT Comunicación y multimedia  
**Descripción:** Plataforma de certificación profesional en Data Spaces desarrollada para IDSA - BAIDATA  
**Tecnología:** WordPress Custom Theme con PHP, JavaScript, WebSockets, Stripe

---

## Resumen ejecutivo

Plataforma de certificación profesional para gestionar certificaciones, convocatorias, estudiantes, proveedores de formación, centros examinadores, exámenes online, pagos, apelaciones y emisión de certificados digitales.

El proyecto combina WordPress como base de gestión, un tema custom con lógica de negocio propia, CPTs y ACF para modelado del dominio, integración con Stripe para pagos y WebSockets para monitorización de exámenes en tiempo real.

## Stack tecnológico

- WordPress Custom Theme.
- PHP.
- JavaScript.
- WebSockets con Ratchet PHP.
- Stripe Payment Intents.
- Advanced Custom Fields.
- Composer.
- Bootstrap 5.
- jQuery.
- MediaRecorder API.

---

## 1. DESCRIPCIÓN GENERAL

Esta es una plataforma compleja de certificación profesional que permite:

- **Gestión de certificaciones** en espacios de datos (Data Spaces)
- **Registro de estudiantes** y proveedores de formación
- **Realización de exámenes online** con monitorización en tiempo real
- **Grabación de sesiones de examen** para verificación
- **Procesamiento de pagos** mediante Stripe
- **Gestión de convocatorias** (calls) de exámenes
- **Sistema de apelaciones** para preguntas de examen
- **Emisión de certificados** digitales

---

## 2. ARQUITECTURA DEL SISTEMA

### 2.1 Estructura de Carpetas Principal

```
wp-content/themes/idsa_certification/
├── ajax.php                          # Manejador central de peticiones AJAX
├── functions.php                     # Configuración principal del tema
├── style.css                         # Estilos principales
├── header.php / footer.php           # Plantillas base
├── front-page.php                    # Página de inicio
├── single-room.php                   # Sala de examen
├── websocket-server.php              # Servidor WebSocket para tiempo real
├── bd_emails.php                     # Sistema de emails
├── menu.php                          # Configuración de menús
│
├── certifications/                   # CPT Certificaciones
│   └── cert-functions.php
├── courses/                          # CPT Cursos
│   └── course-functions.php
├── calls/                            # CPT Convocatorias
│   └── calls-functions.php
├── exams/                            # CPT Exámenes
│   ├── exams-functions.php
│   └── exams_list.php
├── exam-room/                        # Salas de examen
│   └── exam_room-functions.php
├── exam-models/                      # Modelos de examen
│   └── exam-models-functions.php
├── questions/                        # CPT Preguntas
│   └── questions-functions.php
├── inscriptions/                     # Inscripciones y pagos
│   └── inscriptions-functions.php
├── vouchers/                         # Sistema de vouchers
│   └── vouchers-functions.php
├── appeals/                          # Sistema de apelaciones
│   └── appeals-functions.php
│
├── students/                         # Dashboard estudiantes
│   ├── student-dashboard.php
│   ├── student-exam-room.php
│   └── student-exam-room-online.php
├── tprovider/                        # Training Providers
│   ├── tprovider-functions.php
│   └── tprovider-dashboard.php
├── ecenter/                          # Examination Centers
│   ├── ecenter-functions.php
│   └── ecenter-exam-room.php
├── baidata/                          # Panel administración BAIDATA
│   ├── baidata-functions.php
│   ├── baidata-dashboard.php
│   ├── baidata-calls.php
│   ├── baidata-courses.php
│   ├── baidata-students.php
│   ├── baidata-questions.php
│   ├── baidata-payments.php
│   └── become_atp.php
│
├── stripe/                           # Integración Stripe
├── assets/                           # Recursos estáticos
└── vendor/                           # Dependencias Composer
```

---

## 3. CUSTOM POST TYPES (CPT)

### 3.1 Certifications (certifications)
**Propósito:** Gestionar las certificaciones disponibles

**Taxonomías:**
- `level` (Foundation, Qualification)
- `programme` (data-spaces-consultant, data-spaces-operator, data-spaces-developer)
- `certifying_entity`

**Campos ACF principales:**
- `status` (available, underpreparation, commingsoon)
- `home_card` (featured_1, featured_2, featured_3)
- `details_claim`, `details_subclaim`
- `details_image_consultant`, `details_image_operator`, `details_image_devs`
- `details_featureddetails` (repeater)
- `units` (repeater con title, description)
- `price`

### 3.2 Courses (courses)
**Propósito:** Cursos de formación ofrecidos por Training Providers

**Campos principales:**
- `certification` (relación con certificación)
- `training_provider` (relación con proveedor)
- `image`, `content`, `duration`
- `city`, `link`

### 3.3 Calls (calls)
**Propósito:** Convocatorias de exámenes

**Campos principales:**
- `exam_model` (modelo de examen a usar)
- `students` (array de usuarios inscritos)
- `seats` (plazas disponibles)
- `starting_date`, `ending_date`
- `status` (open, countdown, inprogress, close)
- `modality` (in-person, online)
- `examination_center` (relación)
- `exam_generated` (boolean)

**Estados del ciclo de vida:**
1. `open` - Abierta para inscripciones
2. `countdown` - Cuenta atrás de 30 segundos antes de empezar
3. `inprogress` - Examen en curso
4. `close` - Finalizada y calificada

### 3.4 Exam Models (exam_models)
**Propósito:** Plantillas de exámenes

**Campos principales:**
- `certification` (relación)
- `number_of_questions` (40 por defecto)
- `question_template` (easy, medium, hard counts)
- `unit_template` (repeater: unit, number_of_questions)
- `questions` (array de preguntas disponibles)

### 3.5 Questions (questions)
**Propósito:** Banco de preguntas

**Campos principales:**
- `question` (texto de la pregunta)
- `aditional_explanation`
- `question_image`
- `answers` (repeater: answer, answer_image, id)
- `correct_answer` (A, B, C, D)
- `level` (easy, medium, hard)
- `unit` (ID de unidad)
- `certification` (relación)

**Importación:** Sistema de importación masiva desde ZIP con CSV

### 3.6 Exams (exams)
**Propósito:** Exámenes individuales de estudiantes

**Campos principales:**
- `student` (ID de usuario)
- `call` (ID de convocatoria)
- `status` (missing, present, accepted, inprogress, finished)
- `questions` (repeater):
  - `question` (relación)
  - `answer` (A, B, C, D)
  - `later` (yes/no)
  - `appealed` (boolean)
- `calification` (puntuación final)
- `video` (URL de grabación)
- `student_id_check` (foto del DNI)

**Sistema de calificación:**
- Respuesta correcta: +1 punto
- Respuesta incorrecta: -0.25 puntos
- Sin respuesta: 0 puntos
- Aprobado: ≥70% de las preguntas

### 3.7 Exam Rooms (room)
**Propósito:** Salas virtuales de examen

**Campos principales:**
- `call` (ID de convocatoria)
- Título: código único de 12 caracteres

### 3.8 Payments (payments)
**Propósito:** Registro de pagos

**Campos principales:**
- `payment_intent`, `payment_intent_client_secret`
- `amount`, `status`
- `name`, `email`, `telephone`
- `company`, `vat`, `address`, `pc`, `city`, `country`
- `certification`, `call`
- `voucher`

### 3.9 Vouchers (vouchers)
**Propósito:** Códigos de descuento

**Campos principales:**
- `status` (pending, validated)
- `user` (email del usuario)

### 3.10 Appealings (appealings)
**Propósito:** Apelaciones de preguntas

**Campos principales:**
- `question`, `exam`, `question_index`
- `comments`

**Límite:** 3 apelaciones por examen

---

## 4. ROLES DE USUARIO

### 4.1 Student
**Capacidades:** Editor capabilities
**Funcionalidades:**
- Inscribirse en convocatorias
- Realizar pagos
- Realizar exámenes
- Ver resultados y certificados
- Apelar preguntas (máximo 3)

### 4.2 Training Provider
**Capacidades:** Editor capabilities
**Funcionalidades:**
- Gestionar cursos propios
- Ver certificaciones autorizadas
- Dashboard personalizado

### 4.3 Examination Center
**Capacidades:** Editor capabilities
**Funcionalidades:**
- Monitorizar exámenes en tiempo real
- Iniciar/detener exámenes
- Chat con estudiantes
- Ver grabaciones

### 4.4 Baidata
**Capacidades:** Editor capabilities
**Funcionalidades:**
- Gestión completa de la plataforma
- Gestión de convocatorias
- Gestión de preguntas
- Gestión de pagos
- Generación de exámenes

### 4.5 Administrator
**Capacidades:** Completas
**Acceso:** Panel de administración de WordPress

---

## 5. SISTEMA DE EXÁMENES

### 5.1 Flujo de Generación de Exámenes

1. **Creación de Call:**
   - Admin/Baidata crea una convocatoria
   - Asigna exam_model, fecha, centro de examen, plazas

2. **Inscripción de Estudiantes:**
   - Estudiantes se registran y pagan
   - Se añaden al campo `students` de la call

3. **Generación de Exámenes:**
   - Se ejecuta `handle_new_call_creation()`
   - Para cada estudiante se genera un examen único
   - Selección aleatoria de preguntas según template
   - Respeta distribución por nivel (easy/medium/hard)
   - Respeta distribución por unidad
   - Crea sala de examen (room) con código único

4. **Realización del Examen:**
   - Estudiante accede 60 min antes de la hora
   - Centro de examen inicia countdown (30 seg)
   - Examen dura 90 minutos
   - Respuestas se guardan en tiempo real vía AJAX

5. **Finalización:**
   - Centro cierra la convocatoria
   - Se calculan calificaciones automáticamente
   - Se envían resultados por email

### 5.2 Sistema de Monitorización en Tiempo Real

**Tecnología:** WebSocket (Ratchet PHP)

**Archivo:** `websocket-server.php`
**Puerto:** 8080

**Funcionalidades:**
- Sincronización de inicio de examen
- Actualización de estado de estudiantes
- Sistema de chat entre centro y estudiantes
- Notificaciones en tiempo real

**Mensajes WebSocket:**
- `start_exam` - Inicia el examen para todos
- Actualización de progreso de estudiantes

### 5.3 Sistema de Grabación

**Modalidad Online:**
- Grabación de video del estudiante
- Captura de foto del DNI
- Subida a servidor WordPress
- Almacenamiento en campo ACF `video`

**Función:** `handle_upload_recording()` en `ajax.php`

### 5.4 Sistema de Respuestas

**Guardado de respuestas:**
- AJAX: `save_exam_answer`
- Actualiza subcampo `answer` en repeater `questions`

**Marcado "para después":**
- AJAX: `update_later_status`
- Actualiza subcampo `later` en repeater

**Eliminación de respuesta:**
- AJAX: `delete_exam_answer`
- Vacía el campo `answer`

---

## 6. SISTEMA DE PAGOS (STRIPE)

### 6.1 Flujo de Pago

1. **Selección de Convocatoria:**
   - Usuario selecciona call desde frontend
   - Modal muestra detalles y formulario

2. **Creación de Payment Intent:**
   - AJAX: `execute_modal_function`
   - Crea PaymentIntent en Stripe
   - Precio + 21% IVA

3. **Registro de Pago:**
   - AJAX: `create_payment_entry`
   - Crea CPT payment con datos
   - Guarda client_secret

4. **Procesamiento:**
   - Stripe procesa el pago
   - Webhook actualiza estado
   - Si exitoso: inscribe usuario en call

5. **Inscripción Automática:**
   - Crea usuario si no existe
   - Envía email de bienvenida con reset password
   - Añade a campo `students` de la call
   - Envía email de confirmación de inscripción

### 6.2 Sistema de Vouchers

**Validación:**
- AJAX: `check_voucher`
- Verifica código, estado y email
- Aplica descuento si válido

**Actualización:**
- AJAX: `validate_voucher_status`
- Marca voucher como usado

---

## 7. SISTEMA DE EMAILS

**Archivo:** `bd_emails.php`

### 7.1 Emails Implementados

1. **Welcome Student:**
   - `bd_email_welcome_student($to, $name, $link)`
   - Enviado al crear cuenta
   - Incluye link de reset password

2. **Call Inscription:**
   - `bd_email_student_call_inscription($to, $name, $certification, $date, $modality)`
   - Confirmación de inscripción

3. **Exam Registration (Admin):**
   - `bd_email_exam_registration($admin_email, $name, $certification, $date, $modality)`
   - Notifica a BAIDATA de nueva inscripción

4. **ATP Registration:**
   - `bd_email_atp_registration($email, $full_name)`
   - Bienvenida a Training Provider

5. **ATP Application:**
   - `bd_email_atp_application($admin_email, $full_name, $email, $company)`
   - Notifica solicitud de ATP

**Formato:** HTML con estilos inline

---

## 8. AJAX ENDPOINTS

### 8.1 Certificaciones y Cursos

- `filter_certifications` - Filtrar certificaciones por programa
- `filter_courses` - Filtrar cursos por múltiples criterios
- `load_certification_data` - Cargar datos de certificación

### 8.2 Exámenes

- `get_exam_questions` - Obtener preguntas de examen
- `get_exam_question` - Obtener pregunta específica
- `save_exam_answer` - Guardar respuesta
- `delete_exam_answer` - Eliminar respuesta
- `update_later_status` - Marcar para después
- `update_exam_status` - Actualizar estado de examen
- `update_call_status` - Actualizar estado de convocatoria
- `get_end_date` / `set_end_date` - Gestión de tiempo

### 8.3 Apelaciones

- `submit_appeal` - Crear apelación de pregunta

### 8.4 Pagos e Inscripciones

- `create_payment_entry` - Registrar pago
- `execute_modal_function` - Crear Payment Intent
- `register_modal` - Cargar formulario de registro

### 8.5 Vouchers

- `check_voucher` - Validar voucher
- `validate_voucher_status` - Marcar como usado

### 8.6 Grabación

- `upload_recording` - Subir video de examen
- `save_exam_picture` - Guardar foto DNI

### 8.7 Monitorización

- `refresh_exam_data` - Actualizar datos de estudiantes en tiempo real

### 8.8 Training Providers

- `create_training_provider` - Registro de ATP

### 8.9 Login

- `custom_login` - Login personalizado

---

## 9. FUNCIONES AUXILIARES IMPORTANTES

### 9.1 Certificaciones

```php
get_certifications($programme_slug) // Obtener certificaciones filtradas
sort_certification_by_level($a, $b) // Ordenar por nivel
get_level_image($level) // Obtener imagen de nivel
get_certification_levels() // Obtener todos los niveles
get_certification_programmes() // Obtener todos los programas
get_authorised_certifications($tprovider_id) // Certs autorizadas para ATP
```

### 9.2 Exámenes

```php
get_exam_id_by_params($call_id, $student_id) // Obtener ID de examen
get_question($exam_id, $index) // Renderizar pregunta
get_exam_question_counts($exam_id) // Contar respuestas
get_califications_by_exam_id($exam_id) // Calcular calificación
get_califications_by_unit($exam_id, $unit_id) // Calificación por unidad
exam_result_by_exam_id($exam_id) // Passed/Failed
```

### 9.3 Convocatorias

```php
handle_new_call_creation($post_id, $post, $update) // Generar exámenes
student_register_to_call($call_id, $user_id) // Inscribir estudiante
call_availability_check($call_id) // Verificar plazas
```

### 9.4 Usuarios

```php
wp_unique_username($username) // Generar username único
```

---

## 10. SEGURIDAD

### 10.1 Restricciones de Acceso

- **Admin Area:** Solo administradores
- **Admin Bar:** Solo administradores
- **Comments:** Desactivados completamente
- **Posts:** Removidos del menú

### 10.2 AJAX Security

- Nonces para todas las peticiones AJAX
- Sanitización de inputs
- Verificación de permisos

### 10.3 Roles y Capacidades

- Roles personalizados con capacidades limitadas
- Redirección automática si no autorizado

---

## 11. INTEGRACIONES EXTERNAS

### 11.1 Stripe

**Archivos:**
- `/stripe/vendor/` - Librería Stripe PHP
- `/stripe/secrets.php` - Claves API

**Configuración:**
- Payment Intents API
- Webhooks para confirmación
- Moneda: EUR
- IVA: 21%

### 11.2 WebSockets (Ratchet)

**Dependencias:** Composer
- `ratchet/ratchet`
- `ratchet/pawl`

**Ejecución:**
```bash
php websocket-server.php
```

### 11.3 ACF (Advanced Custom Fields)

**Uso extensivo** para todos los CPT
- Campos personalizados
- Repeaters
- Relaciones entre posts
- Campos de usuario

---

## 12. FRONTEND

### 12.1 Estilos

**Framework:** Bootstrap 5
**Fuentes:**
- Roboto (texto)
- Bai Jamjuree (títulos)

**Colores principales:**
```css
--bs-primary: #711CA5 (morado)
--bs-dark: #2B2A2C
--azulOscuro: #1E285D
--azulSuave: #515587
--grisFondos: #F3F3F3
```

### 12.2 Páginas Principales

- **Front Page:** Listado de certificaciones y cursos
- **Archive Certifications:** Catálogo de certificaciones
- **Archive Courses:** Catálogo de cursos
- **Single Room:** Sala de examen
- **Student Dashboard:** Panel de estudiante
- **Training Provider Dashboard:** Panel de ATP
- **Baidata Dashboard:** Panel de administración

### 12.3 JavaScript

**Librerías:**
- jQuery
- Bootstrap 5
- WebSocket API nativa
- MediaRecorder API (grabación)

**Scripts personalizados:**
- `footer-scripts.php` - General
- `footer-scripts-exam.php` - Sala de examen
- `footer-scripts-students.php` - Dashboard estudiante
- `footer-scripts-tprovider.php` - Dashboard ATP
- `footer-scripts-baidata.php` - Dashboard BAIDATA

---

## 13. FLUJOS DE TRABAJO COMPLETOS

### 13.1 Flujo de Estudiante

1. **Registro:**
   - Navega a página de certificaciones
   - Selecciona certificación y convocatoria
   - Completa formulario de pago
   - Paga con Stripe
   - Recibe email de bienvenida
   - Establece contraseña

2. **Preparación:**
   - Login en `/student`
   - Ve convocatorias inscritas
   - Accede 60 min antes del examen

3. **Examen:**
   - Entra a sala de examen
   - Espera inicio por centro de examen
   - Countdown de 30 segundos
   - Realiza examen (90 minutos)
   - Puede marcar preguntas para después
   - Puede apelar hasta 3 preguntas
   - Sistema graba sesión (online)

4. **Resultados:**
   - Centro cierra convocatoria
   - Recibe calificación automática
   - Ve resultados en dashboard
   - Si aprobado: recibe certificado por email

### 13.2 Flujo de Examination Center

1. **Preparación:**
   - Login en sala de examen
   - Ve lista de estudiantes inscritos
   - Verifica presencia de estudiantes

2. **Durante el Examen:**
   - Inicia examen (countdown 30 seg)
   - Monitoriza progreso en tiempo real
   - Ve estado de cada estudiante
   - Puede chatear con estudiantes
   - Ve grabaciones en vivo (online)

3. **Finalización:**
   - Cierra convocatoria
   - Sistema calcula calificaciones
   - Revisa apelaciones si las hay

### 13.3 Flujo de Training Provider

1. **Registro:**
   - Completa formulario en `/become-atp`
   - BAIDATA revisa solicitud
   - Recibe aprobación

2. **Gestión:**
   - Login en dashboard
   - Gestiona cursos propios
   - Ve certificaciones autorizadas
   - Publica información de cursos

### 13.4 Flujo de BAIDATA Admin

1. **Gestión de Contenido:**
   - Crea/edita certificaciones
   - Importa preguntas desde ZIP
   - Crea modelos de examen
   - Autoriza Training Providers

2. **Gestión de Convocatorias:**
   - Crea nueva convocatoria
   - Asigna modelo de examen
   - Asigna centro de examen
   - Define plazas y fecha
   - Genera exámenes para inscritos

3. **Monitorización:**
   - Ve pagos en tiempo real
   - Gestiona vouchers
   - Revisa apelaciones
   - Genera certificados

---

## 14. BASE DE DATOS

### 14.1 Tablas WordPress Estándar

- `wp_posts` - Todos los CPT
- `wp_postmeta` - Campos ACF
- `wp_users` - Usuarios
- `wp_usermeta` - Meta de usuarios

### 14.2 Campos ACF Críticos

**Usuarios:**
- `certifications` (repeater: certification, certificate_url)

**Calls:**
- `students` (array de user IDs)
- `exam_generated` (boolean)

**Exams:**
- `questions` (repeater complejo)
- `calification` (calculada)

---

## 15. CONSIDERACIONES TÉCNICAS

Esta sección agrupa criterios de calidad, rendimiento, escalabilidad y mantenimiento del sistema.

### 15.1 Rendimiento

- Uso de `wp_reset_postdata()` después de queries
- Queries optimizadas con meta_query
- Carga condicional de scripts por rol

### 15.2 Escalabilidad

- Sistema de generación de exámenes aleatorios
- WebSocket para comunicación en tiempo real
- Almacenamiento de videos en uploads de WordPress

### 15.3 Mantenimiento

- Código modular por funcionalidad
- Funciones reutilizables
- Comentarios en español e inglés

### 15.4 Limitaciones Conocidas

- Máximo 3 apelaciones por examen
- Exámenes de 40 preguntas fijas
- Tiempo de examen: 90 minutos fijos
- WebSocket en puerto 8080 (requiere configuración servidor)

---

## 16. CONFIGURACIÓN REQUERIDA

### 16.1 Servidor

- PHP 7.4+
- MySQL 5.7+
- WordPress 6.0+
- Composer instalado
- Soporte para WebSockets
- SSL/HTTPS obligatorio (Stripe)

### 16.2 Plugins Requeridos

- Advanced Custom Fields PRO
- (Otros plugins según necesidad)

### 16.3 Configuración WordPress

```php
// wp-config.php
define('WP_MEMORY_LIMIT', '256M');
```

### 16.4 Configuración Stripe

- Crear cuenta Stripe
- Obtener claves API (test/live)
- Configurar webhooks
- Actualizar `/stripe/secrets.php`

### 16.5 WebSocket Server

```bash
# Iniciar servidor
cd wp-content/themes/idsa_certification
php websocket-server.php

# Mantener activo (usar supervisor o similar)
```

---

## 17. PRÓXIMOS PASOS Y MEJORAS POTENCIALES

### 17.1 Funcionalidades Pendientes

- Sistema de certificados PDF automáticos
- Dashboard de estadísticas para BAIDATA
- Exportación de resultados a Excel
- Sistema de recordatorios por email
- Integración con calendario

### 17.2 Optimizaciones

- Caché de queries frecuentes
- Compresión de videos
- CDN para assets estáticos
- Lazy loading de imágenes

### 17.3 Seguridad

- 2FA para administradores
- Logs de auditoría
- Backup automático de exámenes
- Encriptación de videos

---

## Resumen para CV

Diseño y desarrollo de plataforma de certificación profesional sobre WordPress con tema custom, CPTs, ACF, roles diferenciados, pagos con Stripe, generación de exámenes, monitorización online mediante WebSockets, grabación de sesiones, dashboards por perfil, sistema de apelaciones, vouchers y automatización de comunicaciones por email.

---

## 18. CONTACTO Y SOPORTE

**Desarrollador:** CBT Comunicación y multimedia  
**Cliente:** BAIDATA / IDSA  
**URL:** https://cbt.es

---

## 19. GLOSARIO

- **ATP:** Accredited Training Provider (Proveedor de Formación Acreditado)
- **Call:** Convocatoria de examen
- **CPT:** Custom Post Type
- **ACF:** Advanced Custom Fields
- **Exam Model:** Plantilla de examen con configuración de preguntas
- **Room:** Sala virtual de examen
- **Appeal:** Apelación de pregunta de examen
- **Voucher:** Código de descuento
- **Payment Intent:** Intención de pago en Stripe

---

**Última actualización:** Enero 2026  
**Versión del documento:** 1.0
