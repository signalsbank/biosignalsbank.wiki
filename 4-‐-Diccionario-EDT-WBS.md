# DICCIONARIO DEL EDT (WBS Dictionary) (La version anterior esta abajo)

| Nombre del Proyecto         | Siglas del Proyecto |
| --------------------------- | ------------------- |
| Banco de Señales Biomédicas | BioSignal           |

---

## 1.1 Gestión del Proyecto

### Paquete de Trabajo: 1.1.1

* **Código:** 1.1.1
* **Denominación:** Acta de constitución del proyecto
* **Objetivo:** Autorizar formalmente la existencia del proyecto y conferir al director de proyecto la autoridad para asignar recursos organizacionales.
* **Descripción:** Documento formal que sintetiza la justificación estratégica, objetivos medibles, requisitos de alto nivel, presupuesto asignado, hitos principales y partes interesadas (*stakeholders*) del sistema de señales biomédicas.
* **Prerequisitos:** 
* **Actividades:**
  1. Conducir reuniones de alineación con el comité directivo y patrocinadores.
  2. Redactar el alcance preliminar, supuestos y restricciones institucionales.
  3. Revisar y formalizar la firma del documento.


* **Fechas:** Semanas 1 a 2 (Hito: Firma de Acta).
* **Criterios de aceptación:** Documento firmado formalmente por el patrocinador con objetivos SMART y presupuesto base ratificado.
* **Supuestos:** Disponibilidad oportuna de la directiva para revisiones y firmas.
* **Riesgos:** Demoras en la definición del presupuesto inicial que posterguen el arranque oficial.

---

### Paquete de Trabajo: 1.1.2

* **Código:** 1.1.2
* **Denominación:** Especificación de requisitos de software (SRS)
* **Objetivo:** Levantar, analizar y documentar formalmente todos los requerimientos funcionales, no funcionales y regulatorios del sistema.
* **Descripción:** Documento de ingeniería de requisitos bajo estándar IEEE 830 / ISO/IEC/IEEE 29148 que detalla las necesidades técnicas para el manejo de registros biomédicos (ECG, EEG, EMG), formatos de archivo, seguridad, rendimiento y normativas de confidencialidad de datos de salud.
* **Prerequisitos:** 1.1.1 Acta de constitución del proyecto aprobada.
* **Actividades:**
   1. Entrevistar a investigadores, personal médico y administradores de datos.
   2. Determinar estándares de señales a soportar (EDF, PhysioNet/WFDB, CSV, MAT).
   3. Redactar casos de uso, requisitos no funcionales y matriz de trazabilidad.
   4. Sesión formal de validación y aprobación de requerimientos.


* **Fechas:** Semanas 2 a 4.
* **Criterios de aceptación:** Documento SRS aprobado formalmente por los líderes de investigación y equipo técnico sin ambigüedades.
* **Supuestos:** Acceso directo a profesionales del área biomédica para definir las características clínicas de las señales.
* **Riesgos:** Alcance ambiguo en la compatibilidad de formatos de fabricantes que provoque reprocesos.

---

### Paquete de Trabajo: 1.1.3

* **Código:** 1.1.3
* **Denominación:** Plan para la dirección del proyecto
* **Objetivo:** Establecer la guía integral para planificar, ejecutar, monitorear, controlar y cerrar el proyecto.
* **Descripción:** Compendio de planes subsidiarios que consolidan la línea base del alcance (EDT/WBS y diccionario), cronograma maestro, estimación de costos, plan de gestión de calidad, plan de comunicaciones y matriz de gestión de riesgos.
* **Prerequisitos:** 1.1.1 Acta de constitución y 1.1.2 Especificación de requisitos.
* **Actividades:**
   1. Estructurar el cronograma con dependencias y ruta crítica.
   2. Estimar costos de infraestructura y personal.
   3. Definir matrices de riesgos, aseguramiento de la calidad y planes de contingencia.


* **Fechas:** Semanas 4 a 5.
* **Criterios de aceptación:** Plan integral validado por el equipo de desarrollo y aprobado por el comité de proyecto.
* **Supuestos:** Estabilidad en la asignación del equipo de ingeniería durante el ciclo de vida.
* **Riesgos:** Subestimación en los tiempos de renderizado de señales de alta densidad de datos.

---

### Paquete de Trabajo: 1.1.4

* **Código:** 1.1.4
* **Denominación:** Reportes de avance y seguimiento
* **Objetivo:** Comunicar periódicamente el desempeño del proyecto frente a las líneas base a los interesados.
* **Descripción:** Informes ejecutivos y operativos emitidos periódicamente que reflejan el avance porcentual, estado de hitos, desempeño del cronograma (SPI), control presupuestal (CPI), riesgos materializados y cambios aprobados.
* **Prerequisitos:** 1.1.3 Plan para la dirección del proyecto aprobado.
* **Actividades:**
   1. Recopilar métricas de progreso de las tareas del equipo de trabajo.
   2. Realizar reuniones quincenales de seguimiento de estado.
   3. Emitir y distribuir el reporte ejecutivo a los *stakeholders*.


* **Fechas:** Semanas 2 a 24 (Emisión quincenal recurrente).
* **Criterios de aceptación:** Entrega puntual de reportes con datos trazables y aprobados por la gerencia.
* **Supuestos:** Los miembros del equipo reportan sus avances y horas dedicadas con precisión.
* **Riesgos:** Detección tardía de desvíos en el cronograma por falta de actualización en los reportes diarios.

---

### Paquete de Trabajo: 1.1.5

* **Código:** 1.1.5
* **Denominación:** Acta de cierre del proyecto
* **Objetivo:** Formalizar la culminación contractual, administrativa y operativa del proyecto, liberando los recursos asignados.
* **Descripción:** Documento de terminación que formaliza la aceptación final de todos los entregables, documenta las lecciones aprendidas del desarrollo del banco de señales, evalúa los resultados y transfiere el sistema al equipo de mantenimiento.
* **Prerequisitos:** 1.5 Sistema desplegado en producción y 1.4.2 Pruebas de aceptación concluidas.
* **Actividades:**
   1. Verificar el cumplimiento de todos los criterios de aceptación del contrato.
   2. Documentar las lecciones aprendidas con el equipo de trabajo.
   3. Elaborar y firmar el acta final de entrega y finiquito.


* **Fechas:** Semana 24 (Cierre del proyecto).
* **Criterios de aceptación:** Firma conjunta de conformidad del cliente/patrocinador y director del proyecto.
* **Supuestos:** No existen reclamos pendientes ni tickets bloqueantes sin resolver.
* **Riesgos:** Solicitudes de soporte o modificaciones de último momento fuera del alcance convenido.

---

## 1.2 Infraestructura y Entorno

### Paquete de Trabajo: 1.2.1

* **Código:** 1.2.1
* **Denominación:** Servidores y base de datos configurados
* **Objetivo:** Proveer la infraestructura de cómputo, almacenamiento seguro de archivos masivos y base de datos optimizada para señales biomédicas.
* **Descripción:** Aprovisionamiento y configuración de máquinas virtuales/contenedores, repositorios de objetos (S3/MinIO) para archivos binarios de señales, y base de datos relacional/híbrida (PostgreSQL) para indexación de metadatos clínicos con copias de respaldo y certificados TLS/SSL.
* **Prerequisitos:** 1.1.2 Requisitos no funcionales de arquitectura y almacenamiento aprobados.
* **Actividades:**
   1. Aprovisionar instancias cloud o servidores locales.
   2. Configurar el motor de base de datos y esquemas relacionales.
   3. Habilitar almacenamiento masivo para señales crudas (*raw data*).
   4. Configurar reglas de firewall, puertos seguros y políticas de cifrado en reposo.


* **Fechas:** Semanas 5 a 7.
* **Criterios de aceptación:** Servidores operativos con monitoreo 24/7, almacenamiento escalable accesible por API y conexión a base de datos con latencia menor a 50 ms.
* **Supuestos:** Créditos cloud o servidores físicos disponibles a tiempo.
* **Riesgos:** Estimación insuficiente del ancho de banda o almacenamiento para registros prolongados de poligrafía/polisomnografía.

---

### Paquete de Trabajo: 1.2.2

* **Código:** 1.2.2
* **Denominación:** Entornos de desarrollo y pruebas
* **Objetivo:** Establecer ambientes aislados, reproducibles y automatizados para la construcción, integración y verificación continua del software.
* **Descripción:** Implementación de pipelines de CI/CD (Integración y Despliegue Continuo), entornos de desarrollo local dockerizados y un ambiente de *staging/QA* que simule producción con datos sintéticos o anonimizados de señales.
* **Prerequisitos:** 1.2.1 Servidores y base de datos configurados.
* **Actividades:**
   1. Crear imágenes base de Docker para frontend, backend y procesamiento matemático.
   2. Configurar repositorios de código y pipelines de integración continua.
   3. Cargar set de señales biomédicas de prueba anonimizadas en el entorno de pruebas.


* **Fechas:** Semanas 6 a 8.
* **Criterios de aceptación:** Pipelines automáticos que ejecuten compilación, análisis estático y despliegue en ambiente QA tras cada *merge*.
* **Supuestos:** Licencias y herramientas DevOps disponibles sin restricciones operativas.
* **Riesgos:** Inconsistencias de configuración entre el entorno de pruebas y el de producción.

---

## 1.3 Software: Banco de Señales

### 1.3.1 Módulo de autenticación y seguridad

#### Paquete de Trabajo: 1.3.1.1

* **Código:** 1.3.1.1
* **Denominación:** Interfaz de inicio de sesión
* **Objetivo:** Permitir el ingreso seguro y controlado de los usuarios a la plataforma mediante verificación de identidad.
* **Descripción:** Pantalla responsiva de autenticación que valida usuario y contraseña contra el servicio de identidad, emite tokens de sesión seguros (JWT/OAuth2) e implementa mecanismos de protección contra ataques de fuerza bruta.
* **Prerequisitos:** 1.2.2 Entornos de desarrollo y pruebas disponibles.
* **Actividades:**
   1. Diseñar la interfaz de usuario UI/UX según lineamientos de accesibilidad.
   2. Desarrollar componentes frontend y consumir endpoints de autenticación.
   3. Implementar bloqueo temporal de cuenta tras múltiples intentos fallidos.


