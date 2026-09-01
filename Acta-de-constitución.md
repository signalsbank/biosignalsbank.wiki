<div style="border: 2px solid #d1d5db; padding: 20px; border-radius: 6px; background-color: #ffffff; color: #000000;">

# _Acta de Constitución del Proyecto_
**Nombre del Proyecto:** Banco de Señales Biomédicas ("BioSignal")

---

## 1. _Director del Proyecto y Equipo del Proyecto_

### Director y Asistente del Proyecto
* **Director del Proyecto (PM):** Astudillo, Mateo Tomás
* **Asistente del Director del Proyecto (QA):** Ávila Gelbes, Ignacio Nicolás

### Responsabilidad y Nivel de Autoridad del Director del Proyecto
* **Autoridad:**
  * Asignación y redistribución de tareas dentro del equipo de desarrollo respetando el techo estimado de horas.
  * Toma de decisiones técnicas sobre la arquitectura web, selección de bibliotecas (ej. WFDB, Canvas/WebGL) y diseño de la API REST.
  * Gestión directa de cambios menores en el alcance técnico que no afecten la fecha de entrega final ni incrementen costos.
  * Punto de contacto formal para escalamiento de riesgos y coordinación con las autoridades de la UNViMe.
* **Responsabilidad:**
  * Garantizar la entrega de todos los módulos del proyecto antes del 27 de Noviembre de 2026.
  * Asegurar la calidad técnica y el cumplimiento de los estándares de usabilidad requeridos por la Escuela de Ciencias de la Salud y de Medicina.
  * Coordinar el seguimiento de hitos, control de riesgos y elaboración de la documentación del proyecto.

### Equipo del Proyecto
| Nombre | Rol y Responsabilidad |
| :--- | :--- |
| **Astudillo, Mateo** | Director del Proyecto (PM) |
| **Ávila Gelbes, Ignacio Nicolás** | Asistente del Director del Proyecto / QA |
| **Herrera, Germán Ezequiel** | Desarrollador Backend |
| **Mosainer, Martín David** | Desarrollador Full-Stack / Soporte Técnico |
| **Chiecher, Eber Blas** | Desarrollador Backend / Infraestructura |
| **Pereyra, Rocío** | Desarrolladora Frontend |

---

## 2. _Patrocinadores y Autorizadores_
* **Patrocinador Institucional (Sponsor):** Universidad Nacional de Villa Mercedes (UNViMe) - [Nombre de la Autoridad Representante].
* **Colaboradores Académicos:** Estudiantes y Docentes de la Carrera de Bioingeniería.

---

## 3. _Necesidades del Cliente_

* **Necesidad del Cliente / Creador de Datos (Estudiantes y Docentes de Bioingeniería):**
  * **Plataforma de carga centralizada:** Disponer de un repositorio web único para almacenar y organizar señales biomédicas fisiológicas.
  * **Gestión ágil de metadatos:** Interfaz de administración para cargar datos del registro (frecuencia de muestreo, canales, unidades) sin complicaciones técnicas.
  * **Validación de compatibilidad:** Verificación automática de formatos (.edf, .txt, .csv) para asegurar que el visor gráfico pueda interpretarlos sin errores.
* **Necesidad del Usuario Final / Consumidor (Estudiantes y Docentes de Medicina y Salud):**
  * **Entorno práctico sin barreras:** Acceso directo vía navegador web a señales clínicas reales para ejercitación académica.
  * **Visualización interactiva:** Capacidad de analizar registros gráficos sin requerir la instalación de software especializado ni complementos en sus computadoras.
  * **Anotación y análisis:** Disponer de herramientas sencillas para aplicar filtros básicos, medir intervalos y agregar marcadores sobre las ondas.
* **Justificación General del Proyecto:**
  * **Eliminación de la brecha de software:** Reemplazar o complementar sistemas rígidos (como LightWAVE de PhysioNet) permitiendo a la universidad gestionar su propio catálogo local de señales.
  * **Integración interdisciplinaria:** Generar una herramienta puente entre el desarrollo técnico de bioingeniería y la docencia práctica médica en la UNViMe.

---

## 4. _Restricciones del Proyecto_

* **Restricciones de Tiempo y Calendario:**
  * El proyecto debe finalizar obligatoriamente el **27 de Noviembre de 2026** para adaptarse al cierre del calendario académico lectivo.
  * La disponibilidad horaria del equipo está sujeta al calendario académico y períodos de exámenes universitarios.
* **Restricciones Económicas y de Recursos:**
  * Despliegue bajo esquema de costo directo $0 en infraestructura comercial, priorizando el uso de servidores institucionales de la UNViMe o plataformas *cloud* en capas gratuitas (ej. Vercel).
