# Bienvenidos a la Wiki de AppWebEntornosPedidos.

## Aquí os dejo las especificaciones de la API desarrolladas para esta aplicación:

Por defecto, al lanzarla, se podrá acceder a ella en la dirección "http://localhost:8080", y las instrucciones de la API estarán disponibles en esa misma dirección, añadiendo lo siguiente a la ruta:

/api/clientes          (método GET) -> Devuelve la lista de todos los clientes de la BBDD

/api/comerciales       (método GET) -> Devuelve la lista de todos los comerciales de la BBDD

/api/pedidos           (método GET) -> Devuelve la lista de todos los pedidos de la BBDD

***

/api/clientes/3        (método GET) -> Devuelve el cliente cuyo id es 3

/api/comerciales/3     (método GET) -> Devuelve el comercial cuyo id es 3

/api/pedidos/3         (método GET) -> Devuelve el pedido cuyo id es 3

***

/api/clientes/3        (método DELETE) -> Borra el cliente cuyo id es 3

/api/comerciales/3     (método DELETE) -> Borra el comercial cuyo id es 3

/api/pedidos/3         (método DELETE) -> Borra el pedido cuyo id es 3

***

/api/clientes/3        (método PUT) -> Acompañado de un cliente, cambia los valores de los campos del cliente cuyo id es 3 en la BBDD por los nuevos

/api/comerciales/3     (método PUT) -> Acompañado de un comercial, cambia los valores de los campos del comercial cuyo id es 3 en la BBDD por los nuevos

/api/pedidos/3         (método PUT) -> Acompañado de un pedido, cambia los valores de los campos del pedido cuyo id es 3 en la BBDD por los nuevos

***

/api/clientes        (método POST) -> Acompañado de un cliente, crea un nuevo cliente en la BBDD con los datos que contiene el que le estamos pasando

/api/comerciales     (método POST) -> Acompañado de un comercial, crea un nuevo comercial en la BBDD con los datos que contiene el que le estamos pasando

/api/pedidos         (método POST) -> Acompañado de un pedido, crea un nuevo pedido en la BBDD con los datos que contiene el que le estamos pasando
