# Funcionalidades interesantes

Funcionalidades de GameVault que van más allá del CRUD tradicional, con el archivo y la línea exacta donde arranca cada implementación.

---

## 1. Búsqueda por título y filtros combinables del catálogo

El cliente puede buscar un juego escribiendo parte del título y combinar ese texto con filtros de categoría, plataforma y rango de precio. Los filtros se acumulan sobre el mismo query builder, así que se pueden aplicar todos a la vez, y los valores seleccionados se conservan en el formulario al recargar la página gracias a `request('...')`.

| Qué | Dónde |
|---|---|
| Construcción del query con filtros | `app/Http/Controllers/VideoJuegoController.php`, **línea 12** (`index`) |
| Búsqueda por título (`LIKE`) | `app/Http/Controllers/VideoJuegoController.php`, **línea 36** |
| Formulario de búsqueda y filtros | `resources/views/videojuegos/index.blade.php`, **línea 27** |
| Ruta | `routes/web.php`, ruta `videojuegos.index` |

**Por qué es interesante:** la consulta se arma condicionalmente con `when`/`filled` en vez de escribir cuatro consultas distintas, y solo se ejecuta contra MySQL una vez, ya paginada.

---

## 2. Lista de deseos (Wishlist) por cliente

Cada cliente autenticado puede guardar videojuegos en su lista de deseos desde la ficha del juego y consultarlos después en `/wishlist`. El botón cambia de estado según si el juego ya está guardado, y el contador de la barra de navegación muestra cuántos lleva.

| Qué | Dónde |
|---|---|
| Controlador completo | `app/Http/Controllers/WishlistController.php`, **línea 16** |
| Listado del cliente | `app/Http/Controllers/WishlistController.php`, **línea 18** (`index`) |
| Agregar (con protección contra duplicados) | `app/Http/Controllers/WishlistController.php`, **línea 28** (`store`) |
| Quitar | `app/Http/Controllers/WishlistController.php`, **línea 49** (`destroy`) |
| Vista de la lista | `resources/views/wishlist/index.blade.php`, **línea 15** |
| Botón agregar/quitar reutilizable | `resources/views/wishlist/_boton.blade.php`, **línea 4** |
| Contador en la barra de navegación | `resources/views/layouts/app.blade.php`, bloque `@auth` |
| Rutas | `routes/web.php`, **líneas 65 a 67** |

**Por qué es interesante:** la tabla `wishlists` tiene un índice único sobre `(usuario_id, videojuego_id)`, así que la integridad está garantizada por la base de datos y no solo por el código. El controlador usa `firstOrCreate` y revisa `wasRecentlyCreated` para distinguir un alta real de un intento duplicado sin provocar una excepción de SQL.

## 3. Promedio de calificación calculado de las reseñas

La ficha de cada videojuego muestra su calificación promedio en estrellas junto con el número de reseñas. El valor no está almacenado en ninguna columna: se calcula sobre la relación `resenas` cada vez que se consulta, así que nunca queda desactualizado cuando alguien publica o borra una reseña.

| Qué | Dónde |
|---|---|
| Accessor `promedio_calificacion` | `app/Models/VideoJuego.php`, **línea 99** |
| Relación con reseñas | `app/Models/VideoJuego.php`, **línea 68** (`resenas`) |
| Visualización en la ficha pública | `resources/views/videojuegos/show.blade.php`, **línea 22** |
| Publicación de la reseña (una por usuario) | `app/Http/Controllers/ResenaController.php`, **línea 13** (`store`) |

**Por qué es interesante:** es lógica de negocio que vive en el modelo y no en el controlador ni en la vista, y se consume desde Blade como si fuera un atributo normal (`$videojuego->promedio_calificacion`). Además, `ResenaController@store` impide que un mismo usuario reseñe dos veces el mismo juego, de modo que el promedio no se puede inflar.

---

## 4. Ficha de requisitos mínimos de PC con asignación controlada

El administrador registra los requisitos mínimos (sistema operativo, procesador, RAM, tarjeta gráfica, almacenamiento y DirectX) de un videojuego, y el cliente los ve en la ficha pública para saber si su computador corre el juego antes de comprarlo.

