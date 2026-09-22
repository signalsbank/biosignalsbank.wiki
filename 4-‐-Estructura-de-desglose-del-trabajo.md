```
1.0 Banco de Señales Biomédicas
    1.1 Gestión del Proyecto
        1.1.1 Acta de constitución del proyecto
        1.1.2 Especificación de requisitos de software
        1.1.3 Plan para la dirección del proyecto
        1.1.4 Reportes de avance y seguimiento
        1.1.5 Acta de cierre del proyecto
    1.2 Infraestructura y Entorno
        1.2.1 Servidores y base de datos configurados
        1.2.2 Entornos de desarrollo y pruebas
    1.3 Software: Banco de Señales
        1.3.1 Módulo de autenticación y seguridad
            1.3.1.1 Interfaz de inicio de sesión
            1.3.1.2 Interfaz de registro de usuarios
            1.3.1.3 Interfaz de recuperación de credenciales
            1.3.1.4 Sistema de control de acceso por roles (RBAC)
        1.3.2 Módulo de gestión de señales
            1.3.2.1 Formulario y procesador de carga (alta)
            1.3.2.2 Interfaz de edición de metadatos (modificación)
            1.3.2.3 Mecanismo de baja lógica (baja)
        1.3.3 Módulo de consulta y visualización
            1.3.3.1 Motor de búsqueda y filtrado por metadatos
            1.3.3.2 Renderizador interactivo de señales
            1.3.3.3 Herramienta de exportación de registros
    1.4 Aseguramiento de Calidad
        1.4.1 Reporte de pruebas unitarias
        1.4.2 Reporte de pruebas de integración y aceptación
	1.5 Sistema desplegado en ambiente de producción
```

```mermaid
flowchart LR
    R["1.0 Banco de Señales Biomédicas"]

    %% Nivel 1.x
    R --> N1_1["1.1 Gestión del Proyecto"]
    click N1_1 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-11"
    
    R --> N1_2["1.2 Infraestructura y Entorno"]
    click N1_2 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-12"
    
    R --> N1_3["1.3 Software: Banco de Señales"]
    click N1_3 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-13"
    
    R --> N1_4["1.4 Aseguramiento de Calidad"]
    click N1_4 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-14"
    
    R --> N1_5["1.5 Sistema desplegado en ambiente de producción"]
    click N1_5 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-15"

    %% Nivel 1.1.x
    N1_1 --> N1_1_1["1.1.1 Acta de constitución del proyecto"]
    click N1_1_1 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-111"
    
    N1_1 --> N1_1_2["1.1.2 Especificación de requisitos de software"]
    click N1_1_2 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-112"
    
    N1_1 --> N1_1_3["1.1.3 Plan para la dirección del proyecto"]
    click N1_1_3 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-113"
    
    N1_1 --> N1_1_4["1.1.4 Reportes de avance y seguimiento"]
    click N1_1_4 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-114"
    
    N1_1 --> N1_1_5["1.1.5 Acta de cierre del proyecto"]
    click N1_1_5 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-115"

    %% Nivel 1.2.x
    N1_2 --> N1_2_1["1.2.1 Servidores y base de datos configurados"]
    click N1_2_1 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-121"
    
    N1_2 --> N1_2_2["1.2.2 Entornos de desarrollo y pruebas"]
    click N1_2_2 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-122"

    %% Nivel 1.3.x
    N1_3 --> N1_3_1["1.3.1 Módulo de autenticación y seguridad"]
    click N1_3_1 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-131"
    
    N1_3 --> N1_3_2["1.3.2 Módulo de gestión de señales"]
    click N1_3_2 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-132"
    
    N1_3 --> N1_3_3["1.3.3 Módulo de consulta y visualización"]
    click N1_3_3 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-133"

    %% Nivel 1.3.1.x
    N1_3_1 --> N1_3_1_1["1.3.1.1 Interfaz de inicio de sesión"]
    click N1_3_1_1 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-1311"
    
    N1_3_1 --> N1_3_1_2["1.3.1.2 Interfaz de registro de usuarios"]
    click N1_3_1_2 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-1312"
    
    N1_3_1 --> N1_3_1_3["1.3.1.3 Interfaz de recuperación de credenciales"]
    click N1_3_1_3 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-1313"
    
    N1_3_1 --> N1_3_1_4["1.3.1.4 Sistema de control de acceso por roles (RBAC)"]
    click N1_3_1_4 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-1314"

    %% Nivel 1.3.2.x
    N1_3_2 --> N1_3_2_1["1.3.2.1 Formulario y procesador de carga (alta)"]
    click N1_3_2_1 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-1321"
    
    N1_3_2 --> N1_3_2_2["1.3.2.2 Interfaz de edición de metadatos (modificación)"]
    click N1_3_2_2 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-1322"
    
    N1_3_2 --> N1_3_2_3["1.3.2.3 Mecanismo de baja lógica (baja)"]
    click N1_3_2_3 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-1323"

    %% Nivel 1.3.3.x
    N1_3_3 --> N1_3_3_1["1.3.3.1 Motor de búsqueda y filtrado por metadatos"]
    click N1_3_3_1 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-1331"
    
    N1_3_3 --> N1_3_3_2["1.3.3.2 Renderizador interactivo de señales"]
    click N1_3_3_2 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-1332"
    
    N1_3_3 --> N1_3_3_3["1.3.3.3 Herramienta de exportación de registros"]
    click N1_3_3_3 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-1333"

    %% Nivel 1.4.x
    N1_4 --> N1_4_1["1.4.1 Reporte de pruebas unitarias"]
    click N1_4_1 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-141"
    
    N1_4 --> N1_4_2["1.4.2 Reporte de pruebas de integración y aceptación"]
    click N1_4_2 "https://github.com/signalsbank/biosignalsbank/wiki/4.1-%E2%80%90-Diccionario-del-EDT#paquete-de-trabajo-142"
```