* **Restricciones Técnicas:**
  * Soporte exclusivo para archivos biomédicos estándar acordados previamente (.edf, .txt, .csv).
  * Funcionamiento 100% en navegadores web modernos sin instalación de plugins, clientes de escritorio ni extensiones.
* **Restricciones de Usabilidad y Legales:**
  * Curva de aprendizaje cercana a cero para usuarios finales (Medicina/Salud).
  * Anonimización absoluta e irreversible de cualquier dato personal o clínico de pacientes reales en cumplimiento con normativas éticas de salud.

---

## 5. _Propósito del Proyecto_
Desarrollar e implementar una plataforma web centralizada para la carga, gestión, visualización interactiva y análisis académico de señales biomédicas en la Universidad Nacional de Villa Mercedes (UNViMe).

---

## 6. _Objetivos Medibles del Proyecto y Criterios de Éxito_

### Objetivos Medibles (Criterios SMART)
* **Objetivo 1 (Visualizador Web):** Desarrollar e implementar un visor gráfico en el navegador capaz de renderizar al menos 10.000 muestras por segundo con una latencia de carga inicial menor a 2 segundos, desplegado y funcional al 100% antes del **23 de Octubre de 2026**.
* **Objetivo 2 (Gestión y Carga):** Habilitar el módulo de administración y backend para que los colaboradores de Bioingeniería puedan cargar y categorizar exitosamente al menos **50 conjuntos de señales** biomédicas con sus metadatos antes del **10 de Noviembre de 2026**, logrando un tiempo medio de carga por archivo inferior a 3 minutos.
* **Objetivo 3 (Adopción y Satisfacción Académica):** Lograr que durante el ciclo lectivo 2026 al menos **100 estudiantes/docentes** de la Escuela de Ciencias de la Salud y Escuela de Medicina utilicen la plataforma en sus prácticas, alcanzando un nivel de satisfacción general igual o superior al **85%** en las encuestas de usabilidad de fin de curso.
* **Objetivo 4 (Eficiencia y Plazo):** Completar el 100% de los entregables del proyecto dentro del límite presupuestario estimado ($0 en infraestructura de terceros) y cumpliendo con un esfuerzo total de desarrollo acumulado de entre **260 y 360 horas**, antes del **27 de Noviembre de 2026**.

### Criterios de Éxito por Parte Interesada (Stakeholder)

| Parte Interesada | Criterio de Éxito Específico |
| :--- | :--- |
| **1. Patrocinador (UNViMe / Autoridades)** | Despliegue del sistema funcional en producción antes del 27 de Noviembre de 2026 con $0 de costo recurrente extra en infraestructura y la entrega del 100% de la documentación técnica para su posterior mantenimiento. |
| **2. Colaboradores (Estudiantes de Bioingeniería)** | Disponer de una plataforma donde el proceso de subida y validación de señales (.edf, .txt, .csv) reduzca en un 80% los errores de compatibilidad registrados anteriormente al intentar subir datos a herramientas externas. |
| **3. Clientes / Usuarios Finales (Escuela de Ciencias de la Salud y Medicina)** | Que al menos el 90% de los estudiantes y docentes capacitados puedan buscar, visualizar y realizar anotaciones ("Scribe") en las señales en menos de 1 minuto desde cualquier navegador sin requerir soporte técnico ni software adicional. |
| **4. Equipo de Desarrollo del Proyecto (PM y Devs)** | Concluir el alcance planificado dentro del rango de 260 a 360 horas hombre de trabajo, logrando que el 100% de los módulos superen la fase de pruebas de QA con cero fallas críticas antes de la fecha límite. |

---

## 7. _Requisitos de Alto Nivel_

* **Requisitos Funcionales (RF):**
  * **RF-01 (Autenticación y Roles):** Sistema de control de acceso diferenciando roles (Administrador/Bioingeniería vs. Estudiante/Docente de Salud).
  * **RF-02 (Ingesta y Parseo):** Módulo de carga de archivos biomédicos en formatos .edf, .txt y .csv con extracción automática de frecuencia de muestreo y número de canales.
  * **RF-03 (Visualización Interactiva):** Visor gráfico con herramientas de desplazamiento (paneo), zoom temporal, ajuste de amplitud y selección de canales.
  * **RF-04 (Módulo Scribe):** Sistema de marcado de eventos fisiológicos sobre la señal con almacenamiento persistente en la base de datos.
  * **RF-05 (Exportación):** Función para descargar registros de señales en formato estandarizado EDF.
