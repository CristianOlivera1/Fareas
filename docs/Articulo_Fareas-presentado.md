# Sistema de asistencia universitaria con reconocimiento facial e IoT: validación técnica

**University attendance system with facial recognition and IoT: technical validation**

**Revista de Investigación — UNAMBA**  
ISSN: 2955-8646 (en línea) / 2709-8990 (impresa)  
Universidad Nacional Micaela Bastidas de Apurímac — Vicerrectorado de Investigación — Perú  
Vol. X, Núm. X (2026) — Publicado: DD/MM/AAAA  
DOI: https://doi.org/10.57166/micaela.vX.nX.2026  
Páginas: XX–XX | Recibido: DD/MM/AAAA | Aceptado: DD/MM/AAAA

**Autores (datos pendientes en el original):**

- ORCID iD: 0000-0000-0000-0000 | Nombre Apellido-Paterno Apellido-Materno, afiliación institucional completa, correo institucional.
- ORCID iD: 0000-0000-0000-0000 | Nombre Apellido-Paterno Apellido-Materno, afiliación institucional completa, correo institucional.
- ORCID iD: 0000-0000-0000-0000 | Nombre Apellido-Paterno Apellido-Materno, afiliación institucional completa, correo institucional.

![Fotografía del prototipo y equipo](fareas_assets/media/image2.jpeg)

![Fotografía de la validación](fareas_assets/media/image3.jpeg)

# 1. Resumen
Objetivo. Desarrollar y validar técnicamente un sistema de control de asistencia basado en reconocimiento facial e Internet de las Cosas (IoT) para las aulas de la Facultad de Ingeniería Informática y Sistemas de la Universidad Nacional Micaela Bastidas de Apurímac, con la finalidad de automatizar el registro de asistencia de los estudiantes y favorecer la trazabilidad del registro y la protección de los datos biométricos; se espera además reducir el tiempo de llamado de lista, efecto que no se midió. Metodología. Investigación tecnológica aplicada bajo el enfoque de ciencia del diseño (Design Science Research). Se definieron 35 requerimientos funcionales y se desarrolló un sistema web con Angular, FastAPI y PostgreSQL, integrado con reconocimiento facial mediante SCRFD y ArcFace (512 dimensiones), que procesa video RTSP de una cámara IP en CPU y comunica el resultado mediante un nodo ESP32 en el acceso al aula. La evaluación incluyó pruebas automatizadas, mediciones de latencia y un piloto con 20 estudiantes. Resultados principales. Se aprobaron 544 de 547 pruebas automatizadas. Un cuadro se procesó con una mediana de 1,35 s (199 ms en la mejor de 11 corridas). En el piloto se reconoció a los 20 estudiantes y se rechazaron 2 intentos impostores (resultado exploratorio); el veredicto tardó de 4 a 8 s y la docente calificó el panel con 87,5 de 100. Conclusión principal. El sistema implementa los 35 requerimientos funcionales y opera solo con CPU, pero necesita un servidor dedicado.

Palabras clave: asistencia automatizada; reconocimiento facial; Internet de las cosas; ArcFace

# 2. Abstract
Objective. To develop and technically validate an attendance control system based on face recognition and the Internet of Things (IoT) for the classrooms of the Faculty of Computer Engineering and Systems of the Micaela Bastidas National University of Apurímac, in order to automate student attendance recording and to support record traceability and biometric data protection; a reduction in roll-call time is also expected, an effect that was not measured. Methodology. Applied technological research under the Design Science Research approach. Thirty-five functional requirements were defined and a web system was developed with Angular, FastAPI and PostgreSQL, integrated with face recognition through SCRFD and ArcFace (512 dimensions); it processes the RTSP video of an IP camera on a CPU and reports the result through an ESP32 node at the classroom entrance. Evaluation included automated tests, latency measurements and a pilot with 20 students. Key findings. 544 of 547 automated tests passed. A frame was processed in a median of 1.35 s (199 ms in the best of 11 runs). In the pilot, all 20 students were recognized and 2 impostor attempts were rejected (an exploratory result); the verdict took 4 to 8 s and the teacher rated the panel 87.5 out of 100. Main conclusion. The system implements the 35 functional requirements and runs on a CPU only, but it needs a dedicated server.

Keywords: automated attendance; face recognition; Internet of Things; ArcFace

# 3. Introducción
Controlar la asistencia es una tarea cotidiana de la gestión académica universitaria, pero no es menor: sirve para seguir de cerca al estudiante y para cumplir las normas de la institución. Credé et al. (2010), en un metaanálisis, encontraron que asistir a clases se asocia de forma consistente con un mejor rendimiento académico. En la Universidad Nacional Micaela Bastidas de Apurímac (UNAMBA), además, el registro tiene efectos administrativos y académicos, ya que el Reglamento General Académico fija condiciones sobre las inasistencias y la evaluación de los estudiantes (Consejo Universitario de la UNAMBA, 2019). El pase de lista manual, sin embargo, resta tiempo a la clase, permite registros indebidos (por ejemplo, que un compañero responda por otro) y hace difícil detectar a tiempo las faltas acumuladas.

