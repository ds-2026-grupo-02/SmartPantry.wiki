# Modelo de dominio

En esta sección se documenta el modelo de dominio implementado del sistema, incluyendo sus agregados, entidades, objetos de valor, servicios de dominio, invariantes y decisiones de diseño adoptadas por el equipo.

## Operaciones principales

- Buscar un producto por código de barras o texto y consultar su detalle nutricional.
- Guardar un producto externo en el catálogo interno y detectar actualizaciones disponibles.
- Agregar productos a la despensa personal indicando cantidad de unidades (`1` a `50`) y fecha de vencimiento opcional de cada uno.
- Administrar la despensa personal: lista de productos activos, historial de consumidos, edición de fecha de vencimiento, marcar ítem como consumido, eliminar ítem y registrar notas privadas.
- Configurar preferencias alimentarias (alérgenos e ingredientes a vigilar) y visibilidad de alertas.
- Evaluar advertencias alimentarias al consultar y guardar productos.
- Detectar ítems próximos a vencer mediante un worker periódico.
- Consultar métricas agregadas de integración externa (para administrador).

## Diagrama de clases / Entidades

```mermaid
classDiagram
    class IdentityUser {
        <<ABP Identity>>
        +Guid Id
        +string UserName
        +string Email
        +string FotoPerfil
    }

    class Producto {
        <<AggregateRoot>>
        +Guid Id
        +string CodigoBarras
        +string NombreEs
        +string NombreEn
        +string Cantidad
        +string Marca
        +string ImagenUrl
        +string Categorias
        +string Ingredientes
        +string Alergenos
        +string NutriScore
        +int Nova
        +ModificarDatos()
    }

    class ItemDespensa {
        <<AggregateRoot>>
        +Guid Id
        +Guid UsuarioId
        +Guid ProductoId
        +DateTime FechaVencimiento
        +bool EsConsumido
        +ActualizarFechaVencimiento()
        +MarcarComoConsumido()
    }

    class NotaPrivadaDespensa {
        <<Entity>>
        +Guid Id
        +Guid ItemDespensaId
        +Guid UsuarioId
        +string Contenido
        +ActualizarContenido()
    }

    class PreferenciaUsuario {
        <<AggregateRoot>>
        +Guid Id
        +Guid UsuarioId
        +bool MostrarAlertas
        +Actualizar()
    }

    class AlergenoVigilar {
        <<ValueObject>>
        +string Nombre
    }

    class IngredienteVigilar {
        <<ValueObject>>
        +string Nombre
    }

    class AdvertenciaVencimiento {
        <<Entity>>
        +Guid Id
        +Guid UsuarioId
        +Guid ItemDespensaId
        +string TipoAdvertencia
        +bool EsActiva
        +bool DescartadaPorUsuario
        +DateTime FechaVencimiento
        +Desactivar()
        +MarcarComoVista()
        +Reactivar()
    }

    class AlertaCompatibilidadDescartada {
        <<Entity>>
        +Guid Id
        +Guid UsuarioId
        +string AlertaKey
    }

    class RegistroLlamadaExterna {
        <<Entity>>
        +Guid Id
        +TipoOperacionCatalogoExterno TipoOperacion
        +DateTime FechaHoraUtc
        +long DuracionMs
        +ResultadoLlamadaExterna Resultado
        +int CodigoHttp
    }

    class ValidadorAdvertenciasAlimentarias {
        <<DomainService>>
        +Evaluar(producto, preferencia)
    }

    class GestorAdvertenciasVencimiento {
        <<DomainService>>
        +ProcessExpirationsAsync()
        +SincronizarItemAsync()
        +DesactivarPorItemAsync()
    }

    class UmbralVencimiento {
        <<ValueObject>>
        +int Dias
    }

    IdentityUser "1" <-- "0..*" ItemDespensa : UsuarioId
    IdentityUser "1" <-- "0..1" PreferenciaUsuario : UsuarioId (Unique)
    IdentityUser "1" <-- "0..*" AlertaCompatibilidadDescartada : UsuarioId
    Producto "1" <-- "0..*" ItemDespensa : ProductoId (Restrict)
    ItemDespensa "1" <-- "0..1" NotaPrivadaDespensa : ItemDespensaId (Cascade)
    ItemDespensa "1" <-- "0..1" AdvertenciaVencimiento : ItemDespensaId (Unique)
    PreferenciaUsuario "1" *-- "0..50" AlergenoVigilar
    PreferenciaUsuario "1" *-- "0..50" IngredienteVigilar
    ValidadorAdvertenciasAlimentarias ..> Producto : analiza datos
    ValidadorAdvertenciasAlimentarias ..> PreferenciaUsuario : contrasta preferencias
    GestorAdvertenciasVencimiento ..> ItemDespensa : evalúa vencimientos
    GestorAdvertenciasVencimiento ..> AdvertenciaVencimiento : crea, actualiza o desactiva
    GestorAdvertenciasVencimiento ..> UmbralVencimiento : aplica umbral
```

