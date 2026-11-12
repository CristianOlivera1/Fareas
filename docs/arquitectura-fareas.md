# Arquitectura de Fareas: funcionamiento

Este documento explica el diagrama de arquitectura del sistema (versión corregida) y el recorrido de los datos desde que una persona llega a la puerta del aula hasta que se registra su asistencia.

## 1. Componentes

| Bloque | Qué es | Qué hace |
|---|---|---|
| Cámara Hikvision | Cámara IP de 4 MP | Mira la entrada del aula y entrega video por RTSP (1280 × 720, 15 cuadros/s, canal 102). |
| Switch PoE+ | Conmutador de red | Alimenta la cámara por el mismo cable de red (PoE) y transporta sus datos. |
| PC Servidor | Equipo que ejecuta todo el sistema | Aloja la API, la base de datos, los modelos de reconocimiento y el repetidor de video. |
| ↳ FastAPI | API REST (Python) | Reglas de asistencia, autenticación por rol, procesamiento de cada cuadro, WebSocket hacia el nodo y eventos hacia el panel. |
| ↳ PostgreSQL | Base de datos | 18 tablas: usuarios, cursos, grupos, bloques horarios, matrículas, plantillas faciales, asistencias y bitácora. Los embeddings se guardan en una columna `REAL[512]`. |
| ↳ Modelos ONNX | SCRFD + ArcFace | SCRFD detecta rostros; ArcFace (ResNet-50) los convierte en un vector de 512 números. Corren en CPU con onnxruntime. |
| ↳ go2rtc | Repetidor de video | Convierte el flujo RTSP de la cámara a WebRTC (con respaldo MJPEG) para verlo en el navegador casi sin retraso. |
| Router Wi-Fi | Red local | Une al servidor con el nodo de la puerta. |
| Nodo ESP32 | Microcontrolador en la puerta | Anillo de 16 LED WS2812B y un zumbador. Muestra el veredicto. |
| Navegador (Angular 21) | Cliente web | Panel de docente, administrador y estudiante. |
| Almacenamiento de fotos (opcional) | Cloudflare R2 | Guarda la fotografía de portada con URL firmada. No participa en el reconocimiento. |

## 2. Conexiones entre bloques

| Enlace | Protocolo | Observación |
|---|---|---|
| Cámara → Switch | RTSP sobre Ethernet, con alimentación PoE | Un solo cable para video y energía. |
| Switch → Servidor | LAN (Ethernet) | Red local, sin Internet. |
| Servidor → Router | LAN (red local) | |
| Router → ESP32 | Wi-Fi, **WebSocket** | No se usa MQTT. |
| Servidor ↔ Navegador | HTTP (REST + SSE) | REST para consultas y acciones; SSE para eventos en vivo. |
| Servidor → Navegador (video) | WebRTC, mediante go2rtc | Aparte de HTTP. |
| Servidor → R2 (opcional) | HTTPS | Solo fotos de portada. |

## 3. Recorrido de un ingreso

1. **Captura.** La cámara envía video RTSP al servidor a través del switch.
2. **Muestreo.** El servidor toma cuadros a una frecuencia configurada de unos 3 por segundo; el resto lo descarta.
3. **Detección.** SCRFD localiza el rostro de mayor área y cinco puntos de referencia. Se descartan rostros menores de 60 píxeles y de perfil.
4. **Alineación y extracción.** Con los cinco puntos se alinea el rostro a 112 × 112 píxeles y ArcFace produce un vector de 512 dimensiones. Se promedian los de los últimos tres cuadros.
5. **Identificación.** Se compara por coseno contra las plantillas de los matriculados en el bloque vigente del aula. Se acepta a un estudiante solo si cumple a la vez:
   - similitud ≥ 0,55 (τ);
   - ventaja de al menos 0,06 sobre el segundo candidato (δ);
   - el mismo mejor candidato en 2 cuadros consecutivos (N).
   Mientras no se cumpla, el veredicto es «identificando» y no se muestra ningún nombre.
6. **Reglas de asistencia.** La sesión del bloque se abre 15 minutos antes del inicio. Si el estudiante está matriculado en ese grupo, la primera marca queda como *asistió* (hasta 10 min después del inicio) o *tardanza* (después). Si es un estudiante conocido pero de otro grupo, el acceso se deniega. Al cierre del bloque, los matriculados sin marca quedan como *falta*.
7. **Señalización en la puerta.** El servidor envía el veredicto por WebSocket al ESP32:

   | Veredicto | LED | Sonido |
   |---|---|---|
   | Asistió | Verde | 1 pitido |
   | Tardanza | Amarillo | 2 pitidos |
   | Acceso denegado | Rojo | Tono sostenido |
   | Sin clase o no identificado | Azul | Silencio |

8. **Panel en vivo.** El servidor publica el evento por SSE; el panel dibuja un recuadro sobre el video WebRTC con el color del veredicto y actualiza el registro de actividad.
9. **Registro y alertas.** La marca se guarda en PostgreSQL con bitácora de auditoría. Se calcula el porcentaje acumulado de inasistencia: aviso a partir de 20 % y notificación de inhabilitación por encima de 30 %.

## 4. Enrolamiento (previo al ingreso)

Desde el cliente web, el estudiante o el administrador sube de 3 a 5 fotografías de frente y el consentimiento queda registrado con fecha. El servidor valida la calidad (un solo rostro, mínimo 90 píxeles, confianza ≥ 0,6, consistencia entre fotos ≥ 0,40), guarda solo el promedio normalizado como plantilla y rechaza la plantilla si se parece en 0,60 o más a la de otra cuenta activa. No se conservan las imágenes de reconocimiento, solo el vector.

## 5. Decisiones de diseño que explican el diagrama

- **Todo en un solo servidor local.** Monolito modular: un único proceso de servidor y sin servicios externos de reconocimiento. Los datos biométricos no salen de la institución.
- **Solo CPU.** Los modelos preentrenados corren con onnxruntime sin GPU. Es la razón por la que el sistema procesa unos 0,7 cuadros/s en el equipo de desarrollo frente a los 3 configurados, y por la que se recomienda un servidor dedicado.
- **WebSocket para el nodo.** Es una conexión persistente de baja latencia en la que el servidor empuja el veredicto sin que el ESP32 consulte. El nodo se identifica con credenciales y reporta un latido cada 30 s.
- **SSE para el panel y WebRTC para el video.** Los eventos son pequeños y unidireccionales, y el video necesita un canal propio con latencia sub-segundo.
- **Control de acceso por rol.** Administrador, docente y estudiante ven y hacen cosas distintas en el cliente web.

## 6. Qué dice y qué no dice el diagrama

El diagrama no muestra el envío de correos (avisos de seguridad) ni el planificador de sesiones, que viven dentro de FastAPI. Tampoco representa el simulador del nodo usado en las pruebas automatizadas.
