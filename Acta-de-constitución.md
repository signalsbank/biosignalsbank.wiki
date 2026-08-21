# 1. Nombre del proyecto
Plataforma Web para la Gestión y Visualización del Banco de Señales de Bioingeniería

# 2. Propósito del proyecto
Facilitar el acceso, consulta y visualización de señales utilizadas con fines académicos por estudiantes y docentes de Bioingeniería y carreras relacionadas, mediante una plataforma web que permita interactuar con dichas señales desde un navegador, reduciendo la necesidad de descargar archivos y utilizar herramientas de software específicas para su visualización.

# 3. Necesidades del cliente
Los estudiantes y docentes de Bioingeniería necesitan acceder de manera sencilla y rápida a las señales disponibles en el Banco de Señales para utilizarlas durante actividades académicas. Actualmente, la visualización de determinados archivos puede requerir herramientas específicas y la descarga previa de los datos, lo que dificulta su consulta y utilización durante la cursada.

Asimismo, los responsables del Banco de Señales necesitan disponer de un mecanismo organizado para incorporar y administrar nuevas señales y su información asociada.

# 4. Objetivos medibles y criterios de éxito

| Concepto | Objetivo | Criterio de éxito |
| :--- | :--- | :--- |
| **Acceso a señales** | Permitir que los usuarios puedan consultar las señales disponibles desde una interfaz web. | Los usuarios pueden localizar y acceder a una señal desde el navegador sin necesidad de utilizar herramientas externas para su visualización básica. |
| **Visualización** | Implementar un mecanismo de visualización de las señales compatible con los formatos definidos para el proyecto. | Las señales incluidas dentro del alcance pueden visualizarse correctamente desde la plataforma. |
| **Gestión de señales** | Permitir a los usuarios autorizados incorporar y administrar señales y sus metadatos. | Un usuario autorizado puede registrar una nueva señal y consultar/modificar la información permitida sin afectar las señales existentes. |
| **Descarga** | Mantener la posibilidad de descargar el archivo original cuando el usuario lo necesite. | El usuario puede descargar correctamente la señal seleccionada en su formato original. |
| **Usabilidad** | Proporcionar una interfaz sencilla y accesible para estudiantes y docentes. | Los usuarios objetivo pueden realizar las operaciones principales sin asistencia técnica y completar las tareas definidas durante las pruebas de usabilidad. |
| **Seguridad** | Proteger el acceso y la gestión de las señales y de la información asociada. | Las funcionalidades de administración solamente están disponibles para usuarios autorizados y se aplican los controles de acceso definidos. |

# 5. Requisitos de alto nivel
## Requisitos funcionales de alto nivel
### RF01 — Consulta de señales
El sistema deberá permitir consultar y explorar las señales disponibles en el Banco de Señales.
### RF02 — Búsqueda y filtrado
El sistema deberá permitir localizar señales mediante criterios de búsqueda y/o filtrado definidos para el banco.
### RF03 — Visualización
El sistema deberá permitir visualizar las señales compatibles directamente desde el navegador.
### RF04 — Descarga
El sistema deberá permitir descargar el archivo original de una señal cuando el usuario lo requiera.
### RF05 — Alta de señales
El sistema deberá permitir a los usuarios autorizados incorporar nuevas señales al banco.
### RF06 — Gestión de metadatos
El sistema deberá permitir registrar y administrar la información asociada a cada señal.
### RF07 — Gestión de usuarios
El sistema deberá permitir gestionar los usuarios y sus permisos de acuerdo con los roles definidos.
## Requisitos no funcionales de alto nivel
### RNF01 — Usabilidad
La plataforma deberá presentar una interfaz sencilla e intuitiva para estudiantes y docentes.
### RNF02 — Responsive
La plataforma deberá adaptarse a distintos tamaños de pantalla y dispositivos compatibles.
### RNF03 — Seguridad
El sistema deberá restringir las operaciones de administración a usuarios autorizados.
### RNF04 — Disponibilidad
La plataforma deberá encontrarse disponible para los usuarios durante los períodos definidos para su utilización académica.
### RNF05 — Rendimiento
La plataforma deberá proporcionar tiempos de respuesta adecuados para las operaciones de consulta y visualización, de acuerdo con las características de las señales y la infraestructura disponible.

# 6. Descripción de alto nivel
El proyecto consiste en desarrollar una plataforma web orientada a la consulta, gestión y visualización de señales pertenecientes al Banco de Señales utilizado con fines académicos por estudiantes y docentes de Bioingeniería.

La plataforma permitirá explorar las señales disponibles, consultar información asociada, visualizar las señales directamente desde un navegador y descargar los archivos originales cuando sea necesario. Asimismo, contará con funcionalidades de administración que permitirán a usuarios autorizados incorporar nuevas señales y gestionar la información asociada.

El sistema busca facilitar el acceso a los recursos utilizados durante la cursada, reducir la dependencia de herramientas externas para la visualización de señales y mejorar la experiencia de consulta del Banco de Señales.

# 7. Límites del proyecto
El proyecto:

* no contempla la adquisición de señales directamente desde equipamiento médico;
* no interactuará directamente con dispositivos o máquinas utilizadas para obtener señales biomédicas;
* se limitará a la gestión, consulta, visualización y descarga de señales que ya se encuentren disponibles;
* no contempla inicialmente el diagnóstico médico basado en las señales;
* no pretende reemplazar herramientas profesionales de análisis biomédico;
* no contempla funcionalidades clínicas ni toma de decisiones médicas;
* el procesamiento avanzado de señales quedará fuera del alcance inicial, salvo que sea incorporado posteriormente mediante un cambio formal de alcance.

