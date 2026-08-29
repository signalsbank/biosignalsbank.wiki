# _Acta de constitución del proyecto_
**Nombre:** Banco de Señales (BioSignal)


## 1. _Director del Proyecto y Equipo del Proyecto._
### Director y Asistente del Proyecto
* **Director del proyecto:** Astudillo, Mateo Tomás
* **Asistente del director del proyecto:** Ávila Gelbes, Ignacio Nicolás
    
### Responsabilidad y nivel de autoridad
**[Pendiente]**

### Equipo del proyecto
* Herrera, Germán Ezequiel
* Mosainer, Martín David
* Chiecher, Eber Blas
* Pereyra, Rocio

### Roles
| Nombre                            | Rol y Responsabilidad                    |
| :-------------------------------- | :--------------------------------------- |
| Astudillo, Mateo                  | Director del Proyecto (PM)               |
| Ávila Gelbes, Ignacio Nicolás     | Asistente del Director del Proyecto (QA) |
| Herrera, Germán Ezequiel          | Desarrollador                            |
| Mosainer, Martín David            | Desarrollador / Soporte                  |
| Chiecher, Eber Blas               | Desarrollador                            |
| Pereyra, Rocio                    | Desarrolladora                           |


## 2. _Patrocinadores/Quienes autorizan el proyecto._
* **Patrocinador del Proyecto (Sponsor):** Universidad Nacional de Villa Mercedes (UNViMe) - [Nombre de la autoridad representante].    
* **Colaboradores:** Estudiantes de Bioingeniería.


## 3. _Necesidades del cliente._
* **Necesidad del Cliente (Estudiantes de Bioingeniería)**
  * **Plataforma de carga centralizada:** Centralizar el almacenamiento de señales biomédicas en un sistema único.
  * **Interfaz de administración intuitiva:** Permitir la carga ágil de archivos de señales con sus respectivos metadatos.
  * **Validación de datos:** Garantizar que los formatos de las señales cargadas sean compatibles con el visualizador.
* **Necesidad del Usuario Final (Estudiantes de Medicina y Salud)**
  * **Entorno de aprendizaje práctico:** Acceder a un catálogo real de señales para entrenamiento clínico.
  * **Visualización interactiva:** Analizar las señales de forma visual sin necesidad de software complejo.
  * **Herramientas de análisis:** Disponer de filtros o funciones básicas para interpretar los datos médicos.
* **Justificación General del Proyecto**
  * **Brecha educativa:** Reducir la falta de herramientas web accesibles para el análisis de señales clínicas.
  * **Colaboración interdisciplinaria:** Conectar el desarrollo técnico de bioingeniería con la aplicación práctica médica.


## 4. _Restricciones del proyecto._
* **Restricciones de Tiempo y Calendario**
  * **Calendario académico:** El proyecto debe finalizar, en el mejor de los casos, antes de que termine el semestre o año lectivo actual (2026).
  * **Disponibilidad del equipo:** Las horas de desarrollo están limitadas por las cargas horarias y periodos de exámenes de los estudiantes.
* **Restricciones Económicas y de Recursos**
  * **Presupuesto limitado o nulo:** Dependencia de fondos universitarios asignados o desarrollo bajo un esquema de costo cero en infraestructura.
  * **Infraestructura de servidores:** Obligación de utilizar servicios en la nube gratuitos (Ej: Vercel).
* **Restricciones Técnicas y Tecnológicas**
  * **Formatos de archivos:** El sistema debe aceptar exclusivamente formatos estándar de señales biomédicas (como .edf, .txt o .csv) acordados previamente.
  * **Compatibilidad web:** La plataforma debe ser accesible desde navegadores web comunes sin requerir que los estudiantes de medicina instalen software o extensiones adicionales.
* **Restricciones de Usabilidad y Acceso**
  * **Curva de aprendizaje:** La interfaz para los estudiantes de medicina debe ser extremadamente simple, asumiendo que no tienen conocimientos de programación ni de ingeniería.
  * **Privacidad de datos:** Si se utilizan señales de pacientes reales, se debe garantizar la anonimización absoluta de los datos médicos para cumplir con las normativas éticas de salud.


## 5. _Propósito del Proyecto._
Desarrollo de una Plataforma Web para la carga y estudio de señales biomédicas.


## 6. _Objetivos medibles del Proyecto. Criterios de Éxito._
### Objetivos medibles del Proyecto
* **Objetivo 1:** Implementar un módulo de visualización web que permita a los usuarios de ECS y EM acceder a señales biomédicas.
* **Objetivo 2:** Permitir a los autorizados incorporar nuevas señales al banco.
* **Objetivo 3:** Habilitar la descarga de señales biomedicas en formato EDF.

