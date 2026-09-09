```mermaid
graph TD
    A[Inicio] --> B(Proceso)
    B --> C{¿Funciona?}
    C -->|Sí| D[Fin]
    C -->|No| E[Revisar código]
    E --> B
```