* **Fechas:** Semanas 8 a 9.
* **Criterios de aceptación:** Tiempo de respuesta de autenticación menor a 1 segundo, tokens transmitidos únicamente por HTTPS y bloqueo efectivo tras 5 intentos erróneos.
* **Supuestos:** Protocolo de cifrado robusto para contraseñas (Argon2 o bcrypt) estandarizado en backend.
* **Riesgos:** Exposición a ataques de fuerza bruta si falla el limitador de peticiones (*rate limiting*).

---

#### Paquete de Trabajo: 1.3.1.2

* **Código:** 1.3.1.2
* **Denominación:** Interfaz de registro de usuarios
* **Objetivo:** Proveer el mecanismo de creación de cuentas para investigadores, personal de salud y estudiantes.
* **Descripción:** Formulario web para captura de datos personales, filiación académica/institucional y credenciales deseadas, con verificación de correo electrónico (*double opt-in*) y validación de políticas de contraseñas complejas.
* **Prerequisitos:** 1.2.2 Entornos operativos y 1.3.1.1 Componentes base de autenticación.
* **Actividades:**
   1. Diseñar el formulario con validación de campos en tiempo real.
   2. Integrar pasarela/servicio de envío de correos con enlaces de activación temporal.
   3. Implementar mecanismo de protección contra registros masivos automatizados (Captcha).


* **Fechas:** Semanas 9 a 10.
* **Criterios de aceptación:** Cuenta creada exitosamente sólo tras confirmación mediante token enviado por correo dentro de los 30 minutos de vigencia.
* **Supuestos:** Servicio de correo transaccional configurado y con alta tasa de entregabilidad.
* **Riesgos:** Filtros de spam que bloqueen los correos de confirmación en instituciones hospitalarias o académicas.

---

#### Paquete de Trabajo: 1.3.1.3

* **Código:** 1.3.1.3
* **Denominación:** Interfaz de recuperación de credenciales
* **Objetivo:** Facilitar el restablecimiento autónomo de contraseñas olvidadas resguardando la integridad de las cuentas.
* **Descripción:** Flujo de recuperación compuesto por solicitud mediante correo registrado, generación de token único de un solo uso con expiración y formulario de cambio de clave.
* **Prerequisitos:** 1.3.1.1 y 1.3.1.2 completados.
* **Actividades:**
   1. Construir la vista de solicitud de restablecimiento y vista de nueva clave.
   2. Desarrollar servicio backend de generación e invalidación de tokens seguros.
   3. Auditar eventos de restablecimiento en los logs de seguridad.


* **Fechas:** Semanas 10 a 11.
* **Criterios de aceptación:** Enlace de restablecimiento con vigencia máxima de 15 minutos e invalidación automática tras el primer uso.
* **Supuestos:** No se revelará en la interfaz si un correo ingresado existe o no en el sistema (evitar enumeración de usuarios).
* **Riesgos:** Secuestro de tokens si los parámetros viajan en URLs no cifradas.

---

#### Paquete de Trabajo: 1.3.1.4

* **Código:** 1.3.1.4
* **Denominación:** Sistema de control de acceso por roles (RBAC)
* **Objetivo:** Garantizar que los usuarios accedan únicamente a los datos y funciones según su perfil asignado.
* **Descripción:** Mecanismo de autorización granular que define y aplica permisos para roles: Administrador, Investigador Clínico, Usuario Estándar y Auditor, asegurando que sólo personal acreditado acceda a datos sensibles.
* **Prerequisitos:** 1.3.1.1 Interfaz de inicio de sesión terminada.
* **Actividades:**
   1. Diseñar la matriz de roles y permisos granulares.
   2. Implementar middlewares de control de acceso a nivel de API backend y directivas en frontend.
   3. Construir panel de asignación de roles exclusivo para administradores.


* **Fechas:** Semanas 10 a 12.
* **Criterios de aceptación:** Bloqueo estricto (código HTTP 403 Forbidden) para cualquier acción no permitida por la matriz de roles; aprobación de pruebas de elevación de privilegios.
* **Supuestos:** Los perfiles institucionales están previamente homologados con las normativas éticas correspondientes.
* **Riesgos:** Escalado indebido de privilegios por rutas de backend desprotegidas.

---

### 1.3.2 Módulo de gestión de señales

#### Paquete de Trabajo: 1.3.2.1

* **Código:** 1.3.2.1
* **Denominación:** Formulario y procesador de carga (alta)
* **Objetivo:** Permitir la carga e ingesta controlada de registros biomédicos al repositorio con extracción automática de características técnicas.
* **Descripción:** Componente web de carga de archivos (con soporte de arrastrar y soltar) conectado a un motor de procesamiento que valida la integridad del archivo, detecta el formato (EDF, CSV, PhysioNet, etc.), extrae canales, frecuencia de muestreo y duración, y almacena el archivo binario y sus metadatos.
* **Prerequisitos:** 1.2.1 Almacenamiento configurado y 1.3.1.4 Control de roles operativo.
* **Actividades:**
   1. Construir la interfaz de carga con barra de progreso y soporte para subidas de gran tamaño.
   2. Desarrollar el *parser* de cabeceras de señales para extracción de canales y frecuencias.
   3. Implementar verificación de integridad mediante hash criptográfico (SHA-256).


* **Fechas:** Semanas 11 a 14.
* **Criterios de aceptación:** Ingesta exitosa de archivos de hasta 500 MB en menos de 20 segundos con lectura correcta de cabecera y canales.
* **Supuestos:** Los usuarios proporcionan archivos conformes a especificaciones estándar de señales biomédicas.
* **Riesgos:** Archivos corruptos, con formato no estándar o de gran volumen que saturen la memoria RAM del servidor.

---

#### Paquete de Trabajo: 1.3.2.2

* **Código:** 1.3.2.2
* **Denominación:** Interfaz de edición de metadatos (modificación)
* **Objetivo:** Facilitar la edición, enriquecimiento y categorización clínica de las señales almacenadas.
* **Descripción:** Interfaz administrativa que permite a los investigadores autorizados modificar datos contextuales de las señales (edad del paciente, diagnóstico según CIE-10/SNOMED, derivaciones utilizadas, medicamentos o eventos marcadores), registrando auditoría de cada modificación.
* **Prerequisitos:** 1.3.2.1 Formulario y procesador de carga funcional.
* **Actividades:**
   1. Diseñar el formulario dinámico de edición de metadatos clínicos y experimentales.
   2. Desarrollar la lógica de actualización en base de datos con control de concurrencia optimista.
   3. Implementar un registro de historial de cambios (*audit trail*).


* **Fechas:** Semanas 13 a 15.
* **Criterios de aceptación:** Cambios reflejados de inmediato en las consultas; generación obligatoria del registro de autor, fecha y campo modificado.
* **Supuestos:** La edición de metadatos no corrompe ni reescribe la señal biológica cruda original.
* **Riesgos:** Inconsistencias clínicas por ingreso de diagnósticos no normalizados (mitigado con catálogos cerrados).

---

#### Paquete de Trabajo: 1.3.2.3

* **Código:** 1.3.2.3
* **Denominación:** Mecanismo de baja lógica (baja)
* **Objetivo:** Ocultar registros obsoletos o erróneos del catálogo público sin destruir la información física, preservando la trazabilidad.
* **Descripción:** Lógica de software que implementa la desactivación de registros mediante banderas de estado (`is_deleted = true`, fecha y motivo), excluyéndolos de las búsquedas habituales pero permitiendo su eventual auditoría o restauración por administradores.
* **Prerequisitos:** 1.3.2.1 Formulario de alta y 1.3.1.4 Roles de usuario configurados.
* **Actividades:**
   1. Implementar bandera de baja lógica en los modelos de datos y repositorios.
   2. Ajustar consultas del sistema para omitir registros con estado de baja lógica de forma predeterminada.
   3. Desarrollar vista de papelera/recuperación exclusiva para superusuarios.


* **Fechas:** Semanas 14 a 15.
* **Criterios de aceptación:** El registro desaparece inmediatamente de las búsquedas generales pero permanece intacto en base de datos con justificación del borrado.
* **Supuestos:** Cumplimiento de políticas de retención de datos científicos que prohíben la pérdida irreversible de registros.
* **Riesgos:** Acumulación excesiva de señales dadas de baja que consuman cuotas de almacenamiento innecesariamente.

---

### 1.3.3 Módulo de consulta y visualización

#### Paquete de Trabajo: 1.3.3.1

* **Código:** 1.3.3.1
* **Denominación:** Motor de búsqueda y filtrado por metadatos
* **Objetivo:** Proveer a los usuarios una herramienta ágil y precisa para localizar registros de señales bajo múltiples criterios.
* **Descripción:** Mecanismo de consulta avanzada que indexa metadatos y permite filtrar registros biomédicos por tipo de señal (ECG, EEG, EMG), patología asociada, edad, género, frecuencia de muestreo, cantidad de derivaciones y fecha de captura.
* **Prerequisitos:** 1.3.2.1 y 1.3.2.2 completados con datos indexados.
* **Actividades:**
   1. Crear índices compuestos y de texto completo en la base de datos.
   2. Diseñar la barra de búsqueda y el panel de filtros facetados en el frontend.
   3. Implementar paginación optimizada en backend.


* **Fechas:** Semanas 15 a 17.
* **Criterios de aceptación:** Tiempo de respuesta de consulta inferior a 500 ms sobre un catálogo de al menos 50.000 registros indexados.
* **Supuestos:** Los metadatos de las señales se encuentran completos y normalizados.
* **Riesgos:** Consultas con múltiples filtros combinados que degraden el rendimiento de la base de datos si no se cuenta con índices adecuados.

---

#### Paquete de Trabajo: 1.3.3.2

* **Código:** 1.3.3.2
* **Denominación:** Renderizador interactivo de señales
* **Objetivo:** Visualizar de forma gráfica e interactiva las series temporales de señales biomédicas en el navegador sin retrasos.
* **Descripción:** Componente web de alto rendimiento basado en Canvas/WebGL que permite visualizar múltiples canales simultáneos, realizar acercamientos (*zoom in/out*), paneos temporales, ajuste de amplitud y colocación de marcadores/calipers para mediciones de intervalos (como complejos QRS o trenes de pulsos).
* **Prerequisitos:** 1.3.2.1 Procesador de señales y 1.3.3.1 Motor de búsqueda listos.
* **Actividades:**
   1. Implementar algoritmo de submuestreo visual (LTTB - *Largest-Triangle-Three-Buckets*) para reducir la carga de puntos sin alterar la morfología de la señal.
   2. Desarrollar el visor gráfico interactivo con soporte multicanal sincronizado.
   3. Incorporar herramientas interactivas de medición de amplitud y tiempo sobre la gráfica.