### Criterios de Exito
**[Pendiente]**


## 7. _Requisitos de alto nivel._
***[[Requisitos de alto nivel]]***


## 8. _Descripción, límites y entregables claves del proyecto._
### **Descripción**
El proyecto **"BioSignal"**, consiste en desarrollar una plataforma web que permita la carga y el análisis de bancos de señales biomédicas. Además de la capacitación de Estudiantes de Bioingeniería (EB) para la carga de señales que luego la Escuela de Ciencias de la Salud (ECS) y Escuela de Medicina (EM) podrá utilizar para analizarlas con fines académicos. <br>
Actualmente utilizan LightWAVE de PhsyoNet, que utiliza el formato WFDB (Waveform DataBase) para su banco de señales fisiológicas, la mencionada no les permite la carga propia de señales, la ventaja de la plataforma web propuesta es que funcionara de una manera similar otorgándole el control para cargar sus propias señales biomédicas con formatos comunes (como .edf, .txt o .csv).

### **Limites**
* **Incluye:** Gestión, consulta, visualización web y descarga de señales biomédicas preexistentes en la base de datos.
* **Excluye:**
  * Adquisición de señales directamente desde equipamiento médico de hardware.
  * Diagnóstico médico, funcionalidades clínicas o toma de decisiones médicas (el uso es estrictamente académico).
  * Reemplazo de herramientas profesionales/certificadas de análisis biomédico.
  * Procesamiento avanzado o filtrado de señales (fuera del alcance inicial, sujeto a control de cambios) (PREGUNTAR).

### **Entregables claves**
1.  Módulo web de consulta y búsqueda de señales.
2.  Módulo interactivo de visualización de señales en navegador.
3.  Módulo backend de gestión de señales y metadatos.
4.  Módulo de autenticación y control de acceso de usuarios.
5.  Sistema de exportación/descarga en formato EDF.


## 9. _Riesgos del Proyecto._
* **Supuestos:** Los usuarios cuentan con conexión a internet estable y dispositivos compatibles con navegadores web modernos.
* **Restricciones:** El proyecto debe desarrollarse estrictamente dentro del límite de las 200 horas estimadas y finalizar el 27 de Noviembre de 2026.
* **Dependencias:** Disponibilidad de los servidores de la UNViMe para el despliegue y provisión de la base de datos inicial de señales biomédicas.
* **Riesgos Principales:** Retrasos en la entrega de los archivos EDF originales por parte de las facultades, lo que impactaría en la fase de pruebas del visualizador.
* **Impactos:** Mejora en el rendimiento académico y reducción de tiempos muertos en la instalación de software en laboratorios.
* **Link a Matriz de Riesgos:** [Insertar Link]
* **Link a Registro de Supuestos:** [Insertar Link]

## 10. _Cronograma de Hitos._
**Hito 1: Setup y Arquitectura Base (1 - 14 de Agosto)** <br>
Esfuerzo: ~35 horas. <br>
Objetivos:
* Configuración del servidor Linux y los entornos de desarrollo/producción.
* Instalación e integración inicial de la librería WFDB (Waveform Database).
* Definición de la estructura de la API REST para la comunicación entre el cliente y el servidor.
<br> **Entregable:** Entorno funcional y repositorio inicializado. El servidor puede leer un archivo local de señales biomédicas (ej. formato MIT-BIH) mediante consola.

**Hito 2: Desarrollo del Motor Backend (15 de Ago - 11 de Sep)** <br>
Esfuerzo: ~80 horas. <br>
Objetivos:
* Programación del motor de extracción de datos para recibir peticiones web.
* Lógica de parseo: conversión de las muestras binarias de los registros fisiológicos a formatos ligeros (JSON/JSONP) para su transmisión.
* Manejo de concurrencia básica para soportar múltiples peticiones sin saturar la memoria. 
<br> **Entregable:** API backend completa. Al solicitar una URL específica con parámetros de tiempo y canal, el servidor devuelve correctamente el bloque de datos JSON.

**Hito 3: Renderizado Frontend (Visor de Señales) (12 de Sep - 23 de Oct)** <br>
Esfuerzo: ~120 horas. <br>
Objetivos:
* Desarrollo de la interfaz de usuario en el navegador sin necesidad de plugins.
* Implementación del renderizado de alta velocidad (HTML5 Canvas/WebGL) para dibujar las ondas sin latencia.
* Controles de navegación interactivos: botones de reproducción, avance, retroceso, zoom in/out y escalado de amplitud. 
<br> **Entregable:** Visor web interactivo capaz de cargar y graficar de manera fluida las señales transmitidas por el backend desarrollado en el Hito 2.