Los modelos de reconocimiento facial profundo convierten cada rostro en un vector que se compara con otro por similitud: ArcFace logra esa separación con un margen angular (Deng et al., 2022), SCRFD ubica los rostros en imágenes y video con bajo costo (Guo et al., 2021) y las revisiones del área confirman su madurez (Wang & Deng, 2021). Aplicado a la asistencia, Alhanaee et al. (2021) entrenaron tres redes convolucionales preentrenadas con datos propios mediante aprendizaje por transferencia, y Widyani et al. (2026) combinaron MTCNN y ArcFace en una escuela secundaria y reportaron 92,86 % de exactitud y 4,76 % de falsa aceptación. En el Perú, Rojas Alza et al. (2023) propusieron un control de asistencia del personal de la Universidad Nacional de Trujillo con redes neuronales, y Reyes Campos et al. (2023) alcanzaron cerca de 88 % de exactitud en un control de accesos con redes convolucionales y 450 imágenes por persona. Sus resúmenes se centran en el modelo de reconocimiento y no detallan las condiciones de prueba, las reglas académicas ni la protección de datos. Queda abierto, por tanto, cómo conectar el reconocimiento con las condiciones académicas y operativas de cada institución.

Identificar bien a un estudiante no basta. El sistema debe verificar la matrícula en el curso y el grupo vigentes, aplicar las reglas de asistencia, dejar registros auditables y mostrar el resultado en la puerta sin demora, bajo la normativa peruana de datos personales (Ley N.° 29733, 2011; Decreto Supremo N.° 016-2024-JUS, 2024). Este trabajo propone un sistema que reúne esas piezas (reconocimiento facial, reglas académicas y un nodo IoT en la entrada del aula) sobre infraestructura local, sin servicios externos de reconocimiento ni procesadores gráficos. Su aporte es tecnológico y se evalúa en cuatro planos: la validación funcional, el rendimiento, el desempeño biométrico con estudiantes y el funcionamiento conjunto de los componentes en el aula.

El objetivo fue diseñar, desarrollar y evaluar técnicamente un sistema de control de asistencia basado en reconocimiento facial e Internet de las Cosas (IoT) para las aulas de la Facultad de Ingeniería Informática y Sistemas de la UNAMBA. Para ello se especificaron los requerimientos, se implementó el procesamiento facial en CPU, se integraron las reglas de asistencia y la señalización con un nodo ESP32, y se evaluó el sistema con pruebas automatizadas, mediciones de rendimiento y un piloto con 20 estudiantes. La reducción del tiempo de llamado de lista se plantea como una finalidad esperada, no como un resultado demostrado.

# 4. Metodología
## 4.1. Tipo y diseño de la investigación
El estudio fue aplicado, cuantitativo y descriptivo: produjo y evaluó un artefacto (el sistema) y describió su funcionamiento con indicadores medibles. Se siguió la investigación en ciencia del diseño (Hevner et al., 2004) con las seis actividades de Peffers et al. (2007): identificación del problema, definición de objetivos, diseño y desarrollo, demostración, evaluación y comunicación.

## 4.2. Requerimientos
Los requerimientos se obtuvieron del análisis de la operación académica de la facultad y del Reglamento General Académico (cursos, grupos paralelos, bloques por aula, tolerancia de diez minutos y límite de 30 % de inasistencias; Consejo Universitario de la UNAMBA, 2019, arts. 74 y 75), y se formalizaron en 35 requerimientos funcionales (RF-01 a RF-35) agrupados en seis módulos: administración e infraestructura, estudiante y docente, procesamiento de imágenes, lógica de negocio y alertas, nodo IoT y trazabilidad. Las restricciones de diseño fueron: ejecución local en CPU, sin servicios de reconocimiento externos, sin entrenamiento de modelos y con un único proceso de servidor.

## 4.3. Diseño de la interfaz y del prototipo
El diseño de la interfaz se desarrolló mediante un prototipo de alta fidelidad en Figma (Figura 1), previo a la implementación del sistema web, con el propósito de definir y verificar la navegación, la disposición de los elementos y los principales flujos de interacción. El prototipo comprendió las interfaces de inicio de sesión, panel de control, horarios, grupos, docentes, aulas, estudiantes, usuarios, enrolamiento facial, feriados y perfil.

Para organizar la interfaz se aplicó el diseño atómico (*Atomic Design*), que estructura los componentes en átomos, moléculas, organismos y plantillas de página (Kurniawan, 2024). Esta organización permitió reutilizar elementos visuales, combinarlos en componentes mayores y mantener una presentación coherente entre módulos; luego se trasladó a Angular mediante componentes autónomos, estilos globales y una organización modular, lo que facilita el mantenimiento y la consistencia visual.

**Figura 1.** *Prototipo de la interfaz del sistema en Figma.*

![Figura del artículo](fareas_assets/media/image4.png)