* **Fechas:** Semanas 16 a 19.
* **Criterios de aceptación:** Visualización fluida a 60 FPS con capacidad de renderizar señales de hasta 1.000.000 de muestras sin congelamiento del navegador.
* **Supuestos:** Los navegadores de los clientes soportan estándares modernos de HTML5 y WebGL.
* **Riesgos:** Alto consumo de memoria y CPU en dispositivos cliente con hardware limitado al abrir registros de polisomnografía de más de 32 canales.

---

#### Paquete de Trabajo: 1.3.3.3

* **Código:** 1.3.3.3
* **Denominación:** Herramienta de exportación de registros
* **Objetivo:** Permitir la descarga de señales biomédicas y sus metadatos en formatos estándar compatibles con entornos de procesamiento científico.
* **Descripción:** Servicio de empaquetado y conversión que permite exportar registros seleccionados en formatos universales (CSV, JSON, EDF y MATLAB `.mat`), acompañados de un archivo complementario con los metadatos clínicos y descriptores técnicos.
* **Prerequisitos:** 1.3.3.1 Motor de búsqueda y 1.3.2.1 Procesador de señales.
* **Actividades:**
   1. Desarrollar módulos backend para la conversión al vuelo entre formatos de señales.
   2. Implementar compresión de archivos por lotes (ZIP).
   3. Integrar registro de descargas en la bitácora de auditoría.


* **Fechas:** Semanas 18 a 20.
* **Criterios de aceptación:** Exportación completada sin pérdida de precisión de punto flotante en las muestras y archivos validados con librerías estándar (ej. MNE-Python, WFDB).
* **Supuestos:** Capacidad de almacenamiento temporal en servidor suficiente para generar paquetes de descarga grandes.
* **Riesgos:** Descargas masivas concurrentes que agoten los recursos del procesador en el servidor.

---

## 1.4 Aseguramiento de Calidad

### Paquete de Trabajo: 1.4.1

* **Código:** 1.4.1
* **Denominación:** Reporte de pruebas unitarias
* **Objetivo:** Validar el correcto funcionamiento de los componentes algorítmicos y funciones individuales de forma aislada.
* **Descripción:** Informe técnico que documenta el diseño, ejecución y resultados de las baterías de pruebas automatizadas sobre la lógica de negocio: algoritmos de procesamiento de señales, validadores de formatos, parseo de metadatos y reglas de negocio del RBAC.
* **Prerequisitos:** Módulos de desarrollo de la sección 1.3 implementados.
* **Actividades:**
   1. Redactar suites de pruebas unitarias con frameworks estándar (PyTest / Jest / JUnit).
   2. Ejecutar análisis de cobertura de código (*code coverage*).
   3. Consolidar métricas y generar el reporte formal de ejecución.


* **Fechas:** Semanas 19 a 21.
* **Criterios de aceptación:** Cobertura de código superior al 80% en lógica crítica de negocio y 100% de pruebas unitarias ejecutadas satisfactoriamente (cero fallas).
* **Supuestos:** Los componentes fueron desarrollados siguiendo principios de código desacoplado y testeable.
* **Riesgos:** Falsos positivos por pruebas unitarias mal diseñadas o mocks desactualizados.

---

### Paquete de Trabajo: 1.4.2

* **Código:** 1.4.2
* **Denominación:** Reporte de pruebas de integración y aceptación
* **Objetivo:** Validar el comportamiento de los módulos integrados y certificar la conformidad del sistema frente a las necesidades clínicas y científicas del usuario final.
* **Descripción:** Informe que certifica la ejecución de pruebas extremo a extremo (E2E), pruebas de estrés y rendimiento, y las pruebas de aceptación de usuario (UAT) realizadas directamente por un grupo de prueba conformado por médicos e investigadores.
* **Prerequisitos:** 1.4.1 Reporte de pruebas unitarias aprobado y despliegue en entorno de pruebas (1.2.2).
* **Actividades:**
   1. Ejecutar pruebas automatizadas de integración de API y base de datos.
   2. Conducir pruebas de carga para evaluar la respuesta ante múltiples solicitudes de renderizado.
   3. Coordinar sesiones UAT con médicos e investigadores documentando incidencias.
   4. Redactar el reporte final de hallazgos y cierre de observaciones.


* **Fechas:** Semanas 21 a 23.
* **Criterios de aceptación:** Cero defectos críticos o bloqueantes abiertos, aprobación formal por parte del 100% de los evaluadores UAT designados.
* **Supuestos:** Disponibilidad del personal clínico para participar en los talleres de prueba.
* **Riesgos:** Modificaciones de usabilidad demandadas a última hora que dilaten el cierre de la fase de pruebas.

---

## 1.5 Despliegue Final

### Paquete de Trabajo: 1.5

* **Código:** 1.5
* **Denominación:** Sistema desplegado en ambiente de producción
* **Objetivo:** Poner en marcha y dejar en régimen operativo el sistema integral del Banco de Señales Biomédicas accesible para la comunidad usuaria.
* **Descripción:** Ejecución de la puesta en producción en la infraestructura final, que incluye la migración de bases de datos, verificación de dominios, instalación de certificados de seguridad, configuración de copias de seguridad automáticas, monitoreo de disponibilidad y ejecución de pruebas de humo (*smoke testing*).
* **Prerequisitos:** 1.2.1 Infraestructura productiva lista y 1.4.2 Pruebas de aceptación formalmente aprobadas.
* **Actividades:**
   1. Ejecutar el pipeline de despliegue a producción de la versión final estable (*release candidate*).
   2. Ejecutar scripts de inicialización y migración definitiva de datos.
   3. Verificar políticas de seguridad, encabezados HTTP y certificados SSL.
   4. Realizar prueba de humo de todos los flujos clave (ingreso, carga, búsqueda, renderizado y descarga).


* **Fechas:** Semanas 23 a 24 (Hito: Puesta en Producción).
* **Criterios de aceptación:** Sistema 100% accesible vía web pública/institucional, tiempo de disponibilidad inicial de 99.9%, sin errores en logs y prueba de humo superada al 100%.
* **Supuestos:** Disponibilidad de la ventana de mantenimiento y red sin bloqueos perimetrales.
* **Riesgos:** Caída inesperada del servicio o latencias imprevistas en la red institucional durante la primera jornada de operación masiva.

---

---

## Estructura del EDT (referencia de códigos)

| Código | Nivel       | Nombre                                    |
| ------ | ----------- | ----------------------------------------- |
| 0.0    | Fase        | Gestión del Proyecto                      |
| 0.1    | Subproducto | Documentación de Gestión                  |
| 1.0    | Fase        | Arquitectura Base y Planificación Técnica |
| 1.1    | Subproducto | Entorno de Desarrollo                     |
| 1.2    | Subproducto | Especificación Técnica                    |
| 2.0    | Fase        | Desarrollo del Motor Backend              |
| 2.1    | Subproducto | Diseño de API y Base de Datos             |
| 2.2    | Subproducto | Implementación Backend                    |
| 2.3    | Subproducto | Pruebas Backend                           |
| 3.0    | Fase        | Desarrollo del Visor Frontend             |
| 3.1    | Subproducto | Diseño UI/UX                              |
| 3.2    | Subproducto | Implementación Frontend                   |
| 3.3    | Subproducto | Pruebas Frontend                          |
| 4.0    | Fase        | Módulo de Anotaciones                     |
| 4.1    | Subproducto | Diseño y Modelado                         |
| 4.2    | Subproducto | Implementación                            |
| 5.0    | Fase        | QA, Optimización y Entrega Final          |
| 5.1    | Subproducto | Aseguramiento de Calidad                  |
| 5.2    | Subproducto | Despliegue y Cierre                       |

---

## 0.0 Gestión del Proyecto

### 0.1.1 — Acta de Constitución y Documento de Requisitos aprobados

| Campo                             | Contenido                                                                                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Código EDT**                    | 0.1.1                                                                                                                                            |
| **Denominación**                  | Acta de Constitución y Documento de Requisitos aprobados                                                                                         |
| **Objetivo**                      | Formalizar el inicio del proyecto y establecer la línea base de requisitos.                                                                      |
| **Descripción**                   | Documentos que definen propósito, objetivos SMART, stakeholders, alto nivel de requisitos (BR/StR/RF/RNF/TR/PR/QR) y restricciones del proyecto. |
| **Requisitos para iniciar**       | Reunión inicial con el Sponsor (EICA) realizada.                                                                                                 |
| **Actividades**                   | 0.1.1.1 Reunión con Sponsor · 0.1.1.2 Elaborar Acta de Constitución · 0.1.1.3 Elaborar Documento de Requisitos · 0.1.1.4 Revisión y firma        |
| **RACI**                          | Responsable: MA · Participa: IA · Apoya: — · Revisa: IA · Aprueba: AR                                                                            |
| **Fechas Programadas**            | Inicio: 01/Ago/2026 · Fin: 04/Ago/2026                                                                                                           |
| **Criterios de Aceptación**       | Firma del Acta por Sponsor y PM; documento de requisitos con trazabilidad completa (35 requisitos clasificados).                                 |
| **Supuestos**                     | El Sponsor dispone de tiempo para la reunión inicial en la primera semana del proyecto.                                                          |
| **Riesgos**                       | Que el Acta no sea aprobada a tiempo y retrase el inicio de la Fase 1.0.                                                                         |
| **Recursos y Costos**             | Personal: MA, IA · Estimado: ~10 hs-persona                                                                                                      |
| **Duración Estimada**             | 3 días                                                                                                                                           |
| **Dependencias**                  | Antes: — · Después: 0.1.2 Scope Statement                                                                                                        |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                       |

### 0.1.2 — Scope Statement aprobado

