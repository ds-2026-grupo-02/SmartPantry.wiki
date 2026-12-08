# Arquitectura y despliegue

En esta sección se detalla la arquitectura general de la aplicación y la estrategia utilizada para su despliegue.

## Arquitectura adoptada

Para el desarrollo del sistema de Despensa inteligente y perfil nutricional (SmartPantry) se ha adoptado una arquitectura de **monolito en capas basado en ABP Application (Layered)** con Angular, ASP.NET Core, Entity Framework Core y SQL Server.

### Características principales de la solución:

- **Backend unificado:** La aplicación cuenta con un único backend desplegable, un único repositorio de código y un único pipeline de integración continua.
- **Separación lógica en capas:** 
  - **Angular (Cliente SPA):** Vistas, formularios, estados de carga/vacío/error, localización inglés/español y el consumo de la API propia mediante proxies generados por ABP.
  - **HttpApi.Host y HttpApi:** Exposición HTTP/REST, autenticación con OpenIddict, composición de dependencias, cliente HTTP hacia Open Food Facts y ejecución del worker periódico de vencimientos.
  - **Application y Application.Contracts:** DTOs, permisos, contratos de servicios y casos de uso que autorizan y coordinan operaciones sin acoplarse a HTTP ni a EF Core.
  - **Domain y Domain.Shared:** Modelo de dominio, agregados, objetos de valor, reglas puras, constantes, códigos de error y localización.
  - **EntityFrameworkCore y DbMigrator:** `SmartPantryDbContext`, mapeos, índices, repositorios, migraciones y *seeding* inicial sobre SQL Server.
* **Ausencia de microservicios:** Todo el sistema opera como un monolito en capas bajo ABP.io. 



### Justificación de la arquitectura elegida:

- **Ventaja principal:** Ofrece una menor complejidad general para diseñar, desarrollar, probar y desplegar la aplicación durante el transcurso de la cursada.
- **Riesgo principal:** Existe el riesgo potencial de sufrir acoplamiento interno entre las capas si no se respetan estrictamente las responsabilidades y dependencias unidireccionales que propone ABP.

## Diagrama de componentes

### Simplificado

```mermaid
flowchart LR
    Angular["Angular"] -.->|HTTP / Proxies ABP| Host["HttpApi.Host"]
    Host -.-> App["Application"]
    Host -.-> EF["EntityFrameworkCore"]
    Host -.->|IHttpClientFactory| OFF["Open Food Facts (API v3 y Search-a-licious)"]
    App -.-> Domain["Domain"]
    EF -.-> Domain
    EF -.-> DB[("SQL Server")]
```

### Completo

```mermaid
flowchart TD
    subgraph Frontend ["Presentación (Angular)"]
        Angular["SmartPantry Angular SPA"]
    end

    subgraph HostLayer ["Capa Host y Exposición (.NET)"]
        Host["SmartPantry.HttpApi.Host"]
        HttpApi["SmartPantry.HttpApi"]
        OffClient["OpenFoodFactsProductCatalogClient"]
        Worker["WorkerVencimientos"]
    end

    subgraph AppLayer ["Capa de Aplicación"]
        App["SmartPantry.Application"]
        Contracts["SmartPantry.Application.Contracts"]
    end

    subgraph DomainLayer ["Capa de Dominio"]
        Domain["SmartPantry.Domain"]
        Shared["SmartPantry.Domain.Shared"]
    end

    subgraph InfraLayer ["Persistencia y Migraciones"]
        EFCore["SmartPantry.EntityFrameworkCore"]
        Migrator["SmartPantry.DbMigrator"]
    end

    SQL[("SQL Server")]
    OFF["Open Food Facts"]

    Angular -->|HTTPS REST y OAuth2| Host
    Host --> HttpApi
    Host --> App
    Host --> EFCore
    Host --> OffClient
    Host --> Worker
    OffClient -.->|Implementa IExternalProductCatalogClient| App
    OffClient -->|HTTPS GET y POST| OFF
    Worker --> Domain
    HttpApi --> Contracts
    App --> Contracts
    App --> Domain
    EFCore --> Domain
    EFCore -->|EF Core| SQL
    Migrator --> EFCore
    Migrator -->|Aplica migraciones| SQL
    Domain --> Shared
    Contracts --> Shared
```


