# EDT (WBS) — Diagramas por Fase

Banco de Señales Biomédicas (BioSignal)

## Leyenda (aplica a todos los diagramas)

| Color      | Nivel              |
| ---------- | ------------------ |
| 🔵 Azul    | Fase               |
| 🟠 Naranja | Subproducto        |
| 🟢 Verde   | Paquete de trabajo |

---

## Fase 0.0 — Gestión del Proyecto

```mermaid
flowchart TD
    P0["0.0 Gestión del Proyecto"]

    P0 --> S01["0.1 Documentación de Gestión"]
    S01 --> W0101["0.1.1 Acta de Constitución y Requisitos aprobados"]
    S01 --> W0102["0.1.2 Scope Statement aprobado"]
    S01 --> W0103["0.1.3 EDT y Diccionario EDT aprobados"]
    S01 --> W0104["0.1.4 Cronograma, presupuesto e interesados aprobados"]

    classDef fase fill:#2563eb,stroke:#1d4ed8,color:#ffffff;
    classDef subproducto fill:#f97316,stroke:#c2410c,color:#ffffff;
    classDef paquete fill:#16a34a,stroke:#15803d,color:#ffffff;

    class P0 fase
    class S01 subproducto
    class W0101,W0102,W0103,W0104 paquete
```

---

## Fase 1.0 — Arquitectura Base y Planificación Técnica

```mermaid
flowchart TD
    P1["1.0 Arquitectura Base y Planificación Técnica"]

    P1 --> S11["1.1 Entorno de Desarrollo"]
    S11 --> W111["1.1.1 Entorno y repositorio configurados"]
    S11 --> W112["1.1.2 Prueba de concepto WFDB"]

    P1 --> S12["1.2 Especificación Técnica"]
    S12 --> W121["1.2.1 Arquitectura y stack tecnológico definidos"]

    classDef fase fill:#2563eb,stroke:#1d4ed8,color:#ffffff;
    classDef subproducto fill:#f97316,stroke:#c2410c,color:#ffffff;
    classDef paquete fill:#16a34a,stroke:#15803d,color:#ffffff;

    class P1 fase
    class S11,S12 subproducto
    class W111,W112,W121 paquete
```

---

## Fase 2.0 — Desarrollo del Motor Backend

```mermaid
flowchart TD
    P2["2.0 Desarrollo del Motor Backend"]

    P2 --> S21["2.1 Diseño de API y BD"]
    S21 --> W211["2.1.1 Modelo de datos y esquema de BD"]
    S21 --> W212["2.1.2 Diseño de API REST"]

    P2 --> S22["2.2 Implementación Backend"]
    S22 --> W221["2.2.1 Módulo de autenticación y roles"]
    S22 --> W222["2.2.2 Módulo de ingesta y parseo EDF"]
    S22 --> W223["2.2.3 API de streaming de señales"]

    P2 --> S23["2.3 Pruebas Backend"]
    S23 --> W231["2.3.1 Pruebas unitarias e integración"]

    classDef fase fill:#2563eb,stroke:#1d4ed8,color:#ffffff;
    classDef subproducto fill:#f97316,stroke:#c2410c,color:#ffffff;
    classDef paquete fill:#16a34a,stroke:#15803d,color:#ffffff;

    class P2 fase
    class S21,S22,S23 subproducto
    class W211,W212,W221,W222,W223,W231 paquete
```

---

## Fase 3.0 — Desarrollo del Visor Frontend

```mermaid
flowchart TD
    P3["3.0 Desarrollo del Visor Frontend"]

    P3 --> S31["3.1 Diseño UI/UX"]
    S31 --> W311["3.1.1 Mockups y flujo de navegación"]

    P3 --> S32["3.2 Implementación Frontend"]
    S32 --> W321["3.2.1 Visor Canvas/WebGL"]
    S32 --> W322["3.2.2 Selección de canales"]
    S32 --> W323["3.2.3 Integración frontend-backend"]

    P3 --> S33["3.3 Pruebas Frontend"]
    S33 --> W331["3.3.1 Pruebas de rendimiento (30 FPS)"]

    classDef fase fill:#2563eb,stroke:#1d4ed8,color:#ffffff;
    classDef subproducto fill:#f97316,stroke:#c2410c,color:#ffffff;
    classDef paquete fill:#16a34a,stroke:#15803d,color:#ffffff;

    class P3 fase
    class S31,S32,S33 subproducto
    class W311,W321,W322,W323,W331 paquete
```

---

## Fase 4.0 — Módulo de Anotaciones

```mermaid
flowchart TD
    P4["4.0 Módulo de Anotaciones"]

    P4 --> S41["4.1 Diseño y Modelado"]
    S41 --> W411["4.1.1 Modelo de datos de anotaciones"]

    P4 --> S42["4.2 Implementación"]
    S42 --> W421["4.2.1 Módulo Scribe"]
    S42 --> W422["4.2.2 Persistencia de anotaciones en BD"]

    classDef fase fill:#2563eb,stroke:#1d4ed8,color:#ffffff;
    classDef subproducto fill:#f97316,stroke:#c2410c,color:#ffffff;
    classDef paquete fill:#16a34a,stroke:#15803d,color:#ffffff;

    class P4 fase
    class S41,S42 subproducto
    class W411,W421,W422 paquete
```

---

## Fase 5.0 — QA, Optimización y Entrega Final

```mermaid
flowchart TD
    P5["5.0 QA, Optimización y Entrega Final"]

    P5 --> S51["5.1 Aseguramiento de Calidad"]
    S51 --> W511["5.1.1 Pruebas de estrés y carga"]
    S51 --> W512["5.1.2 Pruebas cross-browser"]
    S51 --> W513["5.1.3 Auditoría de anonimización"]

    P5 --> S52["5.2 Despliegue y Cierre"]
    S52 --> W521["5.2.1 Despliegue en producción"]
    S52 --> W522["5.2.2 Documentación y manuales"]
    S52 --> W523["5.2.3 Catálogo de 50 señales"]
    S52 --> W524["5.2.4 Acta de cierre firmada"]

    classDef fase fill:#2563eb,stroke:#1d4ed8,color:#ffffff;
    classDef subproducto fill:#f97316,stroke:#c2410c,color:#ffffff;
    classDef paquete fill:#16a34a,stroke:#15803d,color:#ffffff;

    class P5 fase
    class S51,S52 subproducto
    class W511,W512,W513,W521,W522,W523,W524 paquete
```