**Hito 4: Módulo Scribe (Anotaciones) (24 de Oct - 10 de Nov)** <br>
Esfuerzo: ~35 horas. <br>
Objetivos:
* Desarrollo de la interfaz para que el usuario agregue, edite o elimine marcadores (eventos) sobre los picos de las ondas.
* Creación de los endpoints en el servidor para recibir y guardar estas anotaciones de forma persistente.
* Sincronización bidireccional (los marcadores guardados deben visualizarse al recargar la página).
<br> **Entregable:** El visor web ahora permite interacción de escritura y lectura de anotaciones fisiológicas, guardándolas exitosamente en la base de datos o sistema de archivos del servidor.

**Hito 5: QA, Optimización y Entrega Final (11 - 27 de Noviembre)** <br>
Esfuerzo: ~40 horas. <br>
Objetivos:
* Pruebas de estrés y carga simulando visualizaciones simultáneas.
* Corrección de errores visuales (bugs de renderizado al hacer zoom) y optimización del consumo de memoria en el navegador.
* Redacción de la documentación técnica para mantenimiento futuro.
<br> **Entregable (27 de Noviembre):** Despliegue de la versión estable (Release 1.0) en el servidor de producción, entrega de código fuente y documentación. Fin del proyecto.
<br>

**Link a Cronograma Detallado (Gantt):** [Insertar Link]


## 11. _Estimacion de costos._
### **Recursos Financieros pre-aprobados**
**Presupuesto Preliminar:** Tomando en cuenta tarifas de LATAM, a una tasa promedio de $15 a $30 USD / hora. <br>
Teniendo en cuenta un porcentaje del 15% al 20% del costo total de desarrollo anualizado para hosting, almacenamiento, dominio, parches, actualizaciones de seguridad y optimización del visor gráfico.
El costo de desarrollo rondaría entre $3,900 y $10,800 USD. <br>
**Link a Presupuesto Detallado:** [Insertar Link]

### **Recursos Temporales**
* **Fecha de Inicio:** 1 de Agosto, 2026
* **Fecha de Finalización:** 27 de Noviembre, 2026 <br>

| Fase del Proyecto | Alcance Técnico | Perfil Requerido | Horas Estimadas |
| :-- | :-- | :-- | :-- |
| 1. Arquitectura y Setup | Configuración del entorno (servidor Linux), integración inicial de la librería WFDB, definición de la API REST o CGI. | Arquitecto / Backend | 30 - 40 |
| 2. Desarrollo Backend | Desarrollo del motor de extracción, manejo de concurrencia, parseo de señales, y creación de endpoints para metadatos y streaming JSON. | Desarrollador Backend | 70 - 90 |
| 3. Desarrollo Frontend | Interfaz de usuario, renderizado de señales en un Canvas interactivo, controles de reproducción (paneo, zoom, escala). | Desarrollador Frontend | 100 - 140 |
| 4. Módulo Scribe | Sistema bidireccional de lectura y escritura para guardar marcadores de eventos fisiológicos sobre las ondas. | Full Stack | 30 - 40 |
| 5. QA y Despliegue | Pruebas de carga (altos volúmenes de datos), testeo de precisión de las ondas, y despliegue en producción. | QA / DevOps | 30 - 50 |
| Total Estimado |   |   | 260 - 360 horas |


## 12. _Interesados Clave._
* **Patrocinador del Proyecto (Sponsor):** Universidad Nacional de Villa Mercedes (UNViMe) - [Nombre de la autoridad representante].    
* **Colaboradores:** Estudiantes de Bioingeniería (EB).
* **Clientes / Usuarios Finales:** Miembros de la Escuela de Ciencias de la Salud (ECS) y Escuela de Medicina (EM).

## 13. _Requisitos de aprobación del Proyecto._
**[Pendiente]**

## 14. _Criterios de salida del Proyecto._
**[Pendiente]**


## 16. _Aprobación del Acta de Constitución_
Coincidimos en que este es un proyecto viable. Con la firma de este documento, se autoriza formalmente el inicio del proyecto y se asigna la autoridad correspondiente al Director del Proyecto para utilizar los recursos de la organización en las actividades del mismo.
| Firma Patrocinador                   | Rol                                                              | Fecha             |
| :----------------------------------- | :--------------------------------------------------------------- | :---------------- |
| [Nombre del Representante de UNViMe] | Representante de Universidad Nacional de Villa Mercedes (UNViMe) | 1 de Agosto, 2026 |
| Astudillo, Mateo                     | Director del Proyecto (PM)                                       | 1 de Agosto, 2026 |