## Diagrama de despliegue

### Simplificado

```mermaid
flowchart TB
    subgraph Cliente ["Dispositivo / Navegador del Usuario"]
        Angular["Aplicación Web (Angular)"]
    end

    subgraph AppServer ["Servidor de Aplicación"]
        Backend["Backend ASP.NET Core (ABP + WorkerVencimientos)"]
    end

    subgraph External ["Open Food Facts"]
        OFF["Product Opener API v3 y Search-a-licious"]
    end

    subgraph DbServer ["Servidor de Base de Datos"]
        SQL[("Base de Datos SQL Server")]
    end

    Angular -->|HTTPS| Backend
    Backend -->|HTTPS| OFF
    Backend -->|Conexión a Base de Datos| SQL
```

### Completo

```mermaid
flowchart LR
    subgraph Cliente ["Dispositivo del Usuario (Navegador Web)"]
        SPA["Aplicación Web Angular"]
    end

    subgraph AppServer ["Servidor de Aplicación (Monolito .NET 10)"]
        API["SmartPantry.HttpApi.Host"]
        BG["WorkerVencimientos"]
    end

    subgraph DeployTool ["Proceso de Migración (Bajo demanda)"]
        DbMig["SmartPantry.DbMigrator"]
    end

    subgraph DbServer ["Servidor de Base de Datos"]
        DB[("SQL Server")]
    end

    subgraph OffCloud ["Ecosistema Externo (Open Food Facts)"]
        OFFv3["Product Opener API v3 (Consulta por código de barras)"]
        OFFSearch["Search-a-licious API (Búsqueda paginada por texto)"]
    end

    SPA -->|HTTPS · REST y OAuth2 PKCE| API
    API -->|EF Core · TDS| DB
    BG -->|EF Core · sin sesión HTTP| DB
    DbMig -->|Migraciones y Seeding| DB
    API -->|HTTPS GET · User-Agent| OFFv3
    API -->|HTTPS POST · User-Agent| OFFSearch
```

## Decisiones de arquitectura e implementación

- **Inversión de dependencias entre capas:** `SmartPantry.Domain` no depende de HTTP, Angular ni EF Core. `SmartPantry.Application` depende únicamente de `SmartPantry.Domain` (repositorios `IRepository<T>`) y define la interfaz propia `IExternalProductCatalogClient`; es `SmartPantry.HttpApi.Host` quien compone `SmartPantry.EntityFrameworkCore` y registra `OpenFoodFactsProductCatalogClient` mediante `IHttpClientFactory` y `OpenFoodFactsOptions`.
- **Integración externa dual (Open Food Facts):** `OpenFoodFactsProductCatalogClient` consulta Product Opener API v3 (`GET`) para códigos de barras y Search-a-licious (`POST`) para búsqueda paginada por texto libre, traduciendo las respuestas a DTOs propios, normalizando/truncando campos según `ProductoConsts` y registrando métricas estructuradas sin PII ni cuerpos JSON en los logs.
- **Procesamiento periódico embebido:** `WorkerVencimientos` corre como Background Worker de ABP dentro del mismo proceso monolítico `SmartPantry.HttpApi.Host`, operando sobre ítems persistidos sin requerir sesión HTTP ni conexión a Open Food Facts.
- **Migraciones desacopladas:** `SmartPantry.DbMigrator` aplica las migraciones versionadas de EF Core y realiza el *seeding* inicial de ABP/OpenIddict contra SQL Server antes de iniciar el host web.