| Campo                             | Contenido                                                                                                                                                    |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Código EDT**                    | 0.1.2                                                                                                                                                        |
| **Denominación**                  | Scope Statement aprobado                                                                                                                                     |
| **Objetivo**                      | Definir con mayor detalle el alcance del proyecto y del producto.                                                                                            |
| **Descripción**                   | Documento con descripción del alcance, criterios de aceptación, entregables por fase, exclusiones, restricciones y supuestos.                                |
| **Requisitos para iniciar**       | Acta de Constitución aprobada.                                                                                                                               |
| **Actividades**                   | 0.1.2.1 Definir fases del proyecto · 0.1.2.2 Redactar criterios de aceptación · 0.1.2.3 Definir cronograma general por fase · 0.1.2.4 Revisión con el equipo |
| **RACI**                          | Responsable: MA · Participa: IA · Apoya: GH, MM, EC, RP · Revisa: IA · Aprueba: MA                                                                           |
| **Fechas Programadas**            | Inicio: 05/Ago/2026 · Fin: 07/Ago/2026                                                                                                                       |
| **Criterios de Aceptación**       | Documento revisado por el equipo, sin fases sin fecha ni entregable asociado.                                                                                |
| **Supuestos**                     | El PM conoce el objetivo del proyecto (ya validado en el Acta).                                                                                              |
| **Riesgos**                       | Que el Scope Statement no defina con claridad los criterios de aceptación por fase.                                                                          |
| **Recursos y Costos**             | Personal: MA, IA · Estimado: ~8 hs-persona                                                                                                                   |
| **Duración Estimada**             | 3 días                                                                                                                                                       |
| **Dependencias**                  | Antes: 0.1.1 Acta de Constitución · Después: 0.1.3 EDT y Diccionario EDT                                                                                     |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                   |

### 0.1.3 — EDT y Diccionario del EDT aprobados

| Campo                             | Contenido                                                                                                                                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Código EDT**                    | 0.1.3                                                                                                                                                                                            |
| **Denominación**                  | EDT y Diccionario del EDT aprobados                                                                                                                                                              |
| **Objetivo**                      | Descomponer el alcance en paquetes de trabajo gestionables y documentarlos.                                                                                                                      |
| **Descripción**                   | Estructura jerárquica Fase → Subproducto → Paquete de Trabajo, más la ficha descriptiva de cada paquete.                                                                                         |
| **Requisitos para iniciar**       | Scope Statement aprobado.                                                                                                                                                                        |
| **Actividades**                   | 0.1.3.1 Descomponer cada fase en subproductos · 0.1.3.2 Descomponer subproductos en paquetes de trabajo · 0.1.3.3 Elaborar ficha de diccionario por paquete · 0.1.3.4 Validar RACI con el equipo |
| **RACI**                          | Responsable: MA · Participa: IA · Apoya: GH, MM, EC, RP · Revisa: IA · Aprueba: MA                                                                                                               |
| **Fechas Programadas**            | Inicio: 08/Ago/2026 · Fin: 12/Ago/2026                                                                                                                                                           |
| **Criterios de Aceptación**       | Todo paquete de trabajo tiene código, responsable y criterios de aceptación definidos; sin paquetes huérfanos.                                                                                   |
| **Supuestos**                     | El equipo confirma disponibilidad y encaje de los roles asignados en el RACI.                                                                                                                    |
| **Riesgos**                       | Que la asignación de responsables no refleje las capacidades reales del equipo (ver observación de roles al inicio del documento).                                                               |
| **Recursos y Costos**             | Personal: MA, IA (+ validación de GH, MM, EC, RP) · Estimado: ~14 hs-persona                                                                                                                     |
| **Duración Estimada**             | 5 días                                                                                                                                                                                           |
| **Dependencias**                  | Antes: 0.1.2 Scope Statement · Después: 0.1.4 Cronograma detallado                                                                                                                               |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                                                       |

### 0.1.4 — Cronograma, presupuesto, interesados y riesgos aprobados

| Campo                             | Contenido                                                                                                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 0.1.4                                                                                                                                                                                 |
| **Denominación**                  | Cronograma, presupuesto, registro de interesados y de riesgos aprobados                                                                                                               |
| **Objetivo**                      | Establecer las líneas base de tiempo, costo, interesados y riesgos para ejecutar y controlar el proyecto.                                                                             |
| **Descripción**                   | Cronograma detallado por paquete de trabajo, presupuesto de horas, matriz de interesados y registro de riesgos (R1, R2, R3 del Acta y los que surjan del EDT).                        |
| **Requisitos para iniciar**       | EDT y Diccionario EDT aprobados.                                                                                                                                                      |
| **Actividades**                   | 0.1.4.1 Elaborar cronograma detallado (secuenciar paquetes) · 0.1.4.2 Elaborar presupuesto de horas · 0.1.4.3 Elaborar registro de interesados · 0.1.4.4 Elaborar registro de riesgos |
| **RACI**                          | Responsable: MA · Participa: IA · Apoya: GH, MM, EC, RP · Revisa: IA · Aprueba: AR                                                                                                    |
| **Fechas Programadas**            | Inicio: 13/Ago/2026 · Fin: 14/Ago/2026                                                                                                                                                |
| **Criterios de Aceptación**       | Documentos aprobados formalmente por el Sponsor antes del cierre del Hito 1.                                                                                                          |
| **Supuestos**                     | El Project Charter y el Scope Statement ya fueron aprobados.                                                                                                                          |
| **Riesgos**                       | Cambio de alcance del proyecto una vez aprobada la línea base.                                                                                                                        |
| **Recursos y Costos**             | Personal: MA, IA · Estimado: ~6 hs-persona                                                                                                                                            |
| **Duración Estimada**             | 2 días                                                                                                                                                                                |
| **Dependencias**                  | Antes: 0.1.3 EDT y Diccionario EDT · Después: Ejecución de Fases 1.0 a 5.0 (transversal)                                                                                              |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                                            |

---

## 1.0 Arquitectura Base y Planificación Técnica

### 1.1.1 — Entorno de desarrollo y repositorio configurados

| Campo                             | Contenido                                                                                                                                                                        |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 1.1.1                                                                                                                                                                            |
| **Denominación**                  | Entorno de desarrollo y repositorio configurados                                                                                                                                 |
| **Objetivo**                      | Disponer de un entorno de trabajo común y versionado para todo el equipo.                                                                                                        |
| **Descripción**                   | Configuración de repositorio Git, estructura de carpetas frontend/backend, entorno local (Docker o similar) y convenciones de código.                                            |
| **Requisitos para iniciar**       | Cronograma y presupuesto aprobados.                                                                                                                                              |
| **Actividades**                   | 1.1.1.1 Crear repositorio · 1.1.1.2 Definir estructura de carpetas y ramas (branching) · 1.1.1.3 Configurar entorno local reproducible · 1.1.1.4 Documentar guía de contribución |
| **RACI**                          | Responsable: EC · Participa: MM, GH, RP · Apoya: — · Revisa: MA · Aprueba: MA                                                                                                    |
| **Fechas Programadas**            | Inicio: 01/Ago/2026 · Fin: 05/Ago/2026                                                                                                                                           |
| **Criterios de Aceptación**       | Todo el equipo puede clonar el repo y levantar el entorno local sin errores.                                                                                                     |
| **Supuestos**                     | El equipo cuenta con acceso a GitHub/GitLab institucional o gratuito.                                                                                                            |
| **Riesgos**                       | Incompatibilidad de entornos locales entre miembros del equipo (distintos SO).                                                                                                   |
| **Recursos y Costos**             | Personal: EC, MM · Estimado: ~10 hs-persona                                                                                                                                      |
| **Duración Estimada**             | 4 días                                                                                                                                                                           |
| **Dependencias**                  | Antes: 0.1.4 · Después: 1.1.2 Prueba de concepto WFDB                                                                                                                            |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                                       |

### 1.1.2 — Prueba de concepto de lectura de señales (WFDB, consola) aprobada

| Campo                             | Contenido                                                                                                                                                                 |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 1.1.2                                                                                                                                                                     |
| **Denominación**                  | Prueba de concepto de lectura de señales vía consola (librería WFDB)                                                                                                      |
| **Objetivo**                      | Validar técnicamente la viabilidad de leer y parsear archivos .edf antes de invertir en el desarrollo completo.                                                           |
| **Descripción**                   | Script de consola que usa la librería WFDB (Wave Form Data Base) para leer un archivo .edf de prueba y extraer frecuencia de muestreo y canales.                          |
| **Requisitos para iniciar**       | Entorno de desarrollo configurado.                                                                                                                                        |
| **Actividades**                   | 1.1.2.1 Investigar librería WFDB · 1.1.2.2 Conseguir archivo .edf de prueba · 1.1.2.3 Implementar script de lectura por consola · 1.1.2.4 Validar extracción de metadatos |
| **RACI**                          | Responsable: GH · Participa: EC · Apoya: — · Revisa: MA · Aprueba: MA                                                                                                     |
| **Fechas Programadas**            | Inicio: 06/Ago/2026 · Fin: 14/Ago/2026                                                                                                                                    |
| **Criterios de Aceptación**       | El script lee al menos un archivo .edf real y muestra frecuencia de muestreo y canales por consola sin errores.                                                           |
| **Supuestos**                     | Es posible conseguir un archivo .edf de prueba público (PhysioNet) antes de contar con datos reales de las facultades.                                                    |
| **Riesgos**                       | R1 del Acta: retraso en la entrega de datos reales — mitigado usando fuentes públicas desde este paquete.                                                                 |
| **Recursos y Costos**             | Personal: GH, EC · Estimado: ~25 hs-persona                                                                                                                               |
| **Duración Estimada**             | 7 días hábiles                                                                                                                                                            |
| **Dependencias**                  | Antes: 1.1.1 · Después: 1.2.1 Definición de arquitectura                                                                                                                  |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                                |

### 1.2.1 — Arquitectura y stack tecnológico definidos