## 4.4. Arquitectura del sistema
El sistema es una aplicación cliente-servidor de monolito modular: un cliente web de una sola página en Angular 21 y una API REST en FastAPI (Python 3.13) con acceso asíncrono a PostgreSQL 17 mediante SQLModel y control de acceso por rol (administrador, docente y estudiante). La cámara IP Hikvision de 4 MP, alimentada por PoE+, entrega por RTSP un flujo de 1280 × 720 píxeles a 15 cuadros por segundo (canal 102); el servidor lo procesa, registra la asistencia y comunica el veredicto al nodo de la puerta por WebSocket (Fette & Melnikov, 2011) y al panel web por eventos del servidor. El esquema relacional tiene 18 tablas; los embeddings se guardan en una columna REAL\[512\] y la similitud se calcula en NumPy. La Figura 2 muestra la arquitectura.

**Figura 2.** *Arquitectura general del sistema.*

![Figura del artículo](fareas_assets/media/image5.png)

## 4.5. Canal de reconocimiento facial
El canal de visión usa modelos preentrenados en formato ONNX ejecutados en CPU con onnxruntime, como es habitual en el reconocimiento facial profundo (Wang & Deng, 2021); no se entrenó ningún modelo, y el “aprendizaje” del sistema es el enrolamiento de cada estudiante. Cada cuadro pasa por cuatro etapas:

1.  Detección. Un detector SCRFD (Guo et al., 2021) localiza los rostros y estima cinco puntos de referencia. La imagen se reescala conservando su proporción hasta un lado máximo de 640 píxeles, con dimensiones múltiplos de 32.

2.  Alineación. Los cinco puntos definen una transformación de similitud hacia la plantilla canónica de 112 × 112 píxeles.

3.  Extracción. Un modelo ArcFace con backbone ResNet-50 entrenado con WebFace600K, subconjunto depurado de WebFace260M (Deng et al., 2022; Zhu et al., 2021), produce un vector de 512 dimensiones normalizado en norma L2.

4.  Identificación. La similitud entre el vector observado q y la plantilla t de cada estudiante candidato es el coseno, que al estar normalizados equivale al producto punto:

$$s(q,t) = q.t\ \ \ \ \ \ \ \ \ (1)$$

Un rostro se acepta como el estudiante i cuando se cumplen simultáneamente tres condiciones:

$$s_{i} \geq \tau\ \  \land \ \ s_{i} - \ \max_{j \neq i}\ s_{j}\ \  \geq \ \ \delta\ \  \land \ \ \ \ n_{i}\ \  \geq \ \ N\ \ \ \ \ \ \ \ \ (2)$$

donde τ es el umbral de similitud (0,55), δ el margen respecto del segundo mejor candidato (0,06) y $n_{i}$ el número de cuadros consecutivos en que i fue el mejor candidato, que debe alcanzar $N = 2$ (unos 0,7 s a 3 cuadros por segundo). El vector observado es el promedio normalizado de los embeddings de los últimos tres cuadros, y la ventana se reinicia si la similitud con el promedio previo es menor de 0,45 (otra persona). Solo se analiza el rostro de mayor área y se descartan los de lado menor a 60 píxeles y los de perfil (desviación de la nariz mayor al 50 % de la distancia interocular); mientras tanto, el veredicto es «identificando» y no revela ninguna identidad.

Los umbrales (τ, δ, N, la ventana de tres cuadros y los valores de enrolamiento de 0,40 y 0,60) se fijaron durante el desarrollo con valores habituales de ArcFace y pruebas con la cámara real, no mediante una calibración formal con datos independientes, y no se modificaron con los datos del piloto.

La galería se mantiene en memoria y la búsqueda se restringe primero a los matriculados en el bloque vigente del aula; si el rostro es de un estudiante conocido, pero no matriculado en ese bloque, el veredicto es acceso denegado.

## 4.6. Enrolamiento y protección de datos biométricos
Para enrolarse, cada estudiante aporta de tres a cinco fotografías de frente y da su consentimiento expreso, obligatorio y registrado con fecha. El sistema descarta las fotos sin exactamente un rostro, con rostro menor de 90 píxeles, baja confianza (< 0,6), cabeza girada o inclinada o desenfocadas; comprueba su consistencia mutua (similitud mínima de 0,40) y conserva solo el promedio normalizado como plantilla, según el esquema de centroide (Widyani et al., 2026). Si esa plantilla se parece en 0,60 o más a la de otra cuenta activa, rechaza el enrolamiento e indica la cuenta coincidente. La fotografía de portada se guarda en almacenamiento privado con URL firmada, ambos datos se eliminan con una sola operación y las acciones sensibles quedan en una bitácora de auditoría, en línea con la minimización y los derechos de cancelación de la normativa peruana (Ley N.° 29733, 2011; Decreto Supremo N.° 016-2024-JUS, 2024).

## 4.7. Reglas de asistencia
Cada bloque horario genera una sesión que el planificador abre 15 minutos antes de su inicio y cierra al finalizar el bloque. La primera identificación válida del estudiante en la sesión se clasifica como:

