```mermaid
flowchart TB
    A["Proyecto"] --> B("Parte 1") & n1["Parte 2"] & n2["Parte 3"] & n3["Parte 4"]
    B --> C{"Let me think"}
    C -- One --> D["Laptop"]
    C -- Two --> E["iPhone"]
    C -- Three --> F["fa:fa-car Car"]

    n1@{ shape: rounded}
    n2@{ shape: rounded}
```