# 8. Entregables clave
Entregables
1. Acta de Constitución del Proyecto.
2. Plan para la Dirección del Proyecto.
3. Documentación de requisitos.
4. Diseño/prototipo de la plataforma.
5. Arquitectura del sistema.
6. Plataforma web funcional.
7. Módulo de consulta y búsqueda de señales.
8. Módulo de visualización de señales.
9. Módulo de gestión de señales y metadatos.
10. Módulo de usuarios y control de acceso.
11. Mecanismo de descarga de señales.
12. Plan y resultados de pruebas.
13. Documentación técnica y manual de usuario.
14. Versión final validada del sistema.

# 9. Riesgos generales

| ID | Categoría | Riesgo |
| :--- | :--- | :--- |
| R001 | Datos/seguridad | Las señales podrían contener información sensible o restricciones de uso que impidan su publicación o acceso general. |
| R002 | Técnico | Los distintos formatos de señales podrían requerir mecanismos diferentes para su procesamiento y visualización. |
| R003 | Alcance | El proyecto podría incorporar funcionalidades adicionales de procesamiento o análisis que excedan el alcance inicial. |
| R004 | Datos | La información asociada a las señales podría encontrarse incompleta, inconsistente o sin una estructura uniforme. |
| R005 | Rendimiento | El tamaño o cantidad de archivos podría afectar el tiempo necesario para cargar y visualizar las señales. |
| R006 | Adopción | Los usuarios podrían no adoptar la plataforma si la experiencia de uso no mejora significativamente respecto del mecanismo actual. |
| R007 | Recursos | El equipo podría no disponer del tiempo o conocimientos necesarios para implementar determinados componentes del sistema. |
| R008 | Infraestructura | El almacenamiento y/o infraestructura requerida podría superar los recursos gratuitos disponibles. |

# 10. Cronograma de hitos

| Hito | Plazo esperado |
| :--- | :--- |
| Aprobación del Acta de Constitución | Semana 1 |
| Identificación y análisis de interesados | Semana 2 |
| Relevamiento de necesidades y requisitos | Semana 3 |
| Definición del alcance | Semana 3 |
| Diseño/prototipo inicial | Semana 4 |
| Definición de arquitectura | Semana 5 |
| Primer incremento funcional | Semana 7 |
| Pruebas y validación | Semana 9 |
| Correcciones y mejoras | Semana 10 |
| Validación con usuarios | Semana 11 |
| Entrega final | Semana 12 |
| Cierre del proyecto | Semana 13 |

# 11. Recursos financieros preaprobados
No se dispone de un presupuesto financiero específico preaprobado para el proyecto. Inicialmente se prevé utilizar herramientas y servicios gratuitos o disponibles para fines educativos. Cualquier necesidad de contratación de servicios pagos deberá ser evaluada y aprobada por el patrocinador correspondiente.

# 12. Director del proyecto
Nombre: Mateo Astudillo

## Responsabilidades:
* Coordinar la planificación general del proyecto.
* Organizar actividades, tiempos y entregables.
* Coordinar el trabajo del equipo.
* Facilitar la comunicación entre los integrantes y los interesados.
* Realizar el seguimiento del avance.
* Identificar y comunicar desvíos.
* Coordinar la gestión de riesgos y cambios.
* Mantener actualizada la documentación principal del proyecto.

## Nivel de autoridad
El Director del Proyecto posee autoridad para organizar y asignar tareas dentro del equipo, coordinar las actividades y tomar decisiones operativas relacionadas con la ejecución del proyecto. Los cambios significativos que afecten el alcance, cronograma, presupuesto o los objetivos del proyecto deberán ser elevados al patrocinador para su aprobación.

# 13. Patrocinador
Patrocinador: A definir.

# 14. Interesados clave

## Interesados primarios
* Estudiantes de Bioingeniería.
* Docentes de Bioingeniería.
* Responsables del Banco de Señales.
* Director del Proyecto.
* Equipo de desarrollo.

## Interesados secundarios
* Autoridades de la carrera.
* Facultad/departamento/institución.
* Área de infraestructura tecnológica.
* Posibles patrocinadores.
* Otras carreras que puedan utilizar las señales.

# 15. Requisitos de aprobación

El proyecto será considerado exitoso cuando la plataforma cumpla con los requisitos de alto nivel establecidos, las funcionalidades principales se encuentren implementadas y validadas, las pruebas definidas hayan sido satisfactorias y los representantes designados de los usuarios validen que la solución responde a las necesidades identificadas.

## Criterios mínimos
* Consulta de señales funcional.
* Visualización funcional.
* Descarga funcional.
* Gestión de señales para usuarios autorizados.
* Control de acceso implementado.
* Interfaz usable y responsive.
* Pruebas realizadas.
* Documentación entregada.
* Validación por parte del patrocinador/representante del cliente.

## Quién decide
El patrocinador o representante autorizado de Bioingeniería será responsable de determinar la aceptación del proyecto.

# 16. Criterios de salida
El proyecto podrá cerrarse cuando:
* los entregables definidos hayan sido completados;
* las funcionalidades principales hayan sido implementadas;
* se hayan realizado las pruebas correspondientes;
* no existan defectos críticos pendientes;
* se haya validado el cumplimiento de los requisitos de alto nivel;
* se haya entregado la documentación correspondiente;
* el patrocinador haya aprobado formalmente el producto;
* se hayan documentado las lecciones aprendidas;
* se haya realizado la reunión de cierre.


***

Solución al problema de los estudiantes de salud a la hora de analizar señales médicas (electrocardiogramas, etc.)
# Objetivos
# Interesados Clave
estudiantes de carreras afines a la salud
# Riesgos
# Hitos principales
* Visualizar señales
# Recursos y presupuesto
# Criterios de Éxito