La relación es **uno a uno**: un videojuego tiene a lo sumo una ficha de requisitos. Por eso el formulario de creación solo ofrece los videojuegos que todavía no tienen ficha asignada; ya asignados no vuelven a aparecer en el selector.

| Qué | Dónde |
|---|---|
| Controlador de administración | `app/Http/Controllers/Admin/RequisitosMinimosPcController.php`, **línea 21** (`index`) |
| Filtro de videojuegos disponibles | `app/Http/Controllers/Admin/RequisitosMinimosPcController.php`, **línea 97** (`videojuegosSinRequisitos`) |
| Relación `hasOne` | `app/Models/VideoJuego.php`, **línea 73** (`requisitosMinimosPC`) |
| Visualización en la ficha pública | `resources/views/videojuegos/show.blade.php`, **línea 55** |
| Formulario de administración | `resources/views/admin/requisitos/_form.blade.php` |
| Rutas | `routes/web.php`, **línea 92** |

**Por qué es interesante:** la restricción 1:1 se aplica en tres niveles a la vez: `whereDoesntHave` en el selector, `unique` en la validación del request y la relación `hasOne` del modelo. Así, ni por la interfaz ni enviando el formulario a mano se puede duplicar una ficha. Al editar, el método privado vuelve a incluir el videojuego actual en el selector para que el formulario no se quede sin opción válida.

_Autor: Juanes Peña_

---

## 5. Carrito de compras y pedido desde el carrito

El cliente agrega videojuegos, DLC o tarjetas de regalo al carrito sin necesidad de iniciar sesión, o los compra de una con "Comprar ahora". En el carrito solo aparece lo que agregó: puede cambiar cantidades, quitar productos y ver el total. Al pagar se le pide iniciar sesión (lo que agregó no se pierde) y, al confirmar, se crea el pedido, se descuenta el stock y el carrito se vacía.

| Qué | Dónde |
|---|---|
| Servicio del carrito (guardado en la sesión) | `app/Services/CarritoService.php`, **línea 25** (`agregar`) |
| Normalización contra el stock actual | `app/Services/CarritoService.php`, **línea 71** (`items`) |
| Creación del pedido en una transacción | `app/Services/PedidoService.php`, **línea 22** (`crear`) |
| Bloqueo de filas para evitar sobreventa | `app/Services/PedidoService.php`, **línea 39** (`lockForUpdate`) |
| Controlador del carrito | `app/Http/Controllers/CarritoController.php` |
| Validación de las peticiones | `app/Http/Requests/CarritoRequest.php` |
| Vista del carrito | `resources/views/carrito/index.blade.php` |

**Por qué es interesante:** la lógica vive en servicios y no en los controladores. El carrito ajusta cada cantidad al stock real antes de mostrarla, así que lo que el cliente ve es exactamente lo que se cobra. Y el pedido se crea dentro de una transacción con `lockForUpdate`, de modo que dos compras al mismo tiempo no pueden vender más unidades de las que hay. Los DLC son digitales: no controlan stock.

_Autor: Juan José Acevedo_

---

## 6. Catálogo real desde la API de Steam

Los videojuegos y sus DLC traen nombre, descripción en español, precio y portada reales desde la API pública de Steam, sin necesidad de clave. Al desplegar, el contenedor ejecuta la importación y deja intactos los productos creados por el administrador y los DLC que ya están en algún pedido.

| Qué | Dónde |
|---|---|
| Cliente de la API de Steam | `app/Services/SteamService.php`, **línea 21** (`detalles`) |
| Importación de juegos | `app/Console/Commands/ImportarJuegosSteam.php` |
| Importación de DLC | `app/Console/Commands/ImportarDlcsSteam.php` |
| Ejecución al desplegar | `docker/entrypoint.sh` |

**Por qué es interesante:** es la tercera API externa que consume el proyecto, junto a FreeToGame y la de la tienda aliada, y queda encapsulada en un servicio con su propia prueba unitaria (`tests/Unit/SteamServiceTest.php`).

_Autor: Juan José Acevedo_