$$
\text{estado} =
\begin{cases}
\text{asistió}, & t \leq t_0 + 10\ \text{min} \\
\text{tardanza}, & t_0 + 10\ \text{min} < t \leq t_f \\
\text{falta}, & \text{sin marca al cierre}
\end{cases} \qquad (3)
$$

donde t es la hora de la marca, t₀ la de inicio y $t_{f}$ la de fin del bloque; las marcas son únicas por estudiante y sesión, y al cierre se generan las faltas de los matriculados sin marca. El porcentaje acumulado de inasistencia es:

$$P = \frac{F}{S} \times 100\ \ \ \ \ \ \ \ \ (4)$$

con F las faltas no justificadas y S las sesiones válidas realizadas. Se avisa cuando P ≥ 20 % y se notifica la inhabilitación cuando P \> 30 %, una vez por nivel y con al menos cuatro sesiones realizadas; los umbrales de 10 minutos y de 30 % provienen del Reglamento (Consejo Universitario de la UNAMBA, 2019, arts. 74 y 75) y son configurables. Los docentes pueden rectificar estados y registrar justificaciones, con motivo obligatorio y bitácora.

## 4.8. Señalización en la puerta y monitoreo en vivo
El nodo de la puerta es un ESP32 con un anillo de 16 LED WS2812B y un zumbador activo. Recibe el veredicto por WebSocket y lo muestra con el semáforo del sistema: verde y un pitido (asistió), amarillo y dos pitidos (tardanza), rojo y tono sostenido (acceso denegado) y azul en silencio (sin clase o rostro no identificado).

El panel de monitoreo muestra el video de la cámara con latencia sub-segundo mediante WebRTC, servido por un repetidor de video local que convierte el flujo RTSP (con respaldo MJPEG), y dibuja sobre él un recuadro con esquinas cuyo color corresponde al veredicto vigente.

## 4.9. Procedimiento y plan de evaluación
La evaluación distinguió cuatro tipos de validación: (1) la funcional, que contrasta los 35 requerimientos con la funcionalidad y con pruebas automatizadas de la API y del cliente; (2) la de rendimiento, que mide la latencia de detección, extracción, búsqueda y cuadro completo sobre 40 cuadros con rostro del video de demostración, en varias corridas; (3) la biométrica, en un piloto con estudiantes, donde se calculan las tasas de aceptación verdadera (TAR), de falsa aceptación (FAR) y de falso rechazo (FRR) con intervalos de Wilson al 95 %:

$$FAR = \frac{FA}{I},\ \ FRR = \frac{FR}{G} = 1 - TAR\ \ \ \ \ \ \ \ (5)$$

donde FA son las aceptaciones erróneas de intentos impostores (I) y FR los rechazos de intentos genuinos (G); y (4) la operativa, que comprueba el funcionamiento conjunto de cámara, servidor, red, nodo ESP32 y panel en el aula, con la lista manual de la docente como verdad de terreno, la Escala de Usabilidad del Sistema (SUS; 0 a 100, media de referencia de 68; Lewis, 2018) aplicada a la docente y un cuestionario de percepción de seis ítems para los estudiantes. Los hallazgos se organizan según ISO/IEC 25010:2023 (International Organization for Standardization & International Electrotechnical Commission [ISO/IEC], 2023).

# 5. Resultados
## 5.1. Validación funcional
Para verificar el sistema se partió de los 35 requerimientos funcionales (RF-01 a RF-35), formulados conforme a las prácticas de ingeniería de requisitos (ISO/IEC/IEEE, 2018), y a cada uno se le asignó la funcionalidad que lo implementaba y una prueba automatizada o una verificación funcional documentada. Por módulo: administración e infraestructura (RF-01 a RF-10, RF-34, RF-35), con pruebas de catálogo, matrícula, calendario y parámetros; estudiante y docente (RF-11 a RF-16), con autenticación, portal, rectificación y reportes; procesamiento de imágenes (RF-17 a RF-20), con pruebas de visión sobre modelos reales; lógica de negocio y alertas (RF-21 a RF-26, RF-32), con ventana de asistencia, sesiones, inhabilitación y bitácora; y nodo IoT (RF-27 a RF-29, RF-33), con WebSocket y simulador y, en el piloto, con el nodo físico.

Aquí una «prueba» es un caso individual (función de pytest o caso de Vitest); los archivos se cuentan aparte. En una corrida completa del 28 de octubre de 2026 sobre la versión final se ejecutaron 547 pruebas (403 del servidor, en 44 archivos, y 144 del cliente, en 33) y 544 se aprobaron; ninguna se omitió. Las tres que no pasaron fueron dos pruebas de WebSocket que usan un dispositivo de ejemplo (esp32-lab305) ausente en la base de datos del entorno y una de reportes por docente cuya causa no se investigó; ninguna pertenece al reconocimiento facial.

