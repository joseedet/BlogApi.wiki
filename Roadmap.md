📘 ROADMAP – BlogApi
Este documento define el plan de desarrollo por fases para BlogApi, priorizando estabilidad, arquitectura limpia, seguridad y escalabilidad.
Cada fase representa un bloque de trabajo autónomo y progresivo.

🚀 FASE 1 — Estabilidad y Base Técnica (Backend Core)
Objetivo: dejar el backend sólido, coherente y sin deudas técnicas.

🔹 1.1. Revisión de módulos existentes
Revisar ComentarioService, PostService, UsuarioService

Revisar repositorios y sus interfaces

Revisar DTOs y modelos

Revisar sanitización de contenido

🔹 1.2. Unificación arquitectónica
Asegurar consistencia en nombres de servicios/repositorios

Asegurar que todos los servicios usan DI correctamente

Eliminar código duplicado o legacy

Revisar excepciones y manejo de errores

🔹 1.3. Seguridad básica
Revisar permisos en endpoints

Revisar sanitización HTML

Revisar autenticación JWT

Revisar políticas de autorización

🗨️ FASE 2 — Comentarios y Notificaciones
Objetivo: completar el flujo de interacción entre usuarios y autores.

🔹 2.1. Comentarios
Moderación (aprobado / rechazado)

Listado de comentarios pendientes

Paginación en comentarios

Validaciones adicionales

🔹 2.2. Notificaciones
Endpoint para marcar como leídas

Endpoint para obtener no leídas

Paginación

Mejorar payload de SignalR

Añadir reconexión automática (cuando haya frontend)

📧 FASE 3 — Emails (pendiente de VPS)
Objetivo: activar el sistema de comunicación externa.

🔹 3.1. Configuración SMTP real
Configurar servidor SMTP en VPS

Probar EmailService con SMTP real

Endpoint de prueba de email

🔹 3.2. Plantillas HTML
Crear plantillas definitivas

Añadir variables dinámicas

Añadir logs detallados

🔹 3.3. Seguridad de correo
Configurar SPF

Configurar DKIM

Configurar DMARC

📝 FASE 4 — Posts, Categorías y Tags (SEO y contenido)
Objetivo: mejorar la experiencia del lector y el SEO.

🔹 4.1. Posts
Posts relacionados

Posts más vistos

Posts más comentados

Contador de visitas

Slug único

Búsqueda por título/contenido

Filtros por categoría, fecha, autor

🔹 4.2. Categorías y Tags
Slugs

Contador de posts

Orden personalizado

👤 FASE 5 — Usuarios y Perfil
Objetivo: permitir a los usuarios gestionar su cuenta.

🔹 5.1. Perfil
Actualizar perfil

Cambiar contraseña

Subir avatar

🔹 5.2. Recuperación de contraseña
Requiere email (fase 3)

Token temporal

Endpoint para reset

🔹 5.3. Verificación de email
Requiere SMTP

Token de verificación

🛠️ FASE 6 — Panel Admin
Objetivo: dar herramientas de administración.

🔹 6.1. Estadísticas
Posts más vistos

Comentarios recientes

Actividad de usuarios

🔹 6.2. Configuración
Configuración general del blog

Configuración de email

Configuración de seguridad

🔹 6.3. Logs
Logs de sistema

Logs de email

Logs de actividad

⚡ FASE 7 — Optimización y Escalabilidad
Objetivo: preparar el proyecto para producción real.

🔹 7.1. Rendimiento
Caché para posts populares

Caché para categorías/tags

Compresión Gzip

Revisión de índices SQL

🔹 7.2. Seguridad avanzada
Rate limiting

Bloqueo por intentos fallidos

Revisar CORS

Revisar headers de seguridad

🔹 7.3. Tests
Tests unitarios de servicios

Tests de integración de endpoints

Tests de carga (opcional)

🌐 FASE 8 — Despliegue en VPS
Objetivo: poner BlogApi en producción.

🔹 8.1. Infraestructura
Nginx como reverse proxy

HTTPS con Certbot

Firewall (UFW)

Systemd para servicio persistente

🔹 8.2. Logs y monitoreo
Logs en disco

Rotación de logs

Supervisión básica

🔹 8.3. Backups
Backups automáticos de BD

Backups del proyecto

🎯 Estado actual
EmailService migrado a SMTP ✔

ComentarioService corregido y compilando ✔

Roadmap definido ✔