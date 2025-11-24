# Modelo de Clases

El modelo de clases permite representar la estructura interna del sistema AgroMarket, identificando las entidades principales, sus atributos y las relaciones entre ellas. Este modelo sirve como base para la construcción de la base de datos y para la implementación del sistema.

## Principales clases del dominio

- **Usuario:** id, nombre, correo, contraseña, rol
- **Agricultor:** ubicación, nombre de la finca, información de contacto
- **Comprador:** dirección, teléfono
- **Producto:** nombre, descripción, precio, stock, categoría, imágenes
- **Pedido:** número de pedido, fecha, total, estado
- **Carrito:** items, cantidad, subtotal
- **Valoración:** calificación, comentario, fecha

Estas clases se relacionan entre sí mediante asociaciones como agregación, composición y herencia, dependiendo del rol de cada entidad dentro del sistema.

## Diagrama de clases

<img width="1127" height="772" alt="image" src="https://github.com/user-attachments/assets/ee10ba74-2ff0-4c8c-878f-d798ccc98e07" />