Las verificaciones técnicas también llevaron a modificar el diseño: el detector YOLO previsto al inicio se reemplazó por SCRFD (Guo et al., 2021) y se recalibraron los parámetros de decisión del reconocimiento, basado en representaciones de tipo ArcFace (Deng et al., 2022), y la regla de tardanza. Esto es evidencia de verificación técnica; no demuestra por sí sola que los requerimientos funcionen en condiciones reales, para lo cual se recurre a la evaluación biométrica y a la validación operativa que siguen.

## 5.2. Evaluación de rendimiento
La medición de 40 cuadros con rostro del video de demostración se repitió en 11 corridas consecutivas con la configuración final (cuatro hilos por modelo y sin espera activa), en el mismo portátil que ejecutó el piloto: Lenovo LOQ con Intel Core i5-12450HX (8 núcleos, 12 hilos), 16 GB de RAM y Windows 11; el reconocimiento usó solo la CPU y no la GPU RTX 3050 del equipo. En cada corrida se calcularon la mediana y el percentil 95 de los 40 cuadros; la Tabla 1 resume las 11 con la mediana de sus medianas y su rango (Figura 3a). El equipo no se aisló (el servidor, OneDrive, el navegador y el editor corrían a la vez), de modo que las cifras reflejan un uso realista y no el mejor caso.

**Tabla 1  
***Latencias del canal de reconocimiento con la configuración final (11 corridas de 40 cuadros, solo CPU)*

| **Etapa** | **Mediana de las medianas por corrida (ms)** | **Rango entre corridas (ms)** |
|----------------------------------------------------|------------------|-----------------------|
| Detección facial (SCRFD)                           | 221,0            | 77,7 – 244,9          |
| Extracción de embedding (ArcFace R50)              | 1 115,5          | 117,0 – 1 304,1       |
| Búsqueda entre 5 000 plantillas                    | 1,9              | 1,4 – 2,0             |
| Cuadro completo (detección, extracción y búsqueda) | 1 346,6          | 198,6 – 1 572,3       |

***Nota.*** Elaboración propia. Cuadros de 720 × 1280 píxeles. Todas las filas usan el mismo criterio: estadístico por corrida sobre los 40 cuadros y luego mediana y rango de las 11 corridas. «Cuadro completo» es la suma de las tres etapas medidas sobre el mismo cuadro; por eso su mediana (1 346,6 ms) es cercana a la suma de las medianas de las filas anteriores (1 338,4 ms).

El cuadro completo tomó una mediana de 1,35 s (unos 0,7 cuadros por segundo; detección 221,0 ms, extracción 1 115,5 ms y búsqueda 1,9 ms) y solo una corrida (198,6 ms) estuvo por debajo de los 333 ms que corresponderían a los 3 cuadros por segundo configurados, por lo que el sistema no sostiene esa frecuencia de forma estable en este equipo. Estas cifras corresponden a la configuración ya optimizada; la mejora de la optimización se midió aparte, en una sola sesión (defecto 3 de la subsección siguiente), y no es comparable en valor absoluto porque el rendimiento del equipo cambió entre sesiones. La búsqueda entre 5 000 plantillas tomó menos de 2 ms; esta cifra mide solo la comparación de embeddings, no el tiempo total de identificación.

## 5.3. Defectos detectados durante la validación
La integración con la cámara real permitió corregir cuatro defectos: (1) la inversión de puntos de referencia faciales, solucionada mediante una prueba de regresión; (2) la inestabilidad del reconocimiento, mejorada con el margen δ, promedios de embeddings y confirmación en N cuadros; (3) la espera activa de los hilos, cuya mediana del cuadro completo bajó de 1 115 a 157 ms en una prueba controlada de 48 cuadros. Sin embargo, mediciones posteriores registraron 1,3 s por cuadro, por lo que la mejora es relativa a esa sesión; y (4) la exposición anticipada de identidades, corregida para ocultar nombres durante la identificación. También se ajustaron el reescalado, los umbrales y la reproducción del video.

## 5.4. Evaluación biométrica en el piloto
La población fueron los 26 estudiantes matriculados en el grupo de un curso de la docente asesora. Se incluyó a quienes asistieron a la sesión y firmaron el consentimiento informado, y se excluyó a quienes no lo firmaron. El muestreo fue no probabilístico por conveniencia: participaron los 20 que aceptaron (77 %) y no se calculó un tamaño muestral, porque el piloto es exploratorio. Solo ellos se enrolaron (tres a cinco fotografías) y cada uno pasó una vez por la puerta al ingresar (20 intentos genuinos). Los dos intentos impostores los hicieron personas no enroladas del personal de la facultad disponible ese día (docentes, administrativos o auxiliares); su número reducido condiciona la precisión de la FAR. Se usaron τ = 0,55, δ = 0,06 y N = 2; los datos se analizaron con códigos y solo se guardaron valores de similitud. Los resultados se muestran en la Tabla 2.

**Tabla 2  
***Desempeño de reconocimiento en el piloto*

