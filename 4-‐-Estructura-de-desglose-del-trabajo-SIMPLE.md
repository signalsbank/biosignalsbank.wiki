# Estructura de Desglose de Trabajo (EDT / WBS) - Banco de Señales Biomédicas

## 1. Estructura Jerárquica de la EDT

```mermaid
flowchart LR
    Root["1.0 Banco de Señales Biomédicas"]

    %% Nivel 2
    Root --> M1["1.1 Gestión del Proyecto"]
    Root --> M2["1.2 Arquitectura y Diseño"]
    Root --> M3["1.3 Seguridad y Acceso"]
    Root --> M4["1.4 Ingesta y Backoffice"]
    Root --> M5["1.5 Portal y Visor Público"]
    Root --> M6["1.6 Infraestructura"]
    Root --> M7["1.7 Control de Calidad"]
    Root --> M8["1.8 Puesta en Producción"]

    %% 1.1 Gestión del Proyecto
    M1 --> M1_1["1.1.1 Planificación y Alcance"]
    M1 --> M1_2["1.1.2 Monitoreo y Control"]
    M1 --> M1_3["1.1.3 Cierre y Entrega"]

    %% 1.2 Arquitectura y Diseño
    M2 --> M2_1["1.2.1 Estándares Biomédicos (EDF, WFDB)"]
    M2 --> M2_2["1.2.2 Modelo de Datos y API"]
    M2 --> M2_3["1.2.3 Prototipado UI/UX"]

    %% 1.3 Seguridad y Acceso
    M3 --> M3_1["1.3.1 Autenticación y Sesiones Admin"]
    M3 --> M3_2["1.3.2 Control de Acceso (RBAC)"]
    M3 --> M3_3["1.3.3 Desidentificación y Anonimización"]

    %% 1.4 Ingesta y Backoffice
    M4 --> M4_1["1.4.1 Carga e Ingesta Multicanal"]
    M4_1 --> M4_1_1["1.4.1.1 Parsing y Validación Fs/Canales"]
    M4_1 --> M4_1_2["1.4.1.2 Extracción de Metadatos"]
    M4 --> M4_2["1.4.2 Gestión de Registros"]
    M4_2 --> M4_2_1["1.4.2.1 Edición de Fichas Clínicas"]
    M4_2 --> M4_2_2["1.4.2.2 Versionado de Archivos"]
    M4 --> M4_3["1.4.3 Ciclo de Vida y Purga"]
    M4_3 --> M4_3_1["1.4.3.1 Baja Lógica / Física"]
    M4_3 --> M4_3_2["1.4.3.2 Depuración en Storage"]

    %% 1.5 Portal y Visor Público
    M5 --> M5_1["1.5.1 Catálogo y Búsqueda"]
    M5_1 --> M5_1_1["1.5.1.1 Filtros por Modalidad (ECG/EEG)"]
    M5_1 --> M5_1_2["1.5.1.2 Indexador por Patología"]
    M5 --> M5_2["1.5.2 Visor Web Interactivo"]
    M5_2 --> M5_2_1["1.5.2.1 Renderizador Canvas/WebGL"]
    M5_2 --> M5_2_2["1.5.2.2 Controles de Señal (Zoom, Calibración)"]
    M5_2 --> M5_2_3["1.5.2.3 Ficha Técnica de Registro"]
    M5 --> M5_3["1.5.3 Módulo de Exportación"]
    M5_3 --> M5_3_1["1.5.3.1 Descarga de Registros Crudos"]
    M5_3 --> M5_3_2["1.5.3.2 Exportación de Metadatos (JSON/CSV)"]

    %% 1.6 Infraestructura
    M6 --> M6_1["1.6.1 Base de Datos Relacional"]
    M6 --> M6_2["1.6.2 Almacenamiento de Objetos"]
    M6 --> M6_3["1.6.3 Capa de Caché para Señales"]

    %% 1.7 Control de Calidad
    M7 --> M7_1["1.7.1 Pruebas Unitarias e Integración"]
    M7 --> M7_2["1.7.2 Benchmark de Renderizado Gráfico"]
    M7 --> M7_3["1.7.3 Compatibilidad Cross-Browser"]

    %% 1.8 Puesta en Producción
    M8 --> M8_1["1.8.1 Pipeline CI/CD"]
    M8 --> M8_2["1.8.2 Despliegue en Producción"]
```