| Campo                             | Contenido                                                                                                                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Código EDT**                    | 1.2.1                                                                                                                                                                          |
| **Denominación**                  | Definición de arquitectura y tecnologías aprobada                                                                                                                              |
| **Objetivo**                      | Fijar la arquitectura técnica (frontend, backend, base de datos, hosting) que usará todo el desarrollo posterior.                                                              |
| **Descripción**                   | Documento de arquitectura: stack elegido, justificación, diagrama de componentes, decisión de motor de renderizado (Canvas vs WebGL) y proveedor cloud gratuito.               |
| **Requisitos para iniciar**       | Prueba de concepto WFDB aprobada.                                                                                                                                              |
| **Actividades**                   | 1.2.1.1 Evaluar alternativas de stack · 1.2.1.2 Definir motor de renderizado del visor · 1.2.1.3 Elegir proveedor cloud gratuito · 1.2.1.4 Documentar decisión de arquitectura |
| **RACI**                          | Responsable: EC · Participa: GH, MM, RP · Apoya: — · Revisa: MA · Aprueba: MA                                                                                                  |
| **Fechas Programadas**            | Inicio: 11/Ago/2026 · Fin: 14/Ago/2026                                                                                                                                         |
| **Criterios de Aceptación**       | Documento de arquitectura aprobado por el equipo completo, sin decisiones pendientes de tecnología.                                                                            |
| **Supuestos**                     | El hosting elegido cumple la restricción de $0 costo recurrente.                                                                                                               |
| **Riesgos**                       | R2 del Acta: elegir un stack que no soporte renderizado fluido de señales extensas.                                                                                            |
| **Recursos y Costos**             | Personal: EC, GH, MM, RP · Estimado: ~10 hs-persona                                                                                                                            |
| **Duración Estimada**             | 4 días                                                                                                                                                                         |
| **Dependencias**                  | Antes: 1.1.2 · Después: 2.1.1 Diseño de API y BD                                                                                                                               |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                                     |

---

## 2.0 Desarrollo del Motor Backend

### 2.1.1 — Modelo de datos y esquema de BD aprobado

| Campo                             | Contenido                                                                                                                                |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 2.1.1                                                                                                                                    |
| **Denominación**                  | Modelo de datos y esquema de base de datos aprobado                                                                                      |
| **Objetivo**                      | Definir cómo se almacenan usuarios, señales, metadatos y anotaciones.                                                                    |
| **Descripción**                   | Modelo entidad-relación cubriendo usuarios/roles, catálogo de señales, metadatos EDF y estructura preparada para anotaciones (Fase 4.0). |
| **Requisitos para iniciar**       | Arquitectura y stack aprobados.                                                                                                          |
| **Actividades**                   | 2.1.1.1 Modelar entidades · 2.1.1.2 Definir relaciones y claves · 2.1.1.3 Revisar cumplimiento de anonimización (RNF-04)                 |
| **RACI**                          | Responsable: EC · Participa: GH · Apoya: — · Revisa: MA · Aprueba: MA                                                                    |
| **Fechas Programadas**            | Inicio: 15/Ago/2026 · Fin: 18/Ago/2026                                                                                                   |
| **Criterios de Aceptación**       | Modelo revisado no almacena campos que permitan reidentificar pacientes (QR-02).                                                         |
| **Supuestos**                     | Las facultades proveerán la estructura de metadatos esperada en los archivos .edf.                                                       |
| **Riesgos**                       | Cambios tardíos en requisitos de anonimización que obliguen a rediseñar el modelo.                                                       |
| **Recursos y Costos**             | Personal: EC, GH · Estimado: ~12 hs-persona                                                                                              |
| **Duración Estimada**             | 4 días                                                                                                                                   |
| **Dependencias**                  | Antes: 1.2.1 · Después: 2.1.2 Diseño de API REST                                                                                         |
| **Consideraciones Contractuales** | No aplica.                                                                                                                               |

### 2.1.2 — Diseño de API REST aprobado

| Campo                             | Contenido                                                                                                                                    |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 2.1.2                                                                                                                                        |
| **Denominación**                  | Diseño de API REST aprobado                                                                                                                  |
| **Objetivo**                      | Definir los endpoints, contratos y formatos de respuesta antes de implementar.                                                               |
| **Descripción**                   | Especificación de endpoints para autenticación, carga/descarga de señales, streaming de muestras y (a futuro) anotaciones.                   |
| **Requisitos para iniciar**       | Modelo de datos aprobado.                                                                                                                    |
| **Actividades**                   | 2.1.2.1 Definir endpoints y verbos HTTP · 2.1.2.2 Definir formato JSON de streaming con metadatos · 2.1.2.3 Documentar API (OpenAPI/Swagger) |
| **RACI**                          | Responsable: GH · Participa: EC, MM · Apoya: — · Revisa: MA · Aprueba: MA                                                                    |
| **Fechas Programadas**            | Inicio: 19/Ago/2026 · Fin: 22/Ago/2026                                                                                                       |
| **Criterios de Aceptación**       | Documentación de API revisada y aprobada por el equipo backend antes de comenzar la implementación.                                          |
| **Supuestos**                     | El formato de streaming JSON propuesto es compatible con el motor de renderizado elegido en 1.2.1.                                           |
| **Riesgos**                       | Que el contrato de API deba cambiar durante el desarrollo del frontend, generando retrabajo.                                                 |
| **Recursos y Costos**             | Personal: GH, EC · Estimado: ~10 hs-persona                                                                                                  |
| **Duración Estimada**             | 4 días                                                                                                                                       |
| **Dependencias**                  | Antes: 2.1.1 · Después: 2.2.1 Implementación autenticación                                                                                   |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                   |

### 2.2.1 — Módulo de autenticación y roles implementado

| Campo                             | Contenido                                                                                                                                                              |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 2.2.1                                                                                                                                                                  |
| **Denominación**                  | Módulo de autenticación y roles implementado                                                                                                                           |
| **Objetivo**                      | Controlar el acceso diferenciando Administrador/Bioingeniería de Consultor/Estudiante-Docente (RF-01).                                                                 |
| **Descripción**                   | Registro/login, manejo de sesión/token y control de permisos por rol.                                                                                                  |
| **Requisitos para iniciar**       | Diseño de API aprobado.                                                                                                                                                |
| **Actividades**                   | 2.2.1.1 Implementar registro/login · 2.2.1.2 Implementar manejo de sesión/token · 2.2.1.3 Implementar control de acceso por rol · 2.2.1.4 Pruebas unitarias del módulo |
| **RACI**                          | Responsable: GH · Participa: EC · Apoya: MM · Revisa: MA · Aprueba: MA                                                                                                 |
| **Fechas Programadas**            | Inicio: 23/Ago/2026 · Fin: 28/Ago/2026                                                                                                                                 |
| **Criterios de Aceptación**       | Un usuario Administrador y uno Consultor obtienen accesos distintos verificables en pruebas.                                                                           |
| **Supuestos**                     | No se requiere integración con sistema de identidad institucional de la UNViMe.                                                                                        |
| **Riesgos**                       | Vulnerabilidades de seguridad en el manejo de sesiones si no se prueba a fondo.                                                                                        |
| **Recursos y Costos**             | Personal: GH, EC · Estimado: ~18 hs-persona                                                                                                                            |
| **Duración Estimada**             | 6 días                                                                                                                                                                 |
| **Dependencias**                  | Antes: 2.1.2 · Después: 2.2.2 Ingesta y parseo EDF                                                                                                                     |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                             |

### 2.2.2 — Módulo de ingesta y parseo EDF implementado

| Campo                             | Contenido                                                                                                                                                                              |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 2.2.2                                                                                                                                                                                  |
| **Denominación**                  | Módulo de ingesta y parseo de archivos EDF implementado                                                                                                                                |
| **Objetivo**                      | Permitir la carga de archivos .edf con extracción automática de metadatos (RF-02).                                                                                                     |
| **Descripción**                   | Carga de archivo, verificación de formato .edf, extracción de frecuencia de muestreo y número de canales, almacenamiento del registro.                                                 |
| **Requisitos para iniciar**       | Módulo de autenticación implementado; POC de lectura WFDB validada (1.1.2).                                                                                                            |
| **Actividades**                   | 2.2.2.1 Implementar endpoint de carga · 2.2.2.2 Implementar verificación de formato .edf · 2.2.2.3 Implementar extracción de metadatos · 2.2.2.4 Pruebas con archivos reales/de prueba |
| **RACI**                          | Responsable: GH · Participa: EC · Apoya: MM · Revisa: MA · Aprueba: MA                                                                                                                 |
| **Fechas Programadas**            | Inicio: 29/Ago/2026 · Fin: 05/Sep/2026                                                                                                                                                 |
| **Criterios de Aceptación**       | El sistema rechaza archivos no-.edf y extrae correctamente metadatos de al menos 5 archivos de prueba distintos.                                                                       |
| **Supuestos**                     | Se dispone de un conjunto inicial de señales de prueba públicas (mitigación R1).                                                                                                       |
| **Riesgos**                       | R1 del Acta: demora en archivos reales de las facultades — mitigado con datos de PhysioNet.                                                                                            |
| **Recursos y Costos**             | Personal: GH, EC · Estimado: ~25 hs-persona                                                                                                                                            |
| **Duración Estimada**             | 7 días hábiles                                                                                                                                                                         |
| **Dependencias**                  | Antes: 2.2.1 · Después: 2.2.3 API de streaming                                                                                                                                         |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                                             |

### 2.2.3 — API de streaming de señales (JSON + metadatos) implementada

| Campo                             | Contenido                                                                                                                                                     |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 2.2.3                                                                                                                                                         |
| **Denominación**                  | API de streaming de muestras biomédicas implementada                                                                                                          |
| **Objetivo**                      | Entregar al frontend las muestras de señal en formato consumible para el visor.                                                                               |
| **Descripción**                   | Endpoint(s) de streaming/paginado de muestras en JSON con metadatos, optimizado para grandes volúmenes (chunking).                                            |
| **Requisitos para iniciar**       | Módulo de ingesta y parseo implementado.                                                                                                                      |
| **Actividades**                   | 2.2.3.1 Implementar streaming/chunking de muestras · 2.2.3.2 Implementar endpoint de exportación EDF (RF-05) · 2.2.3.3 Pruebas de carga con archivos extensos |
| **RACI**                          | Responsable: GH · Participa: EC, MM · Apoya: — · Revisa: MA · Aprueba: MA                                                                                     |
| **Fechas Programadas**            | Inicio: 06/Sep/2026 · Fin: 11/Sep/2026                                                                                                                        |
| **Criterios de Aceptación**       | La API entrega streaming estable para archivos de duración extensa sin timeouts; exportación reproduce un EDF válido.                                         |
| **Supuestos**                     | El volumen de datos de las señales de prueba es representativo de los reales.                                                                                 |
| **Riesgos**                       | R2 del Acta: latencia/congelamiento si el streaming no está bien optimizado — mitigado con chunking.                                                          |
| **Recursos y Costos**             | Personal: GH, EC, MM · Estimado: ~15 hs-persona                                                                                                               |
| **Duración Estimada**             | 6 días                                                                                                                                                        |
| **Dependencias**                  | Antes: 2.2.2 · Después: 2.3.1 Pruebas backend                                                                                                                 |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                    |