| **Indicador** | **Resultado** |
|---|---|
| Participantes enrolados (de 26 estudiantes del grupo) | 20 |
| Intentos genuinos (G) / impostores (I) | 20 / 2 |
| Tasa de aceptación verdadera (TAR) | 100 % (20/20) |
| Tasa de falso rechazo (FRR) | 0 % (0/20) |
| Tasa de falsa aceptación (FAR) | 0 % (0/2) |
| Tiempo hasta el veredicto en la puerta (rango observado) | 4–8 s |

***Nota.*** Elaboración propia, con la Ecuación 5 y los parámetros indicados. Los intervalos de confianza de Wilson al 95 % se muestran en la Figura 3b. Con 2 intentos impostores el resultado es exploratorio.

Con solo dos intentos impostores, el límite superior del intervalo de la FAR llega a 65,8 % (Figura 3b): el resultado no demuestra que la falsa aceptación sea nula. Con 20 intentos genuinos, la TAR es de al menos 83,9 % con 95 % de confianza (la FRR va de 0 a 16,1 %). El tiempo de 4 a 8 s supera los cerca de 0,7 s previstos y es del orden de lo esperable con los 1,35 s por cuadro (Tabla 1).

**Figura 3.** *Resultados cuantitativos: (a) mediana y percentil 95 del cuadro completo en cada corrida; (b) tasas del piloto con intervalos de confianza de Wilson al 95 %.*

![Figura 3. Latencia por corrida y tasas del piloto con intervalos de Wilson](fareas_assets/media/figura3_resultados.png)

## 5.5. Validación operativa
Con la cámara IP (1280 × 720 píxeles, 15 FPS), el sistema detectó rostros en vivo (106 píxeles de tamaño y 0,82 de confianza) y WebRTC permitió una reproducción fluida. El ESP32 registró correctamente los 20 ingresos, todos puntuales, por lo que los demás estados se validaron solo con simulaciones y pruebas automatizadas. La asistencia coincidió con la lista manual en los 20 participantes; sin variación en los datos, el kappa de Cohen no fue calculable.

La docente obtuvo 87,5 puntos en la escala SUS (media de referencia: 68); solo el ítem 10 fue desfavorable. Destacó la sencillez del panel, los reportes y las tendencias, propuso un enlace público para estudiantes, identificó la caída de Internet como riesgo excepcional y consideró que el sistema puede usarse oficialmente sin cambios previos.

Los 20 estudiantes respondieron al terminar la clase, en hojas impresas como el consentimiento, un cuestionario propio de seis ítems en escala de 1 a 5 (1 = totalmente en desacuerdo): P1, el registro facial fue más rápido que el pase de lista; P2, registró mi asistencia correctamente; P3, no interrumpió mi ingreso; P4, entendí los colores y sonidos de la puerta; P5, me sentí informado sobre los datos de mi rostro; y P6, lo usaría todo el semestre. La mediana fue 3 (neutral) en los seis ítems. El cuestionario no tiene validación formal y es exploratorio.

# 6. Discusión
## 6.1. Interpretación de los resultados
El sistema implementa los requerimientos funcionales, pero procesó unos 0,7 cuadros por segundo frente a los 3 configurados, con veredictos de 4 a 8 s; se recomienda un servidor dedicado o un procesador más potente, pues no se ha demostrado su capacidad para varias aulas. Los defectos hallados fueron silenciosos (afectaron el reconocimiento y los tiempos sin generar errores visibles), lo que respalda las pruebas de regresión geométrica y las mediciones repetidas de latencia.

En el piloto, la TAR de 100 % y la FAR de 0 % son exploratorias (la FAR podría llegar a 65,8 %). El SUS de 87,5 proviene de una sola usuaria, además asesora, y no demuestra una reducción del tiempo del llamado de lista, que no se midió.

## 6.2. Comparación con estudios previos
Los estudios revisados se centran en el modelo de reconocimiento y su exactitud. Widyani et al. (2026) reportaron 92,86 % de exactitud y 4,76 % de falsa aceptación, y Reyes Campos et al. (2023), cerca de 88 %; en este piloto la TAR fue de 100 % (IC 95 %: 83,9–100 %) y la FAR de 0 % (0–65,8 %). Como los conjuntos, las condiciones y las métricas difieren y esos intervalos abarcan las cifras previas, no puede afirmarse que este sistema sea más exacto. Su aporte es la integración con las reglas de una universidad peruana (grupos paralelos, bloques horarios, matrícula, tolerancia, justificaciones y alertas de inhabilitación) y el control explícito de la falsa aceptación con el margen δ, el promedio de cuadros y la confirmación (Ecuación 2); Alhanaee et al. (2021) y Rojas Alza et al. (2023) describen sistemas de asistencia, pero sus resúmenes no precisan esos aspectos.

