```mermaid
flowchart TB
    A["Proyecto"] L_A_B_0@--> B("Parte 1") & n1["Parte 2"] & n2["Parte 3"] & n3["Parte 4"] & n4["Parte 5"]
    B --> C{"Let me think"}
    C -- One --> D["Laptop"]
    C -- Two --> E["iPhone"]
    C -- Three --> F["fa:fa-car Car"]

    n1@{ shape: rounded}
    n2@{ shape: rounded}
    n3@{ shape: rounded}
    n4@{ shape: rounded}

    L_A_B_0@{ curve: linear } 
    L_A_n1_0@{ curve: linear } 
    L_A_n2_0@{ curve: linear } 
    L_A_n3_0@{ curve: linear }
```