* **Requisitos No Funcionales (RNF):**
  * **RNF-01 (Usabilidad):** Interfaz limpia e intuitiva adaptada a usuarios sin conocimientos de programación.
  * **RNF-02 (Rendimiento):** Renderizado fluido de curvas biomédicas sin congelamiento de pantalla (mínimo 30 FPS durante el desplazamiento continuo de la señal).
  * **RNF-03 (Compatibilidad):** Compatibilidad garantizada en las últimas versiones de Google Chrome, Mozilla Firefox y Microsoft Edge.
  * **RNF-04 (Privacidad):** Garantía estricta de anonimización de datos médicos previo al almacenamiento definitivo.

---

## 8. _Descripción, Límites y Entregables Claves_

### **Descripción**
El proyecto **"BioSignal"** consiste en desarrollar una plataforma web para la carga, gestión y visualización de bancos de señales biomédicas. El sistema permitirá a los Estudiantes de Bioingeniería (EB) cargar señales propias en formatos estándares (.edf, .txt, .csv) para que la Escuela de Ciencias de la Salud (ECS) y la Escuela de Medicina (EM) las utilicen interactivamente con fines didácticos, superando la limitación del sistema LightWAVE de PhysioNet que no permite la carga personalizada de registros.

### **Límites (Alcance)**
* **Incluye:**
  * Módulo de administración para carga y catálogo de registros.
  * Motor de parseo y conversión de señales biomédicas para streaming web.
  * Visualizador interactivo en navegador.
  * Sistema de marcado y anotaciones (Scribe).
  * Módulo de descarga/exportación de archivos en formato EDF.
* **Excluye:**
  * Conexión física o captura en tiempo real desde equipamiento de hardware biomédico.
  * Módulos de diagnóstico automático, algoritmos de detección clínica o toma de decisiones médicas (uso 100% educativo).
  * Sustitución de software de procesamiento médico avanzado certificado para uso hospitalario.

### **Entregables Clave**
1. **Módulo de Gestión y Autenticación:** Backend para el control de acceso de usuarios y administración de señales.
2. **Motor de Parseo de Señales:** Componente capaz de procesar .edf, .txt y .csv y servirlos vía API REST en formato optimizado (JSON).
3. **Visor Web de Señales:** Interfaz frontend interactiva (Canvas/WebGL) con controles de paneo, zoom y amplitud.
4. **Módulo Scribe:** Sistema bidireccional para creación, edición y guardado de anotaciones clínicas sobre la onda.
5. **Módulo de Exportación y Manuales:** Función de descarga EDF y entregables de documentación técnica y manuales de usuario.

---

## 9. _Riesgos, Supuestos y Dependencias_

* **Supuestos:**
  * Los usuarios finales disponen de conexión a internet estable y dispositivos con navegadores web actualizados.
  * Las escuelas de la UNViMe proveerán archivos de señal biomédica de prueba debidamente anonimizados de manera oportuna.
* **Restricciones:**
  * Desarrollo estrictamente acotado al rango de 260 a 360 horas de esfuerzo dentro del período del 1 de Agosto al 27 de Noviembre de 2026.
* **Dependencias:**
  * Disponibilidad y configuración a tiempo de la infraestructura de servidor/alojamiento provista por la UNViMe.
* **Riesgos Principales:**
  * **R1 (Retraso en entrega de datos):** Demora en la provisión de archivos EDF reales por parte de las facultades para la etapa de pruebas. *Mitigación:* Generar señales sintéticas o de muestra desde el Hito 1.
  * **R2 (Rendimiento del renderizador):** Latencia o congelamiento del navegador al graficar registros muy extensos. *Mitigación:* Utilizar parseo por bloques (chunking) y renderizado acelerado con HTML5 Canvas/WebGL.
  * **R3 (Disponibilidad del equipo):** Reducción de horas de desarrollo durante períodos de exámenes. *Mitigación:* Planificar un margen de flexibilidad en el cronograma entre los Hitos 2 y 3.

---

## 10. _Cronograma de Hitos_

| Hito | Período | Esfuerzo Est. | Entregable Clave |
| :--- | :--- | :--- | :--- |
| **Hito 1: Setup y Arquitectura Base** | 01/Ago - 14/Ago | ~35 hs | Entorno de desarrollo, repositorio inicial y prueba de concepto de lectura de señales vía consola mediante librería WFDB. |
| **Hito 2: Desarrollo del Motor Backend** | 15/Ago - 11/Sep | ~80 hs | API REST completa para conversión y streaming de muestras biomédicas en formato JSON con metadatos. |
| **Hito 3: Visor Frontend de Señales** | 12/Sep - 23/Oct | ~120 hs | Interfaz web interactiva funcional con renderizado fluido (Canvas/WebGL), controles de zoom, paneo y escala. |
| **Hito 4: Módulo Scribe (Anotaciones)** | 24/Oct - 10/Nov | ~35 hs | Módulo de lectura/escritura de marcadores de eventos fisiológicos persistentes en base de datos. |
| **Hito 5: QA, Optimización y Entrega Final** | 11/Nov - 27/Nov | ~40 hs | Pruebas de estrés, corrección de bugs, despliegue en servidor de producción (Release 1.0) y entrega de documentación. |