## 6.3. Implicaciones
Para la facultad, la solución funciona con equipos comunes y sin servicios externos, de modo que los datos biométricos permanecen bajo control institucional. Sus mecanismos de consentimiento, almacenamiento de plantillas en lugar de imágenes, eliminación a solicitud y bitácora de auditoría se orientan a la normativa de datos personales (Ley N.° 29733, 2011; Decreto Supremo N.° 016-2024-JUS, 2024), aunque su eficacia no se evaluó por separado. La consulta pública que propuso la docente debería mostrar solo códigos para no exponer datos personales.

## 6.4. Limitaciones
El estudio presenta siete limitaciones: (1) la muestra reducida (20 intentos genuinos y 2 impostores) limita la precisión de las métricas, y los umbrales no se calibraron con datos independientes; (2) la ausencia de detección de vida permite posibles suplantaciones (Yu et al., 2023); (3) no se evaluaron diferencias demográficas (Grother et al., 2019); (4) las latencias se midieron en un solo equipo, sin probar varias aulas; (5) el piloto se limitó a una sesión, con un único usuario SUS, un cuestionario exploratorio y sin dictamen de un comité de ética; (6) la reducción del tiempo de asistencia y la eficacia de la protección de datos no se midieron, y se requiere rectificación manual ante fallos de red; y (7) el registro de tardanzas debe ajustarse al reglamento de la UNAMBA (Consejo Universitario de la UNAMBA, 2019, art. 75), que restringe el ingreso después de diez minutos de tolerancia.

## 6.5. Líneas futuras
Se proponen: (a) ampliar el piloto a más participantes, aulas, condiciones (tardanza, acceso denegado, luz adversa) e intentos impostores, con calibración independiente de los umbrales; (b) incorporar detección de vida; (c) evaluar modelos que adaptan el margen a la calidad de la imagen, como AdaFace (Kim et al., 2022); (d) medir el tiempo de llamado de lista con y sin el sistema y probar varias aulas en un servidor dedicado; y (e) ofrecer una consulta pública de solo lectura con códigos.

# 7. Conclusiones
- Se diseñó e implementó un sistema de asistencia con reconocimiento facial e IoT para la Facultad de Ingeniería Informática y Sistemas de la UNAMBA con los 35 requerimientos funcionales; 544 de 547 pruebas automatizadas se aprobaron y las tres restantes no corresponden al reconocimiento facial.

- En el equipo de desarrollo, un cuadro tomó una mediana de 1,35 s (199 ms en la mejor de 11 corridas), por lo que el servidor debe dedicarse al sistema.

- En el piloto con 20 estudiantes se reconoció a todos y se rechazaron 2 intentos impostores, con el veredicto en 4 a 8 s; el resultado es exploratorio.

- El ESP32 mostró 20 veredictos verdes correctos, la asistencia coincidió con la lista manual y la docente calificó el panel con 87,5 de 100 (una sola usuaria).

- La reducción del tiempo de llamado de lista y la eficacia de la protección de datos siguen sin evaluarse.

**Declaración ética.** Participaron solo quienes firmaron un consentimiento informado escrito, con autorización de la docente del curso; los datos se seudonimizaron, solo se guardaron valores de similitud y las plantillas faciales se eliminarán al concluir el estudio, conforme a la Ley N.° 29733 y su reglamento. No se solicitó dictamen ni exoneración a un comité de ética institucional, lo que constituye una limitación. **Conflicto de intereses.** Los autores declaran no tener conflictos de interés. **Uso de inteligencia artificial.** Se utilizó Claude (Anthropic) en la programación del sistema y en la redacción y revisión del manuscrito; los autores revisaron el contenido y asumen su responsabilidad.

# 8. Biografías
Cristian Olivera Chávez. Estudiante de la Escuela Profesional de Ingeniería Informática y Sistemas de la Universidad Nacional Micaela Bastidas de Apurímac, Perú, y desarrollador de software con experiencia en Angular, Next.js, Tailwind CSS, Laravel y Spring Boot. En este trabajo desarrolló el sistema web, la integración del reconocimiento facial y la comunicación con el nodo IoT.

Luis Fernando Juarez Peña. Estudiante de la Escuela Profesional de Ingeniería Informática y Sistemas de la Universidad Nacional Micaela Bastidas de Apurímac, Perú. Desarrollador de software con experiencia en Angular, Next.js, Tailwind CSS y Laravel. En este trabajo desarrolló módulos del sistema web.

# 9. Referencias (APA)
Alhanaee, K., Alhammadi, M., Almenhali, N., & Shatnawi, M. (2021). Face recognition smart attendance system using deep transfer learning. *Procedia Computer Science*, *192*, 4093–4102. https://doi.org/10.1016/j.procs.2021.09.184

Consejo Universitario de la Universidad Nacional Micaela Bastidas de Apurímac. (2019, 14 de noviembre). *Reglamento General Académico de la UNAMBA* (Resolución N.° 471-2019-CU-UNAMBA). Universidad Nacional Micaela Bastidas de Apurímac. https://cdn.www.gob.pe/uploads/document/file/8392692/6978325-resolucion-n-471-20219-cu-unamba%282%29.pdf?v=1783351594

