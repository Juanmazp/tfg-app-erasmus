# Product Backlog

Épicas e historias del proyecto. Entre paréntesis, el nivel de prioridad: básico (B), medio (M) o avanzado (A).

## Historias de usuario

### E1. Cuenta y perfil de estudiante
- HU-01 Registro con correo electrónico (B)
- HU-02 Inicio y cierre de sesión (B)
- HU-03 Recuperación de contraseña (B)
- HU-04 Verificación con correo universitario (B, opcional)
- HU-05 Creación y edición del perfil de estudiante (B)
- HU-06 Consulta del perfil de otro estudiante (B)

### E2. Estancias y agrupación automática
- HU-07 Alta de una estancia Erasmus (B)
- HU-08 Edición y cancelación de una estancia (B)
- HU-09 Incorporación automática al grupo de la ciudad de origen (B)
- HU-10 Consulta de estudiantes con mi mismo origen y destino (B)
- HU-11 Incorporación automática al grupo de cohorte (B)
- HU-12 Incorporación automática al grupo de la ciudad de destino (B)
- HU-13 Aviso y salida automática de los grupos al terminar la estancia (B)
- HU-14 Lista de miembros del grupo (B)

### E3. Comunicación en grupo
- HU-15 Envío de mensajes de texto en el chat de grupo (B)
- HU-16 Envío de imágenes en el chat (B)
- HU-17 Mensajes privados entre estudiantes (B)
- HU-18 Creación de encuestas en el grupo (B)
- HU-19 Votación en encuestas (B)
- HU-20 Notificación de nuevos miembros (B)
- HU-21 Notificación de nuevos mensajes (B)
- HU-22 Traducción automática de mensajes (A)

### E4. Privacidad y moderación
- HU-23 Salida voluntaria de un grupo (B)
- HU-24 Bloqueo de usuarios (B)
- HU-25 Reporte de usuarios (B)
- HU-26 Gestión de reportes desde un panel de administración (A)
- HU-27 Detección automática de spam (A)
- HU-28 Rol de embajador por ciudad (A)

### E5. Planes geolocalizados
- HU-29 Creación de un plan (M)
- HU-30 Sugerencia de estudiantes cercanos a los que invitar (M)
- HU-31 Mapa de planes públicos cercanos (M)
- HU-32 Filtrado de planes (M)
- HU-33 Envío de invitaciones a un plan (M)
- HU-34 Solicitud para unirse a un plan (M)
- HU-35 Aceptación o rechazo de invitaciones y solicitudes (M)
- HU-36 Chat temporal del plan (M)
- HU-37 Cierre automático del chat del plan (M)

### E6. Valoraciones y álbumes compartidos
- HU-38 Valoración de un plan tras el evento (M)
- HU-39 Valoración de los participantes de un plan (M)
- HU-40 Subida de fotos y vídeos al álbum (M)
- HU-41 Descarga de contenido del álbum (M)
- HU-42 Consulta de los álbumes de planes pasados (M)

### E7. Asistente de viaje con IA
- HU-43 Consulta al asistente sobre alojamiento (A)
- HU-44 Consulta sobre SIM y roaming (A)
- HU-45 Consulta sobre transporte desde el aeropuerto (A)
- HU-46 Consulta sobre trámites y documentos (A)
- HU-47 Recomendación de aplicaciones útiles en la ciudad (A)
- HU-48 Respuestas basadas en fuentes locales (A)
- HU-49 Aviso de respuesta no verificada (A)
- HU-50 Cálculo del presupuesto mensual en la ciudad (A)
- HU-51 Comparación del presupuesto con la beca Erasmus (A)

### E8. Modo seguridad
- HU-52 Compartir ubicación en tiempo real con amigos elegidos (A)
- HU-53 Aviso a los contactos si no se llega a tiempo (A)

### E9. Recomendaciones e integraciones externas
- HU-54 Recomendación de planes según intereses (A)
- HU-55 Recomendación de personas afines (A)
- HU-56 Consulta del tiempo en el destino (A)
- HU-57 Consulta de eventos de la ciudad (A)
- HU-58 Enlaces a plataformas de alojamiento (A)

### E10. Uso sin conexión y multiidioma
- HU-59 Consulta de contenido sin conexión (A)
- HU-60 Cambio de idioma de la interfaz (A)

## Historias técnicas
- HT-01 Configuración del repositorio y del tablero en GitHub Projects
- HT-02 Elección de la arquitectura y del stack tecnológico
- HT-03 Diseño del modelo de datos
- HT-04 Configuración de la base de datos
- HT-05 Pipeline de integración continua
- HT-06 Configuración de los entornos de desarrollo y producción
- HT-07 Estructura base de la aplicación móvil y navegación
- HT-08 Despliegue del backend
- HT-09 Tratamiento de datos personales conforme al RGPD
- HT-10 Autenticación segura con tokens y contraseñas cifradas
- HT-11 Servicio de envío de correos
- HT-12 Algoritmo de emparejamiento por origen, destino y fechas
- HT-13 Tareas programadas de caducidad
- HT-14 Catálogo de ciudades y universidades
- HT-15 Mensajería en tiempo real
- HT-16 Almacenamiento de archivos multimedia
- HT-17 Servicio de notificaciones push
- HT-18 Integración con una API de traducción
- HT-19 Control de acceso por roles
- HT-20 Integración con un servicio de mapas
- HT-21 Consultas geoespaciales por distancia
- HT-22 Gestión de permisos de ubicación
- HT-23 Integración con un modelo de lenguaje
- HT-24 Base de conocimiento por niveles
- HT-25 Pipeline RAG: indexado, embeddings y recuperación
- HT-26 Fuente de datos de coste de vida
- HT-27 Evaluación de la calidad de las respuestas del asistente
- HT-28 Seguimiento de ubicación en segundo plano
- HT-29 Motor de recomendación
- HT-30 Integración con APIs de tiempo y eventos
- HT-31 Caché local y sincronización
- HT-32 Internacionalización de la interfaz
