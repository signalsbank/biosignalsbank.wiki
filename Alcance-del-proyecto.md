# Enunciado del Alcance del Proyecto: Banco de Señales Biomédicas ("BioSignal")

**Descripción**
El proyecto **"BioSignal"** consiste en el diseño, desarrollo e implementación de una plataforma web centralizada para la carga, gestión, visualización interactiva y análisis académico de señales biomédicas fisiológicas. Su propósito es dotar a la Universidad Nacional de Villa Mercedes (UNViMe) de un repositorio propio que elimine la dependencia de sistemas externos rígidos (como LightWAVE), sirviendo como herramienta puente entre el desarrollo técnico de la Carrera de Bioingeniería y la práctica docente de la Escuela de Ciencias de la Salud (ECS) y la Escuela de Medicina (EM).

---

**Alcance**

**Del Proyecto**
El alcance del proyecto abarca el ciclo completo de desarrollo de software desde el diseño de la arquitectura hasta el despliegue en producción (Release 1.0). Incluye:

* Gestión del proyecto técnico bajo un esfuerzo estimado de 260 a 360 horas de trabajo.
* Diseño e implementación de la arquitectura web utilizando herramientas gratuitas o institucionales ($0 costo recurrente directo).
* Generación de datos sintéticos o de prueba durante la fase inicial.
* Ejecución de pruebas de calidad (QA) exhaustivas en entornos controlados y navegadores web modernos.
* Despliegue del sistema operativo en un servidor proporcionado por la UNViMe o plataformas cloud en su capa gratuita (ej. Vercel/Render).
* Elaboración y entrega de la documentación técnica y manuales de usuario antes del 27 de noviembre de 2026.

**Del Producto**
El alcance del producto comprende las funcionalidades y características del sistema final "BioSignal":

* **Gestión de acceso y roles:** Sistema de autenticación con perfiles diferenciados (Administrador/Bioingeniería y Usuario Final/Salud).
* **Procesamiento de datos:** Motor capaz de analizar, extraer metadatos y convertir archivos estándar ".edf" para su transmisión vía API REST optimizada (JSON).
* **Visualización en navegador:** Visor interactivo en HTML5 Canvas/WebGL que permite el paneo continuo, zoom temporal, ajuste de amplitud y selección de canales sin requerir plugins.
* **Anotación y análisis (Scribe):** Herramienta para la creación, edición y persistencia de marcadores de eventos fisiológicos sobre los registros gráficos.
* **Exportación:** Capacidad de descargar señales procesadas en formato estándar EDF.

---

**Entregables del Proyecto y del Producto**

**Entregables del Producto (Software)**

* **Módulo de Gestión y Autenticación:** Backend operativo para control de acceso y carga de registros de señales con validación automática de formato (".edf") y extracción de metadatos (frecuencia, canales).
* **Motor de Parseo de Señales:** API REST funcional para conversión y streaming web.
* **Visor Web de Señales:** Interfaz frontend (Canvas/WebGL) con renderizado a 30 FPS y soporte multi-canal.
* **Módulo Scribe:** Sistema funcional integrado en la interfaz para el marcado persistente de eventos en base de datos.
* **Módulo de Exportación:** Función habilitada de descarga de archivos EDF.
* **Catálogo Base:** Base de datos con al menos 50 conjuntos de señales biomédicas de prueba cargadas y categorizadas.

**Entregables del Proyecto (Documentación y Cierre)**

* **Código Fuente:** Repositorio completo del sistema (Frontend y Backend).
* **Documentación Técnica de Arquitectura:** Detalles de los componentes, diagramas, API y dependencias para garantizar la mantenibilidad del sistema.
* **Manuales de Usuario:** Material de apoyo para usuarios administradores y usuarios finales (estudiantes/docentes).
* **Reportes de QA:** Evidencias de pruebas de estrés, rendimiento cruzado en navegadores y auditoría de privacidad.

---

**Criterios de Aceptación de Entregables**

* **Rendimiento y Fluidez:** El visor gráfico debe renderizar al menos 10.000 muestras por segundo, con latencia de carga inicial menor a 2 segundos y mantener un mínimo de 30 FPS sostenidos durante el desplazamiento continuo.
* **Usabilidad:** Al menos el 90% de los usuarios finales (Salud/Medicina) deben lograr buscar, visualizar y agregar una anotación sobre una señal en menos de 1 minuto sin soporte técnico.
* **Eficiencia de Carga:** El tiempo medio de carga de un archivo por parte de los administradores (Bioingeniería) debe ser inferior a 3 minutos, con rechazo automático garantizado para formatos no soportados.
* **Calidad del Software:** El 100% de los módulos debe superar la fase de pruebas (QA) sin presentar fallas críticas antes de la fecha límite. Funcionamiento homogéneo comprobable en Google Chrome, Mozilla Firefox y Microsoft Edge.
* **Privacidad:** Auditoría de datos almacenados que demuestre la anonimización absoluta e irreversible del 100% de los registros clínicos cargados.
* **Costo:** Evidencia comprobable de que el despliegue del Release 1.0 se realizó utilizando herramientas institucionales o capas gratuitas, incurriendo en $0 USD en infraestructura comercial.

---

**Supuestos**

* Los usuarios finales dispondrán de una conexión a internet estable y utilizarán equipos con navegadores web modernos y actualizados.
* Las Escuelas de Ciencias de la Salud y Medicina proveerán archivos de señal biomédica de prueba (reales y debidamente anonimizados) de forma oportuna para la fase de pruebas (antes del Hito 2/3).
* La UNViMe garantizará la disponibilidad y configuración a tiempo de la infraestructura de servidor o proveerá los permisos necesarios institucionales para los despliegues planificados.
* La disponibilidad horaria del equipo de desarrollo, aunque condicionada a periodos de exámenes, permitirá mantener el rango estimado de 260 a 360 horas hombre de esfuerzo.

---

**Exclusiones del Proyecto**

* Conexión física, integración de hardware o captura de señales biomédicas en tiempo real desde equipos médicos hospitalarios.
* Desarrollo de módulos de diagnóstico automático, algoritmos de detección de patologías mediante Inteligencia Artificial, o sistemas orientados a la toma de decisiones médicas (el uso es estrictamente educativo/académico).
* Sustitución, homologación o certificación del software para reemplazar sistemas de uso hospitalario clínico oficial.
* Desarrollo de aplicaciones móviles nativas o clientes de escritorio instalables (el uso es 100% mediante navegador web).

---

**Restricciones**

* **Tiempo:** El proyecto tiene una fecha límite inflexible (Hard Deadline) fijada para el **27 de noviembre de 2026** para sincronizarse con el cierre del calendario lectivo.
* **Costo:** El presupuesto asignado para infraestructura de terceros es estrictamente **$0 USD**.
* **Técnicas:** El formato de entrada soportado es exclusivamente **.edf** (European Data Format). El sistema no admitirá plugins o extensiones adicionales en el navegador.
* **Esfuerzo:** El rango de horas invertidas por el equipo de desarrollo no podrá exceder el tope de **360 horas**.
* **Legales/Éticas:** Cumplimiento obligatorio de las normativas de salud referidas a la anonimización absoluta de cualquier dato vinculable a pacientes reales, imposibilitando el alojamiento de metadatos sensibles.