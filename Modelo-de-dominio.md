# Modelo de dominio
En esta sección se documenta el modelo de dominio del sistema, incluyendo las entidades principales, sus atributos y las relaciones entre ellas.

## Operaciones principales
* Agregar un producto a la despensa
* Buscar un producto por código de barras o por su nombre y ver sus detalles
* Generar advertencias al detectar coincidencias entre alérgenos/ingredientes del producto y las preferencias de usuario
* Generar alertas cuando hay ítems de la despensa próximos a vencer
* Configurar preferencias alimentarias (alérgenos/ingredientes a vigilar)
* Guardar un producto externo en la base interna.


## Diagrama de clases / Entidades

<img width=100% height=auto alt="Diagrama UML de clases" src="https://github.com/user-attachments/assets/8772ad9a-98a5-4389-91e1-9a33c17302d1" />

[Descargar archivo editable](https://drive.google.com/file/d/1Kd4y72GbNPpLfYhe1yjY3EqFrfieh8-E/view?usp=drive_link)


## Invariantes

- Cada usuario tiene una única despensa.
- Ningún usuario puede modificar la despensa de otro.
- La cantidad de ítems de la despensa no puede tener valores negativos.
- Un producto se identifica de forma única por su código de barras.
- Una advertencia se genera únicamente con información disponible en el producto; si falta un dato, se indica como no verificable.
- Un ítem de una despensa hace referencia a exactamente un producto identificado por su código de barras.

### Decisiones de diseño y evolución del dominio

* **Simplificación del atributo `Unidad` en `PantryItem`:**
  Durante el desarrollo de las funcionalidades de la despensa (RF-11), el equipo decidió no utilizar las propiedades `Unidad` ni `Cantidad` en el modelo de dominio ni en los DTOs del sistema. En su lugar, la entidad `Producto` contiene `Cantidad`, el cual especifica la cantidad y unidad impresas en el envase (por ejemplo, 500 g).
* **Historial de ítems consumidos (`EsConsumido`):**
  Al marcar un ítem como consumido (`MarcarConsumidoAsync`), no se elimina físicamente ni por soft-delete: se marca `EsConsumido = true` y se desactivan sus advertencias de vencimiento activas (`GestorAdvertenciasVencimiento.DesactivarPorItemAsync`). La vista de despensa filtra por defecto los ítems activos (`SoloConsumidos = false`) y permite consultar el historial de consumidos (`SoloConsumidos = true`) sin generar alertas pendientes.
* **Criterio de matching de ingredientes y alérgenos (`RF-12`):**
  La evaluación se realiza en un servicio de dominio puro (`ValidadorAdvertenciasAlimentarias`) que normaliza mayúsculas, acentos y espacios (`NormalizadorTerminos`) y aplica una tabla acotada de equivalencias español/inglés (`EquivalenciasAlergenos`). La comparación es estrictamente textual y nunca afirma que un alimento sea seguro: devuelve `ConAdvertencias` si detecta coincidencias, `NoVerificable` si faltan ingredientes o alérgenos y no hubo coincidencias, o `SinCoincidenciasDetectadas` cuando hay datos completos sin cruces. Además, el usuario puede descartar alertas de compatibilidad persistiendo la clave en `AlertaCompatibilidadDescartada` (aislada por `UsuarioId`).
* **Modelo de notas privadas y métricas de catálogo externo:**
  - **Notas privadas (`NotaPrivadaDespensa`):** entidad vinculada a `ItemDespensa` con eliminación en cascada, límite de 500 caracteres y aislamiento estricto por `UsuarioId` (un usuario nunca puede leer ni modificar notas de otro).
  - **Métricas de catálogo externo (`RegistroLlamadaExterna`):** cada llamada HTTP a Open Food Facts registra `TipoOperacion`, `FechaHoraUtc`, `DuracionMs`, `Resultado` (`Success`, `NotFound`, `RateLimited`, `Timeout`, `Error`) y `CodigoHttp`. El resumen agregado (totales, tasas de éxito/error, latencia promedio, P95, máxima y serie diaria) se expone en `MetricasCatalogoExternoAppService` protegido por el permiso administrativo `SmartPantry.Metricas.CatalogoExterno`.
* **Relación con los diagramas iniciales del TP03:**
  Sobre el modelo original del TP03 se consolidaron los nombres del dominio en español (`ItemDespensa`, `AdvertenciaVencimiento`, `PreferenciaUsuario`), se incorporaron las entidades `NotaPrivadaDespensa`, `AlertaCompatibilidadDescartada` y `RegistroLlamadaExterna`, se agregó el flag `DescartadaPorUsuario` en `AdvertenciaVencimiento` para evitar reactivaciones indebidas en `WorkerVencimientos`, se reforzó la integridad referencial `Producto ← ItemDespensa` con `DeleteBehavior.Restrict` (y borrado de `Producto` restringido a `SmartPantry.Productos.Admin`) y se resolvió la foto de perfil (`RF-02`) como propiedad extendida `FotoPerfil` en `IdentityUser` con validación de MIME, Base64, *magic bytes* y límite de 2 MB.

* **Umbral de vencimiento y estados de ítems:** 
  Se estableció un umbral por defecto de 3 días para considerar un ítem como ProximoAVencer, Vigente si faltan más días, Vencido si la fecha ya pasó y SinFecha si no tiene fecha de vencimiento asignada. El cálculo se realiza de forma consistente usando IClock y desactiva advertencias si el ítem se consume, queda sin fecha o supera el umbral.