---

## 11. _Estimación de Costos y Recursos_

### **Presupuesto Financiero y Sostenibilidad**
* **Costo Directo del Proyecto:** $0 USD (Desarrollado bajo esquema académico-estudiantil).
* **Valorización Referencial del Mercado (LATAM):** 
  * Tarifa Promedio: $15 a $30 USD / hora.
  * Para una carga de 260 a 360 horas, el valor estimado de mercado del desarrollo asciende a **$3,900 - $10,800 USD**.
* **Infraestructura:** Esquema $0 costo recurrente mediante utilización de servidores UNViMe / cuentas gratuitas de despliegue cloud (Vercel/Render).

### **Recursos Temporales por Fase**
* **Fecha de Inicio:** 1 de Agosto de 2026
* **Fecha de Finalización:** 27 de Noviembre de 2026

| Fase del Proyecto | Alcance Técnico | Perfil Requerido | Horas Estimadas |
| :--- | :--- | :--- | :--- |
| **1. Arquitectura y Setup** | Servidor, repositorios, integración WFDB y estructura API REST. | Arquitecto / Backend | 30 - 40 hs |
| **2. Desarrollo Backend** | Motor de parseo de señales, streaming JSON, gestión de metadatos. | Dev Backend | 70 - 90 hs |
| **3. Desarrollo Frontend** | Interfaz de usuario, motor de dibujado Canvas/WebGL, controles interactivos. | Dev Frontend | 100 - 140 hs |
| **4. Módulo Scribe** | Sistema de marcado de picos y persistencia de eventos. | Dev Full-Stack | 30 - 40 hs |
| **5. QA y Despliegue** | Pruebas de rendimiento, optimización de memoria y despliegue final. | QA / DevOps | 30 - 50 hs |
| **Total Estimado** | | | **260 - 360 hs** |

---

## 12. _Interesados Clave (Stakeholders)_
1. **Patrocinador Institucional (Sponsor):** Universidad Nacional de Villa Mercedes (UNViMe) - Autoridades Directivas.
2. **Colaboradores de Carga de Datos:** Estudiantes y Docentes de la Carrera de Bioingeniería.
3. **Usuarios Finales / Clientes Académicos:** Estudiantes y Cuerpo Docente de la Escuela de Ciencias de la Salud (ECS) y Escuela de Medicina (EM).
4. **Equipo de Gestión y Desarrollo:** Director del Proyecto (Mateo Astudillo), Asistente de PM/QA (Ignacio Ávila Gelbes) y Desarrolladores (Germán Herrera, Martín Mosainer, Eber Chiecher, Rocío Pereyra).

---

## 13. _Requisitos de Aprobación del Proyecto_

* **Criterios de Aprobación Final:**
  * Funcionamiento correcto y validado de los 5 entregables clave descritos en la Sección 8.
  * Superación exitosa de las pruebas de QA y validación de velocidad/latencia en el visor web (Hito 5).
  * Presentación y entrega completa del código fuente, documentación de arquitectura y manuales de uso.
* **Autoridad que Otorga la Aprobación:**
  * Representante Designado de la Universidad Nacional de Villa Mercedes (UNViMe) en conjunto con el Director del Proyecto (Mateo Tomás Astudillo).

---

## 14. _Criterios de Salida y Cierre del Proyecto_

* **Cierre Normal / Exitoso:**
  * Despliegue completado de la versión Release 1.0 en el entorno de producción de la universidad antes del 27 de Noviembre de 2026.
  * Firma formal del Acta de Cierre por parte del Patrocinador y el Director del Proyecto.
* **Cierre Anticipado / Cancelación (Criterios de Salida):**
  * Imposibilidad técnica no solucionable para renderizar registros biomédicos en el navegador web respetando los estándares de tiempo y rendimiento.
  * Suspensión institucional del proyecto por parte de la UNViMe.
  * Falta prolongada e insuperable de disponibilidad de datos iniciales o infraestructura de servidores que impida la ejecución del proyecto con un retraso superior al 30% del cronograma total.

---

## 15. _Aprobación del Acta de Constitución_

Con la firma de este documento se autoriza formalmente el inicio del proyecto **BioSignal** y se otorga al Director del Proyecto la autoridad para aplicar los recursos organizacionales asignados a las actividades del mismo.

| Firma del Patrocinador | Rol | Fecha |
| :--- | :--- | :--- |
| **[Nombre del Representante de UNViMe]** | Representante Institucional de la UNViMe | 1 de Agosto de 2026 |
| **Astudillo, Mateo Tomás** | Director del Proyecto (PM) | 1 de Agosto de 2026 |

</div>