---

## 2. Diccionario de la EDT (Paquetes de Trabajo)

| Código | Paquete de Trabajo | Entregable y Criterio de Aceptación | Rol Responsable |
| :--- | :--- | :--- | :--- |
| **1.1.1** | **Planificación y Alcance** | Acta de constitución del proyecto (Project Charter), cronograma base y matriz de gestión de riesgos aprobada. | Gestor de Proyecto |
| **1.2.1** | **Definición de Estándares Biomédicos** | Documento técnico de formatos soportados (PhysioNet WFDB, EDF/EDF+, CSV), validación de frecuencia de muestreo ($F_s$), unidades físicas ($\text{mV}, \mu\text{V}$) y calibración. | Líder Técnico |
| **1.2.2** | **Modelo de Datos y API** | Esquema de base de datos relacional normalizado y contratos de API REST/GraphQL documentados bajo OpenAPI/Swagger. | Arquitecto de Software |
| **1.3.1** | **Autenticación Administrativa** | Módulo de autenticación seguro (OAuth2/JWT con 2FA) exclusivo para administradores; el acceso público de consulta permanece sin barreras. | Desarrollador Backend |
| **1.3.3** | **Desidentificación y Anonimización** | Algoritmo de filtrado que elimina u ofusca datos personales identificables (PII) en cabeceras de archivos según normativas HIPAA/GDPR. | Especialista en Seguridad |
| **1.4.1.1** | **Parsing Multicanal de Señales** | Worker de procesamiento para lectura de binarios, validación de integridad temporal y segmentación de canales sin pérdida de muestras. | Desarrollador Backend |
| **1.4.1.2** | **Extracción de Metadatos** | Extractor automatizado de metadatos clínicos y técnicos (frecuencia, duración, electrodos, filtros aplicados) indexados en la base de datos. | Desarrollador Backend |
| **1.4.2.1** | **Edición de Fichas Clínicas** | Interfaz del backoffice para asignar y modificar etiquetas diagnósticas, condiciones del paciente y clasificaciones CIE-10/SNOMED. | Desarrollador Fullstack |
| **1.4.3.1** | **Baja Lógica y Física** | Módulo de gestión de ciclo de vida con soft-delete para auditoría y eliminación definitiva programada. | Desarrollador Fullstack |
| **1.5.1.1** | **Filtros por Modalidad** | Buscador frontal con facetas dinámicas para segmentar registros por técnica (ECG, EEG, EMG, EGG) y número de canales. | Desarrollador Frontend |
| **1.5.2.1** | **Renderizador Gráfico de Señales** | Visor optimizado en Canvas/WebGL con capacidad de graficar series temporales continuas a 60 FPS sin degradación de memoria en el cliente. | Desarrollador Frontend |
| **1.5.2.2** | **Controles de Inspección de Señal** | Herramientas interactivas: zoom horizontal/vertical, paneo temporal, grilla médica milimetrada, ganancia ($\text{mm/mV}$) y velocidad ($\text{mm/s}$). | Desarrollador Frontend |
| **1.5.3.1** | **Descarga de Señales Crudas** | Endpoint público con endpoints firmados (presigned URLs) para descarga de registros íntegros en formatos estándar. | Desarrollador Backend |
| **1.6.2** | **Almacenamiento de Objetos** | Bucket S3/MinIO configurado con políticas de lectura pública, control de ciclo de vida e integridad de archivos mediante sumas SHA-256. | Ingeniero DevOps |
| **1.7.2** | **Benchmark de Renderizado** | Informe de pruebas de estrés que certifique fluidez en el cliente web con señales de larga duración (ej. Holter 24h, $F_s \ge 1000\text{ Hz}$). | Analista QA |
| **1.8.1** | **Pipeline CI/CD** | Flujo automatizado de integración y entrega continua (linting, tests unitarios, construcción de imágenes Docker y deploy a staging). | Ingeniero DevOps |