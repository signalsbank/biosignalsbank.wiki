# Documento de Especificación de Requisitos (SRS)

**Proyecto:** Banco de Señales Biomédicas ("BioSignal")
**Versión:** 1.0
**Fecha:** [Fecha Actual]
**Elaborado por:** Equipo de Desarrollo de BioSignal (Director: Astudillo, Mateo Tomás)

---

## 1. Introducción

**Propósito:** Este documento define y especifica los requisitos integrales para el desarrollo de "BioSignal", una plataforma web centralizada para la carga, gestión, visualización interactiva y análisis académico de señales biomédicas fisiológicas en la Universidad Nacional de Villa Mercedes (UNViMe).
**Alcance:** El sistema contempla la ingesta de archivos (.edf, .txt, .csv), su procesamiento, visualización en el navegador sin plugins (vía Canvas/WebGL) y herramientas de marcado clínico para uso estrictamente académico y educativo.

---

## 2. Requisitos del Negocio (Business Requirements - BR)

Definen el "por qué" del proyecto desde la perspectiva institucional de la UNViMe.

* **BR-01 (Independencia Tecnológica):** La institución debe contar con una plataforma propia que elimine la brecha de software y reemplace/complemente sistemas rígidos de terceros (como LightWAVE de PhysioNet).
* **BR-02 (Integración Académica):** El sistema debe servir como puente interdisciplinario entre la creación de herramientas de la carrera de Bioingeniería y la aplicación práctica de las Escuelas de Medicina y Ciencias de la Salud.
* **BR-03 (Sostenibilidad Económica):** La solución debe ser autosustentable económicamente, requiriendo una inversión continua en infraestructura (costo recurrente directo) de $0 USD.

---

## 3. Requisitos de los Interesados (Stakeholder Requirements - SHR)

Definen las necesidades que tienen los usuarios clave para poder alcanzar los requisitos del negocio.

* **SHR-01 (Usuarios Creadores - Bioingeniería):**
* **SHR-01.1:** Necesitan una interfaz administrativa web para subir archivos de señales de forma centralizada.
* **SHR-01.2:** Requieren herramientas para gestionar metadatos asociados a las señales (frecuencia de muestreo, canales, unidades de medida).
* **SHR-01.3:** Necesitan que el sistema valide automáticamente que los archivos cargados sean compatibles para evitar errores de renderizado posteriores.


* **SHR-02 (Usuarios Consumidores - Ciencias de la Salud / Medicina):**
* **SHR-02.1:** Deben poder acceder a las señales clínicas reales desde cualquier computadora a través de un navegador web estándar, sin barreras de instalación (zero-install).
* **SHR-02.2:** Requieren interactuar gráficamente con la señal (desplazamiento y zoom) de manera fluida y sencilla.
* **SHR-02.3:** Necesitan disponer de una herramienta tipo "Scribe" para medir intervalos, aplicar filtros visuales básicos y colocar marcadores o anotaciones sobre las ondas con fines de ejercitación médica.



---

## 4. Requisitos de las Soluciones (Solution Requirements - SR)

Basados en la norma ISO/IEC/IEEE 29148, describen las características, funciones y comportamientos que debe poseer el software.

### 4.1 Requisitos Funcionales (RF)

* **RF-01 (Gestión de Identidad y Roles):** El sistema debe proveer autenticación y autorizaciones basadas en roles: Administrador/Bioingeniería (con permisos de carga/edición) y Estudiante/Docente de Salud (permisos de visualización y anotación).
* **RF-02 (Ingesta y Procesamiento):** El sistema debe permitir la carga de archivos en formatos `.edf`, `.txt` y `.csv`. Al momento de la ingesta, el backend debe extraer automáticamente la frecuencia de muestreo y el número de canales, y convertirlos a un formato optimizado (JSON) para streaming web.
* **RF-03 (Visualizador Interactivo):** El frontend debe presentar un visor gráfico basado en Canvas/WebGL que permita:
* Paneo (desplazamiento horizontal).
* Zoom temporal (acercamiento/alejamiento en el eje X).
* Ajuste de amplitud (escalado en el eje Y).
* Selección y ocultamiento de canales individuales.


* **RF-04 (Módulo "Scribe" de Anotaciones):** El sistema debe permitir a los usuarios crear, editar, guardar (persistir en base de datos) y visualizar marcadores de eventos fisiológicos sobre la curva graficada.
* **RF-05 (Exportación):** El sistema debe incluir un botón de exportación que permita a los usuarios descargar los registros modificados o seleccionados en el formato estándar `.edf`.

---

## 5. Requisitos de Calidad (Quality / Non-Functional Requirements - QR)

Atributos del sistema que garantizan su eficacia, eficiencia y seguridad tecnológica.

