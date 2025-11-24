La plataforma AgroMarket adopta el patrón arquitectónico MVC (Modelo–Vista–Controlador), ya que permite organizar el sistema en capas independientes y facilita la evolución del proyecto sin afectar todo el código.

## Modelo (Model)

Representa la lógica del negocio y la gestión de datos. Aquí se ubican las entidades, validaciones y reglas del sistema.  
En AgroMarket, el modelo abarca componentes como:

* usuarios (agricultores, compradores y administradores)
* productos e inventario
* pedidos y estados de compra
* valoraciones y comentarios

El modelo define cómo se almacenan los datos y qué operaciones son válidas sobre ellos.

## Vista (View)

Corresponde a la interfaz con la que interactúan los usuarios.  

Incluye páginas como:

* registro e inicio de sesión
* catálogo y búsqueda de productos
* detalles del producto
* carrito y proceso de compra
* panel de administración

La vista solo muestra información, no procesa lógica del negocio.

## Controlador (Controller)

Actúa como intermediario entre la vista y el modelo. 
 
Recibe solicitudes del usuario, ejecuta la lógica necesaria y devuelve una respuesta.

Ejemplo:  

Un comprador agrega un producto al carrito → el controlador valida disponibilidad, actualiza el modelo y envía la confirmación a la vista.

## Flujo general de MVC en AgroMarket

1. El usuario realiza una acción en la interfaz (clic, búsqueda, registro).
2. La solicitud llega al controlador correspondiente.
3. El controlador consulta o modifica datos del modelo.
4. El controlador devuelve la información procesada a la vista.
5. La vista actualiza lo que el usuario ve en pantalla.

## Beneficios para el proyecto

* mantenimiento más sencillo
* crecimiento modular del sistema
* trabajo colaborativo sin conflictos
* mayor facilidad para realizar pruebas
* separación clara entre datos, lógica y presentación

Gracias a esta arquitectura, AgroMarket puede escalar incorporando nuevas funciones —por ejemplo, pasarela de pagos o geolocalización— sin alterar toda la aplicación.
