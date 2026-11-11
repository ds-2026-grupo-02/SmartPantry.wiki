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

### 💡 Decisiones de diseño y evolución del dominio

* **Simplificación del atributo `Unidad` en `PantryItem`:**
  Durante el desarrollo de las funcionalidades de la despensa (RF-11), el equipo decidió no utilizar la propiedad `Unidad` en el modelo de dominio ni en los DTOs del sistema.
  * **Justificación:** Las operaciones de control de stock y consumo de la despensa se gestionan mediante cantidades absolutas (números enteros/decimales). Para mantener un modelo limpio, reducir complejidad innecesaria en la UI y simplificar las validaciones del servidor, las operaciones de actualización responden únicamente por los atributos `Cantidad` (que no puede ser negativa) y `FechaVencimiento`.