### 2.3.1 — Pruebas unitarias e integración de backend aprobadas

| Campo                             | Contenido                                                                                                                          |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 2.3.1                                                                                                                              |
| **Denominación**                  | Pruebas unitarias e integración de backend aprobadas                                                                               |
| **Objetivo**                      | Asegurar que el motor backend funciona de forma confiable antes de integrarlo con el frontend.                                     |
| **Descripción**                   | Suite de pruebas automatizadas sobre autenticación, ingesta/parseo y streaming; reporte de cobertura.                              |
| **Requisitos para iniciar**       | API de streaming implementada.                                                                                                     |
| **Actividades**                   | 2.3.1.1 Escribir pruebas unitarias por módulo · 2.3.1.2 Escribir pruebas de integración · 2.3.1.3 Ejecutar y documentar resultados |
| **RACI**                          | Responsable: GH · Participa: EC · Apoya: — · Revisa: MA · Aprueba: MA                                                              |
| **Fechas Programadas**            | Inicio: 12/Sep/2026 (paralelo al inicio de Fase 3.0) · Fin: 15/Sep/2026                                                            |
| **Criterios de Aceptación**       | Sin fallas críticas abiertas en el reporte de pruebas de backend.                                                                  |
| **Supuestos**                     | El equipo cuenta con tiempo para pruebas sin bloquear el arranque del frontend.                                                    |
| **Riesgos**                       | Descubrir errores críticos tarde, que impacten el cronograma de la Fase 3.0.                                                       |
| **Recursos y Costos**             | Personal: GH, EC · Estimado: ~10 hs-persona                                                                                        |
| **Duración Estimada**             | 4 días                                                                                                                             |
| **Dependencias**                  | Antes: 2.2.3 · Después: 3.2.3 Integración frontend-backend                                                                         |
| **Consideraciones Contractuales** | No aplica.                                                                                                                         |

---

## 3.0 Desarrollo del Visor Frontend

### 3.1.1 — Mockups y flujo de navegación aprobados

| Campo                             | Contenido                                                                                                                                           |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 3.1.1                                                                                                                                               |
| **Denominación**                  | Mockups y flujo de navegación aprobados                                                                                                             |
| **Objetivo**                      | Validar la experiencia de usuario antes de programar la interfaz.                                                                                   |
| **Descripción**                   | Wireframes/mockups de las pantallas principales (login, catálogo, visor, anotaciones) y flujo de navegación entre ellas.                            |
| **Requisitos para iniciar**       | Pruebas de backend en curso o completas (2.3.1).                                                                                                    |
| **Actividades**                   | 3.1.1.1 Diseñar wireframes de pantallas clave · 3.1.1.2 Definir flujo de navegación · 3.1.1.3 Validar usabilidad con 1-2 usuarios internos (RNF-01) |
| **RACI**                          | Responsable: RP · Participa: MM · Apoya: — · Revisa: MA · Aprueba: MA                                                                               |
| **Fechas Programadas**            | Inicio: 12/Sep/2026 · Fin: 16/Sep/2026                                                                                                              |
| **Criterios de Aceptación**       | Mockups aprobados por el equipo, sin pantallas clave pendientes de definir.                                                                         |
| **Supuestos**                     | Los usuarios finales no tienen conocimientos de programación (RNF-01), por lo que la UI debe ser simple.                                            |
| **Riesgos**                       | Que el diseño no contemple todos los controles necesarios del visor (zoom, paneo, amplitud, canales).                                               |
| **Recursos y Costos**             | Personal: RP, MM · Estimado: ~12 hs-persona                                                                                                         |
| **Duración Estimada**             | 5 días                                                                                                                                              |
| **Dependencias**                  | Antes: 2.3.1 (en paralelo) · Después: 3.2.1 Implementación del visor                                                                                |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                          |

### 3.2.1 — Visor Canvas/WebGL con paneo, zoom y amplitud implementado

| Campo                             | Contenido                                                                                                                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 3.2.1                                                                                                                                                                                       |
| **Denominación**                  | Visor gráfico (Canvas/WebGL) con paneo, zoom temporal y ajuste de amplitud                                                                                                                  |
| **Objetivo**                      | Entregar la funcionalidad central del producto: visualización interactiva de señales (RF-03).                                                                                               |
| **Descripción**                   | Componente de renderizado de la onda con controles de paneo continuo, zoom temporal y ajuste de amplitud, manteniendo mínimo 30 FPS (RNF-02).                                               |
| **Requisitos para iniciar**       | Mockups aprobados.                                                                                                                                                                          |
| **Actividades**                   | 3.2.1.1 Implementar renderizado base (Canvas/WebGL) · 3.2.1.2 Implementar controles de paneo y zoom · 3.2.1.3 Implementar ajuste de amplitud · 3.2.1.4 Optimizar rendimiento de renderizado |
| **RACI**                          | Responsable: RP · Participa: MM · Apoya: — · Revisa: MA · Aprueba: MA                                                                                                                       |
| **Fechas Programadas**            | Inicio: 17/Sep/2026 · Fin: 03/Oct/2026                                                                                                                                                      |
| **Criterios de Aceptación**       | Renderiza al menos 100 muestras simultáneas con latencia de carga inicial < 10 s; desplazamiento continuo a ≥30 FPS.                                                                        |
| **Supuestos**                     | El stack elegido en 1.2.1 soporta el rendimiento requerido.                                                                                                                                 |
| **Riesgos**                       | R2 del Acta: congelamiento del navegador con registros extensos.                                                                                                                            |
| **Recursos y Costos**             | Personal: RP, MM · Estimado: ~60 hs-persona                                                                                                                                                 |
| **Duración Estimada**             | 13 días hábiles                                                                                                                                                                             |
| **Dependencias**                  | Antes: 3.1.1 · Después: 3.2.2 Selección de canales                                                                                                                                          |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                                                  |

### 3.2.2 — Selección de canales implementada

| Campo                             | Contenido                                                                                                                                      |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 3.2.2                                                                                                                                          |
| **Denominación**                  | Selección de canales implementada                                                                                                              |
| **Objetivo**                      | Permitir al usuario elegir qué canales de la señal visualizar.                                                                                 |
| **Descripción**                   | Interfaz para mostrar/ocultar canales disponibles en el registro cargado.                                                                      |
| **Requisitos para iniciar**       | Visor base implementado.                                                                                                                       |
| **Actividades**                   | 3.2.2.1 Listar canales disponibles desde metadatos · 3.2.2.2 Implementar selección múltiple · 3.2.2.3 Sincronizar selección con el renderizado |
| **RACI**                          | Responsable: RP · Participa: MM · Apoya: — · Revisa: MA · Aprueba: MA                                                                          |
| **Fechas Programadas**            | Inicio: 04/Oct/2026 · Fin: 08/Oct/2026                                                                                                         |
| **Criterios de Aceptación**       | El usuario puede activar/desactivar canales y el visor se actualiza sin recargar la página.                                                    |
| **Supuestos**                     | Los metadatos de canales llegan correctamente desde la API (2.2.3).                                                                            |
| **Riesgos**                       | Inconsistencias entre metadatos del archivo y canales realmente disponibles.                                                                   |
| **Recursos y Costos**             | Personal: RP, MM · Estimado: ~15 hs-persona                                                                                                    |
| **Duración Estimada**             | 5 días                                                                                                                                         |
| **Dependencias**                  | Antes: 3.2.1 · Después: 3.2.3 Integración frontend-backend                                                                                     |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                     |

### 3.2.3 — Integración frontend-backend (consumo de API) implementada

| Campo                             | Contenido                                                                                                                                         |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 3.2.3                                                                                                                                             |
| **Denominación**                  | Integración frontend-backend implementada                                                                                                         |
| **Objetivo**                      | Conectar el visor y el catálogo con la API real de backend, reemplazando datos mock.                                                              |
| **Descripción**                   | Consumo de endpoints de autenticación, catálogo, streaming y exportación desde el frontend.                                                       |
| **Requisitos para iniciar**       | Selección de canales implementada; pruebas de backend aprobadas (2.3.1).                                                                          |
| **Actividades**                   | 3.2.3.1 Integrar autenticación · 3.2.3.2 Integrar catálogo de señales · 3.2.3.3 Integrar streaming en el visor · 3.2.3.4 Integrar exportación EDF |
| **RACI**                          | Responsable: MM · Participa: RP, GH · Apoya: — · Revisa: MA · Aprueba: MA                                                                         |
| **Fechas Programadas**            | Inicio: 09/Oct/2026 · Fin: 16/Oct/2026                                                                                                            |
| **Criterios de Aceptación**       | Flujo completo end-to-end (login → catálogo → visualización → exportación) funcionando sin datos simulados.                                       |
| **Supuestos**                     | Los contratos de API definidos en 2.1.2 no cambiaron durante el desarrollo.                                                                       |
| **Riesgos**                       | Desalineación entre el contrato de API y lo realmente implementado en backend.                                                                    |
| **Recursos y Costos**             | Personal: MM, RP, GH · Estimado: ~25 hs-persona                                                                                                   |
| **Duración Estimada**             | 6 días                                                                                                                                            |
| **Dependencias**                  | Antes: 3.2.2, 2.3.1 · Después: 3.3.1 Pruebas de rendimiento                                                                                       |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                        |

### 3.3.1 — Pruebas de rendimiento (30 FPS) aprobadas

