# Funcionalidades interesantes

Cuatro funcionalidades de GameVault que van más allá del CRUD tradicional con el archivo y la línea exacta donde arranca cada implementación.



---

## 1. Búsqueda por título y filtros combinables del catálogo

El cliente puede buscar un juego escribiendo parte del título y combinar ese texto con filtros de categoría, plataforma y rango de precio. Los filtros se acumulan sobre el mismo query builder, así que se pueden aplicar todos a la vez, y los valores seleccionados se conservan en el formulario al recargar la página gracias a `request('...')`.

| Qué | Dónde |
|---|---|
| Construcción del query con filtros | `app/Http/Controllers/VideoJuegoController.php` — **línea 11** (`index`) |
| Búsqueda por título (`LIKE`) | `app/Http/Controllers/VideoJuegoController.php` — **línea 34** |
| Formulario de búsqueda y filtros | `resources/views/videojuegos/index.blade.php` — **línea 13** |
| Ruta | `routes/web.php` — `videojuegos.index` |

**Por qué es interesante:** la consulta se arma condicionalmente con `when`/`filled` en vez de escribir cuatro consultas distintas, y solo se ejecuta contra MySQL una vez, ya paginada.

---

## 2. Lista de deseos (Wishlist) por cliente

Cada cliente autenticado puede guardar videojuegos en su lista de deseos desde la ficha del juego y consultarlos después en `/wishlist`. El botón cambia de estado según si el juego ya está guardado, y el contador de la barra de navegación muestra cuántos lleva.

| Qué | Dónde |
|---|---|
| Controlador completo | `app/Http/Controllers/WishlistController.php` — **línea 14** |
| Listado del cliente | `app/Http/Controllers/WishlistController.php` — **línea 16** (`index`) |
| Agregar (con protección contra duplicados) | `app/Http/Controllers/WishlistController.php` — **línea 26** (`store`) |
| Quitar | `app/Http/Controllers/WishlistController.php` — **línea 47** (`destroy`) |
| Vista de la lista | `resources/views/wishlist/index.blade.php` — **línea 10** |
| Botón agregar/quitar reutilizable | `resources/views/wishlist/_boton.blade.php` — **línea 5** |
| Contador en la barra de navegación | `resources/views/layouts/app.blade.php` — bloque `@auth` |
| Rutas | `routes/web.php` — **líneas 42 a 44** |

**Por qué es interesante:** la tabla `wishlists` tiene un índice único sobre `(usuario_id, videojuego_id)`, así que la integridad está garantizada por la base de datos y no solo por el código. El controlador usa `firstOrCreate` y revisa `wasRecentlyCreated` para distinguir un alta real de un intento duplicado sin provocar una excepción de SQL.



## 3. Promedio de calificación calculado de las reseñas

La ficha de cada videojuego muestra su calificación promedio en estrellas junto con el número de reseñas. El valor no está almacenado en ninguna columna: se calcula sobre la relación `resenas` cada vez que se consulta, así que nunca queda desactualizado cuando alguien publica o borra una reseña.

| Qué | Dónde |
|---|---|
| Accessor `promedio_calificacion` | `app/Models/VideoJuego.php` — **línea 69** |
| Relación con reseñas | `app/Models/VideoJuego.php` — **línea 42** (`resenas`) |
| Visualización en la ficha pública | `resources/views/videojuegos/show.blade.php` — **línea 27** |
| Publicación de la reseña (una por usuario) | `app/Http/Controllers/ResenaController.php` — **línea 12** (`store`) |

**Por qué es interesante:** es lógica de negocio que vive en el modelo y no en el controlador ni en la vista, y se consume desde Blade como si fuera un atributo normal (`$videojuego->promedio_calificacion`). Además, `ResenaController@store` impide que un mismo usuario reseñe dos veces el mismo juego, de modo que el promedio no se puede inflar.

---

## 4. Ficha de requisitos mínimos de PC con asignación controlada

El administrador registra los requisitos mínimos (sistema operativo, procesador, RAM, tarjeta gráfica, almacenamiento y DirectX) de un videojuego, y el cliente los ve en la ficha pública para saber si su computador corre el juego antes de comprarlo.

La relación es **uno a uno**: un videojuego tiene a lo sumo una ficha de requisitos. Por eso el formulario de creación solo ofrece los videojuegos que todavía no tienen ficha asignada; ya asignados no vuelven a aparecer en el selector.

| Qué | Dónde |
|---|---|
| Controlador de administración | `app/Http/Controllers/Admin/RequisitosMinimosPcController.php` — **línea 19** (`index`) |
| Filtro de videojuegos disponibles | `app/Http/Controllers/Admin/RequisitosMinimosPcController.php` — **línea 95** (`videojuegosSinRequisitos`) |
| Relación `hasOne` | `app/Models/VideoJuego.php` — **línea 52** (`requisitosMinimosPC`) |
| Visualización en la ficha pública | `resources/views/videojuegos/show.blade.php` — **línea 44** |
| Formulario de administración | `resources/views/admin/requisitos/_form.blade.php` |
| Rutas | `routes/web.php` — **línea 65** |

**Por qué es interesante:** la restricción 1:1 se aplica en tres niveles a la vez — `whereDoesntHave` en el selector, `unique` en la validación del request y la relación `hasOne` del modelo — de modo que ni por la interfaz ni enviando el formulario a mano se puede duplicar una ficha. Al editar, el método privado vuelve a incluir el videojuego actual en el selector para que el formulario no se quede sin opción válida.

_Autor: Juanes Peña_

---

## Funcionalidades adicionales pendientes


- Carrito de compra y confirmación de pedido con descuento automático de stock.
- Generación del detalle de pedido a partir del carrito.