Credé, M., Roch, S. G., & Kieszczynka, U. M. (2010). Class attendance in college: A meta-analytic review of the relationship of class attendance with grades and student characteristics. *Review of Educational Research*, *80*(2), 272–295. https://doi.org/10.3102/0034654310362998

Decreto Supremo N.° 016-2024-JUS. (2024, 30 de noviembre). Decreto Supremo que aprueba el Reglamento de la Ley N.° 29733, Ley de Protección de Datos Personales. *El Peruano*. https://www.gob.pe/institucion/anpd/normas-legales/6554453-n-016-2024-jus

Deng, J., Guo, J., Yang, J., Xue, N., Kotsia, I., & Zafeiriou, S. (2022). ArcFace: Additive angular margin loss for deep face recognition. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, *44*(10), 5962–5979. https://doi.org/10.1109/TPAMI.2021.3087709

Fette, I., & Melnikov, A. (2011). *The WebSocket protocol* (RFC 6455). Internet Engineering Task Force. https://doi.org/10.17487/RFC6455

Grother, P., Ngan, M., & Hanaoka, K. (2019). *Face recognition vendor test (FRVT) part 3: Demographic effects* (NIST IR 8280). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.IR.8280

Guo, J., Deng, J., Lattas, A., & Zafeiriou, S. (2021). Sample and computation redistribution for efficient face detection. *arXiv*. https://doi.org/10.48550/arXiv.2105.04714

Hevner, A. R., March, S. T., Park, J., & Ram, S. (2004). Design science in information systems research. *MIS Quarterly*, *28*(1), 75–105. https://doi.org/10.2307/25148625

International Organization for Standardization & International Electrotechnical Commission. (2023). *ISO/IEC 25010:2023: Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model* (2nd ed.). https://www.iso.org/standard/78176.html

ISO/IEC/IEEE. (2018). *ISO/IEC/IEEE 29148:2018: Systems and software engineering — Life cycle processes — Requirements engineering* (2nd ed.). https://www.iso.org/standard/72089.html

Kim, M., Jain, A. K., & Liu, X. (2022). AdaFace: Quality adaptive margin for face recognition. *2022 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)*, 18729–18738. https://doi.org/10.1109/CVPR52688.2022.01819

Kurniawan, R. A. (2024). Pembuatan design system menggunakan pendekatan atomic design dan A/B testing. *Jurnal Teknologi dan Sistem Informasi Bisnis*, *6*(3), 543–549. https://doi.org/10.47233/jteksis.v6i3.1346

Lewis, J. R. (2018). The System Usability Scale: Past, present, and future. *International Journal of Human–Computer Interaction*, *34*(7), 577–590. https://doi.org/10.1080/10447318.2018.1455307

Ley N.° 29733. (2011, 3 de julio). Ley de Protección de Datos Personales. *El Peruano*. https://cdn.www.gob.pe/uploads/document/file/272360/Ley%20N%C2%BA%2029733.pdf.pdf?v=1618338779

Peffers, K., Tuunanen, T., Rothenberger, M. A., & Chatterjee, S. (2007). A design science research methodology for information systems research. *Journal of Management Information Systems*, *24*(3), 45–77. https://doi.org/10.2753/MIS0742-1222240302

Reyes Campos, J. E. M., Castañeda Rodríguez, C. S., Alva Luján, L. D., & Mendoza de los Santos, A. C. (2023). Sistema de reconocimiento facial para el control de accesos mediante inteligencia artificial. *Innovación y Software*, *4*(1), 24–36. https://doi.org/10.48168/innosoft.s11.a78

Rojas Alza, A. B., Esparza Sánchez, D. E., Varas Zurita, P. L., & Mendoza de los Santos, A. C. (2023). Optimización de sistema de control de asistencia de personal con reconocimiento facial basado en redes neuronales. *Revista Científica: Biotech and Engineering*, *3*(2). https://doi.org/10.52248/eb.vol3iss2.102

Wang, M., & Deng, W. (2021). Deep face recognition: A survey. *Neurocomputing*, *429*, 215–244. https://doi.org/10.1016/j.neucom.2020.10.081

Widyani, S. P., Suroso, S., & Taqwa, A. (2026). Real-time student attendance recognition using a centroid based MTCNN–ArcFace framework. *Edumatic: Jurnal Pendidikan Informatika*, *10*(2), 360–369. https://doi.org/10.29408/edumatic.v10i2.35448

Yu, Z., Qin, Y., Li, X., Zhao, C., Lei, Z., & Zhao, G. (2023). Deep learning for face anti-spoofing: A survey. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, *45*(5), 5609–5631. https://doi.org/10.1109/TPAMI.2022.3215850

Zhu, Z., Huang, G., Deng, J., Ye, Y., Huang, J., Chen, X., Zhu, J., Yang, T., Lu, J., Du, D., & Zhou, J. (2021). WebFace260M: A benchmark unveiling the power of million-scale deep face recognition. *2021 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)*, 10487–10497. https://doi.org/10.1109/CVPR46437.2021.01035
