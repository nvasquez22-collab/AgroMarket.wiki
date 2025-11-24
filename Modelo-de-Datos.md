# Modelo de Datos

El modelo de datos describe cómo se almacenará y relacionará la información dentro de la plataforma AgroMarket. Su propósito es estructurar las entidades principales y garantizar integridad, consistencia y eficiencia en las operaciones del sistema.

## Entidades principales

- **Usuario:** información básica y credenciales
- **Agricultor:** datos del productor y su finca
- **Comprador:** dirección y datos de contacto
- **Producto:** descripción, precio, inventario y categoría
- **Pedido:** total, fecha, estado y comprador asociado
- **DetallePedido:** productos incluidos en cada pedido, cantidad y valor
- **Valoración:** comentarios y calificación sobre productos

## Relaciones relevantes

- Un usuario puede ser agricultor o comprador.
- Un agricultor puede publicar muchos productos.
- Un comprador puede realizar varios pedidos.
- Un pedido puede contener múltiples productos a través de DetallePedido.
- Un producto puede recibir muchas valoraciones.

## Diagrama ER

📌 *Aquí irá la imagen del modelo de datos generado en StarUML o herramienta equivalente.*

(Se insertará una vez el diagrama esté finalizado y exportado.)