* **QR-01 (Rendimiento de Renderizado):** El visor web debe ser capaz de renderizar al menos 10.000 muestras por segundo por canal.
* **QR-02 (Fluidez Visual):** El desplazamiento continuo de las señales biomédicas en el visor debe mantenerse estable a un mínimo de 30 fotogramas por segundo (FPS) sin congelamiento de pantalla.
* **QR-03 (Latencia y Tiempo de Respuesta):**
* La carga inicial del visor de señales en el navegador debe ser inferior a 2 segundos.
* El tiempo de procesamiento y subida por archivo en el backend debe ser inferior a 3 minutos.


* **QR-04 (Usabilidad):** El diseño de la interfaz de usuario final debe requerir una curva de aprendizaje cercana a cero, orientada a usuarios sin conocimientos técnicos informáticos (Medicina).
* **QR-05 (Compatibilidad):** El sistema debe ser 100% compatible y funcional sin extensiones en las últimas versiones estables de Google Chrome, Mozilla Firefox y Microsoft Edge.
* **QR-06 (Privacidad y Ética):** El sistema debe forzar o validar la anonimización absoluta e irreversible de datos personales y clínicos en cumplimiento con normativas de ética de la salud (sin identificadores de pacientes).

---

## 6. Requisitos de Transición y Preparación (Transition/Readiness Requirements - TR)

Condiciones necesarias para pasar el software de la fase de desarrollo a la fase operativa académica.

* **TR-01 (Despliegue Institucional):** El sistema debe empaquetarse y configurarse para su despliegue final usando infraestructura gratuita en la nube (ej. Vercel) y/o servidores provistos por la UNViMe.
* **TR-02 (Población de Datos Base):** Antes de la puesta en marcha oficial, la plataforma debe ser poblada con un catálogo inicial de al menos **50 conjuntos de señales biomédicas** con sus respectivos metadatos categorizados.
* **TR-03 (Documentación de Traspaso):** El equipo de desarrollo debe entregar al patrocinador el 100% de la documentación técnica (arquitectura, APIs) para garantizar el mantenimiento futuro por nuevos estudiantes.
* **TR-04 (Manuales de Uso):** Se deben elaborar y distribuir guías rápidas de usuario (en formato digital) enfocadas en las cátedras de Medicina y Ciencias de la Salud para asegurar la rápida adopción académica.

---

## 7. Requisitos del Proyecto (Project Requirements - PR)

Restricciones de gestión operativa, tiempo y recursos aplicables al equipo de desarrollo (Mateo Astudillo et al.).

* **PR-01 (Restricción de Calendario):** Todos los módulos, pruebas y despliegues deben estar finalizados obligatoriamente a más tardar el **27 de Noviembre de 2026** para coincidir con el cierre lectivo.
* **PR-02 (Restricción de Esfuerzo):** El desarrollo total acumulado del proyecto debe estar contenido dentro del rango preaprobado de **260 a 360 horas-hombre**.
* **PR-03 (Presupuesto Cero):** El equipo tiene prohibido incurrir en gastos de licenciamiento de software o contratación de servidores de pago (Tolerancia $0 USD).
* **PR-04 (Dependencia de Datos):** Las escuelas de la UNViMe deben suministrar al equipo archivos biomédicos de prueba anonimizados oportunamente; en su defecto, el equipo deberá autogestionar señales sintéticas (Hito 1) para mitigar retrasos (Riesgo R1).

---

## 8. Criterios de Aceptación (Acceptance Criteria - AC)

Métricas y condiciones innegociables para que el cliente (Sponsor/UNViMe) declare el producto y el proyecto como finalizado y exitoso.

* **AC-01 (Validación de Backend e Ingesta):** El módulo administrador procesa correctamente el 100% de una muestra de prueba compuesta por archivos `.edf`, `.txt` y `.csv` de prueba, extrayendo metadatos sin fallas y reduciendo los errores de compatibilidad histórica de Bioingeniería en un 80%.
* **AC-02 (Validación de Frontend y Visualizador):** Se comprueba empíricamente (mediante prueba de estrés) que el visor carga las señales en menos de 2 segundos, renderiza 10,000 muestras por segundo y permite hacer paneo a 30 FPS en Chrome, Firefox y Edge. Cumplido a más tardar el 23 de Octubre de 2026.
* **AC-03 (Adopción y Usabilidad Final):** En una prueba de usabilidad, al menos el 90% de los usuarios de Salud/Medicina invitados logran abrir el sistema, buscar una señal, visualizarla y agregar una anotación (Scribe) en menos de 1 minuto sin solicitar ayuda técnica.
* **AC-04 (Hito de Transición Alcanzado):** La base de datos en producción refleja la carga exitosa de al menos 50 conjuntos de señales biomédicas reales/anonimizadas antes del 10 de Noviembre de 2026.
* **AC-05 (Aceptación de Calidad - QA):** El 100% de los módulos desarrollados pasan la etapa de pruebas del Asistente/QA (Ávila Gelbes) con **cero (0) fallas de nivel crítico o bloqueante** al momento del Release 1.0 (27 de Noviembre).