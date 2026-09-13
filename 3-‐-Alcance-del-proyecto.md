# SCOPE STATEMENT

## Control de versiones

| Versión | Hecha por                        | Revisada por | Aprobada por | Fecha      | Motivo                                                                            |
| ------- | -------------------------------- | ------------ | ------------ | ---------- | --------------------------------------------------------------------------------- |
| 1.0     | Astudillo, M. / Ávila Gelbes, I. | —            | —            | 13/09/2026 | Versión original, derivada del Acta de Constitución y del Documento de Requisitos |

## Nombre del Proyecto / Siglas del Proyecto

| Nombre del Proyecto         | Siglas del Proyecto |
| --------------------------- | ------------------- |
| Banco de Señales Biomédicas | BioSignal           |

---

## Descripción del Alcance del Producto

| Requerimientos: condiciones o capacidades que debe poseer o satisfacer el producto para cumplir con normas, especificaciones u otros documentos formalmente impuestos | Características: propiedades funcionales, técnicas o distintivas del producto                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. El sistema debe soportar exclusivamente archivos en formato .edf (European Data Format), sin plugins ni extensiones de navegador.                                  | 1. **Gestión de acceso y roles:** autenticación con perfiles diferenciados (Administrador/Bioingeniería vs. Consultor/Estudiante-Docente de Salud).                   |
| 2. El sistema debe cumplir con anonimización absoluta e irreversible de cualquier dato clínico o personal, conforme a normativas éticas de salud.                     | 2. **Ingesta y parseo:** módulo de carga de archivos .edf con extracción automática de frecuencia de muestreo y canales.                                              |
| 3. El sistema debe funcionar en las últimas versiones de Chrome, Firefox y Edge sin diferencias funcionales perceptibles.                                             | 3. **Visualización interactiva:** visor gráfico con paneo continuo, zoom temporal, ajuste de amplitud y selección de canales, con renderizado fluido (mínimo 30 FPS). |
| 4. El despliegue debe realizarse a costo $0 USD en infraestructura comercial, usando servidores institucionales de la UNViMe o capas cloud gratuitas.                 | 4. **Módulo de anotaciones (Scribe):** marcado de eventos fisiológicos sobre la señal, con almacenamiento persistente en base de datos.                               |
| 5. El esfuerzo total del equipo debe mantenerse entre 260 y 360 horas, dentro del período 01/Ago – 27/Nov/2026.                                                       | 5. **Exportación:** descarga de registros procesados en formato EDF estándar.                                                                                         |

---

## Criterios de Aceptación del Producto

| Conceptos              | Criterios de Aceptación                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Técnicos**        | • El visor debe renderizar al menos 100 muestras simultáneas con latencia de carga inicial menor a 10 segundos (antes del 23/Oct/2026).<br>• El desplazamiento continuo de la señal debe mantener un mínimo de 30 FPS.<br>• Compatibilidad verificada en Chrome, Firefox y Edge, sin diferencias funcionales entre navegadores.<br>• Anonimización de datos clínicos verificada mediante auditoría, sin posibilidad de reidentificación de pacientes. |
| **2. De Calidad**      | • Cero fallas críticas abiertas en el reporte de QA del Hito 5.<br>• Carga y descarga exitosa de al menos 50 archivos EDF, con tiempo medio de transferencia inferior a 3 minutos por archivo.<br>• Catálogo del sistema con 50 o más conjuntos de señales publicados, categorizados y accesibles antes del 10/Nov/2026.                                                                                                                              |
| **3. Administrativos** | Todos los entregables y cierres de fase deben ser aprobados por el Director del Proyecto y validados por el Patrocinador Institucional (EICA – Director de escuela). El cierre formal requiere firma del Acta de Cierre.                                                                                                                                                                                                                              |
| **4. Comerciales**     | No aplica: el proyecto no persigue fines comerciales. El único requisito económico es no incurrir en costos de infraestructura de terceros ($0 USD comprobable al cierre).                                                                                                                                                                                                                                                                            |
| **5. Sociales**        | Uso estrictamente educativo/académico: el sistema no debe utilizarse como herramienta de diagnóstico clínico ni de toma de decisiones médicas. Adopción como herramienta obligatoria en al menos 2 trabajos prácticos por cátedra, en 5 asignaturas de Salud y Medicina, para diciembre de 2026.                                                                                                                                                      |

---

## Entregables del Proyecto (por Fase)

> Estas fases se corresponden 1 a 1 con los Hitos del Acta de Constitución, y son la base directa para el EDT (cada fase se descompondrá luego en subproductos → paquetes de trabajo).

