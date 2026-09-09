```mermaid
treeView-beta
            my-project/
                src/
                    components/
                        Button.tsx
                        Header.tsx
                    App.tsx
                    index.js
                .gitignore
                package.json
                README.md
```


```mermaid
graph TD
    %% Nivel 1: Proyecto Global
    Proyecto[1.0 Proyecto Software]

    %% Nivel 2: Fases Principales
    Fase1[1.1 Requisitos]
    Fase2[1.2 Diseño]
    Fase3[1.3 Desarrollo]

    Proyecto --> Fase1
    Proyecto --> Fase2
    Proyecto --> Fase3

    %% Nivel 3: Entregables / Paquetes de trabajo
    Fase1 --> E11[1.1.1 Entrevistas]
    Fase1 --> E12[1.1.2 Documento SRS]

    Fase2 --> E21[1.2.1 Diseño de UI]
    Fase2 --> E22[1.2.2 Modelo de BD]

    Fase3 --> E31[1.3.1 Código Frontend]
    Fase3 --> E32[1.3.2 Código Backend]
```

```mermaid
mindmap
  root((1.0 Proyecto Software))
    1.1 Requisitos
      1.1.1 Entrevistas con Clientes
      1.1.2 Especificación SRS
    1.2 Diseño y Arquitectura
      1.2.1 Diseño de Interfaces
      1.2.2 Modelo Entidad-Relación
    1.3 Desarrollo
      1.3.1 Componentes Frontend
      1.3.2 Lógica Backend
```