## Invariantes

- Cada usuario tiene una única despensa y administra sus propios ítems, preferencias, notas y advertencias.
- Cada `ItemDespensa` representa una unidad física individual de un `Producto` existente. El alta en lote solo admite cantidades enteras positivas (`1` a `50`).
- Un producto interno se identifica de forma única por su código de barras y debe tener al menos un nombre válido en inglés.
- Un producto referenciado por ítems de despensa no puede borrarse.
- Una advertencia alimentaria se genera únicamente con información disponible en el producto. Si no hay coincidencias o falta información de ingredientes o alérgenos entonces no se puede afirmar que no hay riesgo (`NoVerificable`).

### Decisiones de diseño y evolución del dominio

- **Modelado de unidades y simplificación de `Cantidad`/`Unidad` en `ItemDespensa`:**
  Durante el desarrollo se decidió no incluir atributos `Cantidad` ni `Unidad` en `ItemDespensa` ni en los DTOs de edición. En su lugar:
  - La presentación/contenido neto del envase (por ejemplo, `500 g` o `1 L`) reside en `Producto.Cantidad`, tal como proviene de Open Food Facts, y se visualiza junto a cada ítem en `Mi Despensa`.
  - Cada `ItemDespensa` modela una unidad/envase físico individual. 
  - En `Mi Despensa`, cada unidad se administra individualmente (edición de fecha de vencimiento, nota privada, marcado como consumido o eliminación), lo que resuelve el caso de múltiples envases del mismo producto con distintas fechas de vencimiento.
- **Historial de ítems consumidos:**
  Al marcar un ítem como consumido, no se elimina física ni lógicamente: se marca `EsConsumido = true` y se desactivan sus advertencias de vencimiento activas. La vista de despensa filtra por defecto los ítems activos y permite consultar el historial de consumidos o eliminarlos explícitamente.
- **Umbral de vencimiento y estados de ítems:**
  Se fijó un umbral por defecto de 3 días para clasificar un ítem como `ProximoAVencer` (0 a 3 días restantes), `Vigente` (más de 3 días), `Vencido` o `SinFecha`. El cálculo utiliza `IClock`, sincroniza advertencias tanto desde `WorkerVencimientos` como ante ediciones/consumos/bajas del ítem y respeta `DescartadaPorUsuario` salvo que se modifique la fecha de vencimiento.
- **Criterio de matching de ingredientes y alérgenos:**
  La evaluación se realiza en un servicio de dominio (`ValidadorAdvertenciasAlimentarias`) que normaliza mayúsculas, acentos y espacios y aplica una tabla acotada de equivalencias español/inglés. La comparación es estrictamente textual y nunca afirma que un alimento sea seguro: devuelve `ConAdvertencias` si detecta coincidencias, `NoVerificable` si faltan ingredientes o alérgenos y no hubo cruces, o `SinCoincidenciasDetectadas` cuando los datos están completos sin coincidencias. El usuario puede descartar alertas de compatibilidad persistiendo la clave en `AlertaCompatibilidadDescartada`.
- **Modelo de notas privadas y métricas de catálogo externo:**
  - **Notas privadas:** entidad vinculada a `ItemDespensa` con eliminación en cascada, límite de 500 caracteres y aislamiento estricto por `UsuarioId`.
  - **Métricas de catálogo externo:** cada llamada HTTP a Open Food Facts registra `TipoOperacion`, `FechaHoraUtc`, `DuracionMs`, `Resultado` y `CodigoHttp`, sin almacenar tokens ni respuestas completas. El resumen agregado se expone en `MetricasCatalogoExternoAppService` protegido por el permiso administrativo `SmartPantry.Metricas.CatalogoExterno`.
- Se consolidaron los nombres del dominio en español (`ItemDespensa`, `AdvertenciaVencimiento`, `PreferenciaUsuario`).
- Se reutilizó `IdentityUser` de ABP en lugar de duplicar una entidad `Usuario`.