| Campo                             | Contenido                                                                                                                                                             |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 3.3.1                                                                                                                                                                 |
| **Denominación**                  | Pruebas de rendimiento del visor aprobadas                                                                                                                            |
| **Objetivo**                      | Confirmar que el visor cumple los objetivos de rendimiento antes del cierre de la fase (hito 23/Oct).                                                                 |
| **Descripción**                   | Pruebas de carga inicial (<10 s), FPS durante desplazamiento continuo (≥30) y comportamiento con archivos extensos.                                                   |
| **Requisitos para iniciar**       | Integración frontend-backend completa.                                                                                                                                |
| **Actividades**                   | 3.3.1.1 Medir latencia de carga inicial · 3.3.1.2 Medir FPS durante desplazamiento · 3.3.1.3 Probar con archivos de distinta duración · 3.3.1.4 Documentar resultados |
| **RACI**                          | Responsable: RP · Participa: MM, GH · Apoya: — · Revisa: MA · Aprueba: MA                                                                                             |
| **Fechas Programadas**            | Inicio: 17/Oct/2026 · Fin: 23/Oct/2026                                                                                                                                |
| **Criterios de Aceptación**       | Objetivo 1 del Acta cumplido: ≥100 muestras simultáneas, latencia <10 s, ≥30 FPS, antes del 23/Oct/2026.                                                              |
| **Supuestos**                     | El equipo de pruebas usa hardware/navegadores representativos de los usuarios finales.                                                                                |
| **Riesgos**                       | No alcanzar el rendimiento objetivo a tiempo, comprometiendo el Hito 3.                                                                                               |
| **Recursos y Costos**             | Personal: RP, MM, GH · Estimado: ~15 hs-persona                                                                                                                       |
| **Duración Estimada**             | 5 días                                                                                                                                                                |
| **Dependencias**                  | Antes: 3.2.3 · Después: 4.1.1 Diseño de anotaciones                                                                                                                   |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                            |

---

## 4.0 Módulo de Anotaciones

### 4.1.1 — Modelo de datos de anotaciones aprobado

| Campo                             | Contenido                                                                                                                           |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 4.1.1                                                                                                                               |
| **Denominación**                  | Modelo de datos de anotaciones aprobado                                                                                             |
| **Objetivo**                      | Definir cómo se estructuran y persisten los marcadores de eventos fisiológicos.                                                     |
| **Descripción**                   | Modelo de datos para anotaciones: tipo de evento, posición temporal, canal asociado, autor, timestamp.                              |
| **Requisitos para iniciar**       | Pruebas de rendimiento del visor aprobadas.                                                                                         |
| **Actividades**                   | 4.1.1.1 Modelar entidad de anotación · 4.1.1.2 Relacionar anotación con señal y canal · 4.1.1.3 Definir permisos de edición por rol |
| **RACI**                          | Responsable: EC · Participa: GH · Apoya: — · Revisa: MA · Aprueba: MA                                                               |
| **Fechas Programadas**            | Inicio: 24/Oct/2026 · Fin: 27/Oct/2026                                                                                              |
| **Criterios de Aceptación**       | Modelo revisado, soporta múltiples anotaciones por señal sin pérdida de referencia temporal.                                        |
| **Supuestos**                     | Solo usuarios autenticados (Consultor o Administrador) pueden crear anotaciones.                                                    |
| **Riesgos**                       | Que el modelo no escale bien si un registro tiene muchas anotaciones.                                                               |
| **Recursos y Costos**             | Personal: EC, GH · Estimado: ~8 hs-persona                                                                                          |
| **Duración Estimada**             | 4 días                                                                                                                              |
| **Dependencias**                  | Antes: 3.3.1 · Después: 4.2.1 Módulo Scribe                                                                                         |
| **Consideraciones Contractuales** | No aplica.                                                                                                                          |

### 4.2.1 — Módulo Scribe (creación/edición/guardado) implementado

| Campo                             | Contenido                                                                                                                                               |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 4.2.1                                                                                                                                                   |
| **Denominación**                  | Módulo Scribe de anotaciones implementado                                                                                                               |
| **Objetivo**                      | Permitir marcar eventos fisiológicos directamente sobre la onda (RF-04).                                                                                |
| **Descripción**                   | Herramientas en el visor para crear, editar y eliminar anotaciones sobre la señal, integradas al frontend.                                              |
| **Requisitos para iniciar**       | Modelo de datos de anotaciones aprobado.                                                                                                                |
| **Actividades**                   | 4.2.1.1 Implementar UI de marcado sobre la onda · 4.2.1.2 Implementar edición/eliminación de anotaciones · 4.2.1.3 Conectar con backend de persistencia |
| **RACI**                          | Responsable: RP · Participa: GH, EC · Apoya: MM · Revisa: MA · Aprueba: MA                                                                              |
| **Fechas Programadas**            | Inicio: 28/Oct/2026 · Fin: 05/Nov/2026                                                                                                                  |
| **Criterios de Aceptación**       | El usuario puede crear, editar y eliminar una anotación y verla persistida tras recargar la página.                                                     |
| **Supuestos**                     | El rendimiento del visor (30 FPS) no se degrada al agregar anotaciones.                                                                                 |
| **Riesgos**                       | Conflictos de sincronización si dos usuarios anotan el mismo registro simultáneamente.                                                                  |
| **Recursos y Costos**             | Personal: RP, GH, EC · Estimado: ~25 hs-persona                                                                                                         |
| **Duración Estimada**             | 7 días hábiles                                                                                                                                          |
| **Dependencias**                  | Antes: 4.1.1 · Después: 4.2.2 Persistencia en BD                                                                                                        |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                              |

### 4.2.2 — Persistencia de anotaciones en base de datos implementada

| Campo                             | Contenido                                                                                                                                 |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 4.2.2                                                                                                                                     |
| **Denominación**                  | Persistencia de anotaciones en base de datos implementada                                                                                 |
| **Objetivo**                      | Garantizar que las anotaciones queden guardadas de forma confiable y recuperable.                                                         |
| **Descripción**                   | Endpoints de creación/lectura/actualización/eliminación (CRUD) de anotaciones y pruebas de persistencia.                                  |
| **Requisitos para iniciar**       | Módulo Scribe implementado en frontend.                                                                                                   |
| **Actividades**                   | 4.2.2.1 Implementar endpoints CRUD de anotaciones · 4.2.2.2 Pruebas de persistencia e integridad · 4.2.2.3 Pruebas de concurrencia básica |
| **RACI**                          | Responsable: GH · Participa: EC · Apoya: — · Revisa: MA · Aprueba: MA                                                                     |
| **Fechas Programadas**            | Inicio: 06/Nov/2026 · Fin: 10/Nov/2026                                                                                                    |
| **Criterios de Aceptación**       | Cero pérdida de datos en pruebas de guardado repetido; anotaciones recuperables tras reinicio del servidor.                               |
| **Supuestos**                     | El volumen de anotaciones esperado es manejable por la base de datos elegida sin optimizaciones adicionales.                              |
| **Riesgos**                       | Pérdida de anotaciones por fallos no controlados en el guardado.                                                                          |
| **Recursos y Costos**             | Personal: GH, EC · Estimado: ~10 hs-persona                                                                                               |
| **Duración Estimada**             | 4 días                                                                                                                                    |
| **Dependencias**                  | Antes: 4.2.1 · Después: 5.1.1 Pruebas de estrés                                                                                           |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                |

---

## 5.0 QA, Optimización y Entrega Final

### 5.1.1 — Pruebas de estrés y carga aprobadas

| Campo                             | Contenido                                                                                                             |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 5.1.1                                                                                                                 |
| **Denominación**                  | Pruebas de estrés y carga aprobadas                                                                                   |
| **Objetivo**                      | Verificar la estabilidad del sistema bajo condiciones exigentes antes del despliegue final.                           |
| **Descripción**                   | Pruebas con múltiples usuarios concurrentes, archivos extensos y transferencias simultáneas.                          |
| **Requisitos para iniciar**       | Persistencia de anotaciones implementada (todos los módulos funcionales completos).                                   |
| **Actividades**                   | 5.1.1.1 Diseñar escenarios de estrés · 5.1.1.2 Ejecutar pruebas de carga · 5.1.1.3 Registrar y corregir bugs críticos |
| **RACI**                          | Responsable: GH · Participa: EC, RP, MM · Apoya: — · Revisa: MA · Aprueba: MA                                         |
| **Fechas Programadas**            | Inicio: 11/Nov/2026 · Fin: 15/Nov/2026                                                                                |
| **Criterios de Aceptación**       | Cero fallas críticas abiertas en el reporte de estrés (QR-01).                                                        |
| **Supuestos**                     | El catálogo ya cuenta con al menos 50 conjuntos de señales cargados para pruebas realistas.                           |
| **Riesgos**                       | Encontrar fallas críticas tarde, con poco margen antes del cierre del 27/Nov.                                         |
| **Recursos y Costos**             | Personal: GH, EC, RP, MM · Estimado: ~15 hs-persona                                                                   |
| **Duración Estimada**             | 5 días                                                                                                                |
| **Dependencias**                  | Antes: 4.2.2 · Después: 5.1.2 Pruebas cross-browser                                                                   |
| **Consideraciones Contractuales** | No aplica.                                                                                                            |

### 5.1.2 — Pruebas cross-browser aprobadas

| Campo                             | Contenido                                                                                                                                                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 5.1.2                                                                                                                                                                           |
| **Denominación**                  | Pruebas cross-browser aprobadas                                                                                                                                                 |
| **Objetivo**                      | Confirmar equivalencia funcional en los navegadores soportados (RNF-03, QR-03).                                                                                                 |
| **Descripción**                   | Ejecución de casos de prueba funcionales en Chrome, Firefox y Edge, comparando resultados.                                                                                      |
| **Requisitos para iniciar**       | Pruebas de estrés aprobadas.                                                                                                                                                    |
| **Actividades**                   | 5.1.2.1 Ejecutar casos de prueba en Chrome · 5.1.2.2 Ejecutar casos de prueba en Firefox · 5.1.2.3 Ejecutar casos de prueba en Edge · 5.1.2.4 Documentar diferencias y corregir |
| **RACI**                          | Responsable: RP · Participa: GH · Apoya: MM · Revisa: MA · Aprueba: MA                                                                                                          |
| **Fechas Programadas**            | Inicio: 16/Nov/2026 · Fin: 19/Nov/2026                                                                                                                                          |
| **Criterios de Aceptación**       | Sin diferencias funcionales perceptibles entre navegadores en las pruebas cruzadas.                                                                                             |
| **Supuestos**                     | El equipo tiene acceso a los tres navegadores en al menos un sistema operativo cada uno.                                                                                        |
| **Riesgos**                       | Incompatibilidades específicas de un navegador con el motor de renderizado (Canvas/WebGL).                                                                                      |
| **Recursos y Costos**             | Personal: RP, GH · Estimado: ~8 hs-persona                                                                                                                                      |
| **Duración Estimada**             | 4 días                                                                                                                                                                          |
| **Dependencias**                  | Antes: 5.1.1 · Después: 5.1.3 Auditoría de anonimización                                                                                                                        |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                                      |