| Fase del Proyecto                                               | Producto(s) Entregable(s)                                                                                                                       |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **0.0 Gestión del Proyecto** *(transversal a todo el proyecto)* | Proyecto gestionado: Acta de Constitución, EDT y diccionario del EDT, cronograma, presupuesto, registro de interesados y de riesgos, aprobados. |
| **1.0 Arquitectura Base y Planificación Técnica**               | Entorno de desarrollo configurado, repositorio inicial y prueba de concepto de lectura de señales vía consola (librería WFDB), aprobados.       |
| **2.0 Desarrollo del Motor Backend**                            | API REST completa para conversión y streaming de muestras biomédicas en formato JSON con metadatos, aprobada.                                   |
| **3.0 Desarrollo del Visor Frontend**                           | Interfaz web interactiva funcional (renderizado Canvas/WebGL) con controles de zoom, paneo y amplitud, aprobada.                                |
| **4.0 Módulo de Anotaciones**                                   | Módulo de lectura/escritura de marcadores de eventos fisiológicos persistentes en base de datos, aprobado.                                      |
| **5.0 QA, Optimización y Entrega Final**                        | Reportes de QA, corrección de bugs, despliegue en producción (Release 1.0) y documentación técnica/manuales de usuario entregados.              |

### Cronograma General del Alcance (por fase)

| Fase                                          | Inicio      | Fin         | Duración aprox.  | Esfuerzo est. |
| --------------------------------------------- | ----------- | ----------- | ---------------- | ------------- |
| 0.0 Gestión del Proyecto                      | 01/Ago/2026 | 27/Nov/2026 | Todo el proyecto | Transversal   |
| 1.0 Arquitectura Base y Planificación Técnica | 01/Ago/2026 | 14/Ago/2026 | 2 semanas        | ~35 hs        |
| 2.0 Desarrollo del Motor Backend              | 15/Ago/2026 | 11/Sep/2026 | 4 semanas        | ~80 hs        |
| 3.0 Desarrollo del Visor Frontend             | 12/Sep/2026 | 23/Oct/2026 | 6 semanas        | ~120 hs       |
| 4.0 Módulo de Anotaciones                     | 24/Oct/2026 | 10/Nov/2026 | ~2,5 semanas     | ~35 hs        |
| 5.0 QA, Optimización y Entrega Final          | 11/Nov/2026 | 27/Nov/2026 | ~2,5 semanas     | ~40 hs        |

```mermaid
gantt
    title Cronograma General - BioSignal
    dateFormat  YYYY-MM-DD
    section Fases
    0.0 Gestión del Proyecto            :active, ges, 2026-08-01, 2026-11-27
    1.0 Arquitectura Base               :f1, 2026-08-01, 2026-08-14
    2.0 Motor Backend                   :f2, 2026-08-15, 2026-09-11
    3.0 Visor Frontend                  :f3, 2026-09-12, 2026-10-23
    4.0 Módulo de Anotaciones           :f4, 2026-10-24, 2026-11-10
    5.0 QA y Entrega Final              :f5, 2026-11-11, 2026-11-27
```

---

## Exclusiones del Proyecto

1. Mantenimiento correctivo o evolutivo del sistema una vez finalizado y entregado el Release 1.0.
2. Soporte técnico indefinido a usuarios finales más allá del cierre del proyecto.
3. Adquisición de hardware, licencias comerciales o servicios pagos de terceros.
4. Migración automática o importación masiva de datos históricos desde LightWAVE u otros sistemas externos.
5. Actividades de difusión institucional o marketing fuera del ámbito académico de la UNViMe.
6. Conexión física, integración de hardware o captura de señales biomédicas en tiempo real desde equipos médicos hospitalarios.
7. Módulos de diagnóstico automático, algoritmos de detección de patologías mediante IA, o sistemas orientados a la toma de decisiones médicas.
8. Aplicaciones móviles nativas o clientes de escritorio instalables.
9. Soporte para formatos de archivo distintos a .edf.
10. Certificación, homologación o habilitación regulatoria para uso hospitalario/clínico oficial.

---

## Restricciones del Proyecto

| Internos a la Organización                                                                                       | Ambientales o Externos a la Organización                                                                                                                         |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| El esfuerzo total del equipo no puede exceder las 360 horas ni ser menor a 260 horas.                            | Disponibilidad y configuración de la infraestructura de servidor institucional de la UNViMe (o alternativa cloud gratuita) fuera del control directo del equipo. |
| Fecha límite inflexible: 27 de noviembre de 2026, para alinearse con el cierre del calendario académico lectivo. | Reducción de disponibilidad horaria del equipo durante períodos de exámenes (mitigado con margen de flexibilidad entre Hitos 2 y 3).                             |
| Presupuesto de infraestructura comercial estrictamente $0 USD.                                                   | —                                                                                                                                                                |
| Formato de entrada soportado exclusivamente .edf; sin plugins/extensiones de navegador.                          | —                                                                                                                                                                |

## Supuestos del Proyecto

| Internos a la Organización                                                                                            | Ambientales o Externos a la Organización                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| La disponibilidad horaria del equipo, aunque condicionada por exámenes, permitirá sostener el rango de 260–360 horas. | Las Escuelas de Ciencias de la Salud y Medicina proveerán archivos de señal biomédica de prueba (reales, anonimizados) de forma oportuna antes del Hito 2/3. |
| —                                                                                                                     | La UNViMe garantizará la disponibilidad de infraestructura de servidor o los permisos institucionales necesarios para los despliegues planificados.          |
| —                                                                                                                     | Los usuarios finales dispondrán de conexión a internet estable y navegadores web modernos actualizados.                                                      |

---