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