### 5.1.3 — Auditoría de anonimización aprobada

| Campo                             | Contenido                                                                                                                                              |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Código EDT**                    | 5.1.3                                                                                                                                                  |
| **Denominación**                  | Auditoría de anonimización aprobada                                                                                                                    |
| **Objetivo**                      | Certificar que ningún dato almacenado permite reidentificar a un paciente real (QR-02, RNF-04).                                                        |
| **Descripción**                   | Revisión técnica del modelo de datos y de los registros cargados, contrastando contra criterios éticos de salud.                                       |
| **Requisitos para iniciar**       | Pruebas cross-browser aprobadas.                                                                                                                       |
| **Actividades**                   | 5.1.3.1 Revisar campos almacenados por registro · 5.1.3.2 Verificar ausencia de metadatos identificables · 5.1.3.3 Documentar hallazgos y correcciones |
| **RACI**                          | Responsable: EC · Participa: GH · Apoya: — · Revisa: MA · Aprueba: MA                                                                                  |
| **Fechas Programadas**            | Inicio: 20/Nov/2026 · Fin: 21/Nov/2026                                                                                                                 |
| **Criterios de Aceptación**       | Auditoría sin hallazgos de datos reidentificables; informe firmado.                                                                                    |
| **Supuestos**                     | Los archivos provistos por las facultades ya llegaron anonimizados en origen.                                                                          |
| **Riesgos**                       | Que un archivo real llegue sin anonimizar correctamente y deba rechazarse cerca del cierre.                                                            |
| **Recursos y Costos**             | Personal: EC, GH · Estimado: ~6 hs-persona                                                                                                             |
| **Duración Estimada**             | 2 días                                                                                                                                                 |
| **Dependencias**                  | Antes: 5.1.2 · Después: 5.2.1 Despliegue en producción                                                                                                 |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                             |

### 5.2.1 — Despliegue en producción (Release 1.0) aprobado

| Campo                             | Contenido                                                                                                                                                               |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 5.2.1                                                                                                                                                                   |
| **Denominación**                  | Despliegue en producción — Release 1.0                                                                                                                                  |
| **Objetivo**                      | Poner el sistema en funcionamiento definitivo para su uso académico.                                                                                                    |
| **Descripción**                   | Despliegue en servidor institucional de la UNViMe o plataforma cloud gratuita (Vercel/Render), incluyendo configuración de dominio/URL de acceso.                       |
| **Requisitos para iniciar**       | Auditoría de anonimización aprobada.                                                                                                                                    |
| **Actividades**                   | 5.2.1.1 Configurar entorno de producción · 5.2.1.2 Desplegar backend y frontend · 5.2.1.3 Verificar URL de producción funcionando · 5.2.1.4 Configurar monitoreo básico |
| **RACI**                          | Responsable: EC · Participa: MM · Apoya: GH · Revisa: MA · Aprueba: AR                                                                                                  |
| **Fechas Programadas**            | Inicio: 22/Nov/2026 · Fin: 24/Nov/2026                                                                                                                                  |
| **Criterios de Aceptación**       | La URL de producción responde correctamente y aloja la versión Release 1.0 (TR-03), a costo $0 de infraestructura comercial.                                            |
| **Supuestos**                     | La UNViMe garantiza disponibilidad de infraestructura o permisos cloud en tiempo y forma.                                                                               |
| **Riesgos**                       | Indisponibilidad de la infraestructura institucional cerca de la fecha límite.                                                                                          |
| **Recursos y Costos**             | Personal: EC, MM, GH · Estimado: ~12 hs-persona                                                                                                                         |
| **Duración Estimada**             | 3 días                                                                                                                                                                  |
| **Dependencias**                  | Antes: 5.1.3 · Después: 5.2.2 Documentación y manuales                                                                                                                  |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                              |

### 5.2.2 — Documentación técnica y manuales de usuario entregados

| Campo                             | Contenido                                                                                                                                    |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 5.2.2                                                                                                                                        |
| **Denominación**                  | Documentación técnica y manuales de usuario entregados                                                                                       |
| **Objetivo**                      | Garantizar la mantenibilidad del sistema y facilitar su uso sin soporte técnico directo (RNF-01).                                            |
| **Descripción**                   | Documentación de arquitectura, componentes, API y dependencias; manuales para administradores y usuarios finales.                            |
| **Requisitos para iniciar**       | Despliegue en producción aprobado.                                                                                                           |
| **Actividades**                   | 5.2.2.1 Redactar documentación técnica de arquitectura · 5.2.2.2 Redactar manual de administrador · 5.2.2.3 Redactar manual de usuario final |
| **RACI**                          | Responsable: IA · Participa: EC, GH, RP, MM · Apoya: — · Revisa: MA · Aprueba: MA                                                            |
| **Fechas Programadas**            | Inicio: 24/Nov/2026 · Fin: 26/Nov/2026                                                                                                       |
| **Criterios de Aceptación**       | Documentación permite a un tercero entender la arquitectura sin consultar al equipo original.                                                |
| **Supuestos**                     | No se requiere traducción a otro idioma.                                                                                                     |
| **Riesgos**                       | Documentación incompleta si se prioriza el cierre técnico sobre la redacción.                                                                |
| **Recursos y Costos**             | Personal: IA (+ todo el equipo como fuente) · Estimado: ~10 hs-persona                                                                       |
| **Duración Estimada**             | 3 días                                                                                                                                       |
| **Dependencias**                  | Antes: 5.2.1 · Después: 5.2.4 Acta de cierre                                                                                                 |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                   |

### 5.2.3 — Catálogo de 50 señales cargado y categorizado

| Campo                             | Contenido                                                                                                                                                 |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 5.2.3                                                                                                                                                     |
| **Denominación**                  | Catálogo base de señales cargado y categorizado                                                                                                           |
| **Objetivo**                      | Dejar el sistema con contenido real utilizable desde el día de entrega (TR-02).                                                                           |
| **Descripción**                   | Carga y categorización de al menos 50 conjuntos de señales biomédicas (reales o de referencia) con sus metadatos.                                         |
| **Requisitos para iniciar**       | Módulo de gestión de señales funcional (Fase 2.0) y catálogo disponible en frontend (Fase 3.0).                                                           |
| **Actividades**                   | 5.2.3.1 Recopilar señales de prueba/reales anonimizadas · 5.2.3.2 Cargar y categorizar en el sistema · 5.2.3.3 Verificar metadatos correctos por registro |
| **RACI**                          | Responsable: IA · Participa: GH, EC · Apoya: — · Revisa: MA · Aprueba: MA                                                                                 |
| **Fechas Programadas**            | Inicio: 12/Sep/2026 (en paralelo, a medida que el sistema lo permita) · Fin: 10/Nov/2026                                                                  |
| **Criterios de Aceptación**       | Catálogo con 50 o más conjuntos de señales publicados y accesibles (TR-02).                                                                               |
| **Supuestos**                     | Las facultades y/o fuentes públicas (PhysioNet) proveen suficiente cantidad de señales anonimizadas.                                                      |
| **Riesgos**                       | R1 del Acta: no alcanzar las 50 señales a tiempo por demoras de las facultades.                                                                           |
| **Recursos y Costos**             | Personal: IA, GH, EC · Estimado: ~15 hs-persona (distribuidas en el tiempo)                                                                               |
| **Duración Estimada**             | Actividad continua, ~2 meses                                                                                                                              |
| **Dependencias**                  | Antes: 2.2.2 (ingesta funcional) · Después: 5.1.1 (pruebas de estrés necesitan datos reales)                                                              |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                                |

### 5.2.4 — Acta de cierre firmada

| Campo                             | Contenido                                                                                                                                     |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código EDT**                    | 5.2.4                                                                                                                                         |
| **Denominación**                  | Acta de cierre del proyecto firmada                                                                                                           |
| **Objetivo**                      | Formalizar el cierre del proyecto ante el Sponsor.                                                                                            |
| **Descripción**                   | Documento de cierre que confirma cumplimiento de objetivos, entregables y criterios de aceptación, con firma de las partes.                   |
| **Requisitos para iniciar**       | Documentación técnica y manuales entregados.                                                                                                  |
| **Actividades**                   | 5.2.4.1 Verificar cumplimiento de objetivos SMART y criterios de éxito · 5.2.4.2 Redactar Acta de Cierre · 5.2.4.3 Firma del Sponsor y del PM |
| **RACI**                          | Responsable: MA · Participa: IA · Apoya: — · Revisa: IA · Aprueba: AR                                                                         |
| **Fechas Programadas**            | Inicio: 26/Nov/2026 · Fin: 27/Nov/2026                                                                                                        |
| **Criterios de Aceptación**       | Acta firmada por el representante institucional de la UNViMe y el PM, antes o el 27/Nov/2026.                                                 |
| **Supuestos**                     | Todos los entregables previos fueron aprobados sin objeciones pendientes.                                                                     |
| **Riesgos**                       | Objeciones de último momento del Sponsor que impidan cerrar en la fecha límite.                                                               |
| **Recursos y Costos**             | Personal: MA, IA · Estimado: ~4 hs-persona                                                                                                    |
| **Duración Estimada**             | 2 días                                                                                                                                        |
| **Dependencias**                  | Antes: 5.2.2, 5.2.3 · Después: — (fin del proyecto)                                                                                           |
| **Consideraciones Contractuales** | No aplica.                                                                                                                                    |

---

## Resumen de asignación por integrante (para validar)

| Integrante                             | Paquetes como Responsable                              |
| -------------------------------------- | ------------------------------------------------------ |
| **MA** (Astudillo — PM)                | 0.1.1, 0.1.2, 0.1.3, 0.1.4, 5.2.4                      |
| **IA** (Ávila Gelbes — Asist. PM)      | 5.2.2, 5.2.3                                           |
| **GH** (Herrera — Backend/QA)          | 1.1.2, 2.1.2, 2.2.1, 2.2.2, 2.2.3, 2.3.1, 4.2.2, 5.1.1 |
| **EC** (Chiecher — Backend/Infra)      | 1.1.1, 1.2.1, 2.1.1, 4.1.1, 5.1.3, 5.2.1               |
| **RP** (Pereyra — Frontend)            | 3.1.1, 3.2.1, 3.2.2, 3.3.1, 4.2.1, 5.1.2               |
| **MM** (Mosainer — Full-Stack/Soporte) | 3.2.3                                                  |


