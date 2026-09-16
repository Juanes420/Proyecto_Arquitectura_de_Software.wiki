# Reglas de programación

Estas son las reglas que seguimos en GameVault, organizadas por capa. Si un push las rompe, se devuelve o se revierte — no es personal, es para que el proyecto no se vuelva un caos entre los tres escribiendo al mismo tiempo.


---

## Rutas

Toda ruta va a un método de un controlador, nunca a una función anónima con lógica adentro. Le ponemos nombre siempre (`->name(...)`) y en las vistas usamos ese nombre con `route()`, jamás escribimos la URL a mano. Cuando el recurso tiene el CRUD completo usamos `Route::resource()` en vez de siete rutas sueltas. Y cualquier ruta que modifique algo va protegida: `auth` para clientes, `auth` + `admin` para todo lo de `/admin`. Nada de borrar con `GET`.

## Controladores

Un controlador no imprime nada ni tiene `dd()` olvidado — retorna una vista o un redirect, punto. Tampoco escribe HTML ni SQL crudo; eso es trabajo de Blade y de Eloquent respectivamente. Todo lo que llega del usuario se valida antes de tocar la base de datos, y guardamos el array validado, no `$request->all()`.

Los métodos se llaman como espera Laravel — `index`, `store`, `update`, etc. — nada de inventar `guardarCosa()`. Después de crear, editar o borrar algo siempre redirigimos (para evitar el reenvío del formulario si alguien refresca), y esa redirección lleva un mensaje flash traducido.

Si una acción toca algo que pertenece a un usuario específico (como borrar su propia reseña), revisamos que sea el dueño antes de dejarlo — que la ruta esté protegida por `auth` no es suficiente, cualquier cliente logueado podría intentar borrar la reseña de otro si no lo comprobamos.

Los controladores de admin viven aparte, en su propio namespace, aunque manejen el mismo modelo que uno público.

## Modelos

Todo modelo declara su `$fillable` (nunca `$guarded = []`). Cada relación del diagrama de clases se implementa en los dos lados — si `Categoria` tiene `videojuegos()`, `VideoJuego` tiene `categoria()` — y como nuestras columnas están en español, casi siempre hay que decirle explícitamente a Eloquent cuál es la llave foránea.

La lógica que le pertenece al dato va en el modelo, no en el controlador ni en la vista. El promedio de calificación de un videojuego, por ejemplo, es un método del modelo, no algo que se calcula en la vista con un `@php`.

## Vistas

Todo es Blade, todo extiende un layout (`layouts.app` para lo público, `layouts.admin` para el panel) — ninguna vista arranca con `<!DOCTYPE html>` propio. Las vistas de admin y las públicas no se comparten entre sí aunque muestren el mismo dato.

Nunca abrimos y cerramos `<?php ?>` dentro de una vista, y nunca hacemos consultas a la base de datos ahí — esos datos los pasa el controlador. Usamos `{{ }}` para mostrar cualquier cosa que venga del usuario (nunca `{!! !!}`, que no escapa el HTML y abre la puerta a XSS). Todo formulario que no sea GET lleva `@csrf`, y los de borrar piden confirmación.

Si vas a repetir un formulario en `create` y en `edit`, sácalo a un partial (`_form.blade.php`) en vez de copiarlo y pegarlo dos veces — eso ya nos ahorró bugs cuando cambiamos un campo y se nos olvidaba actualizarlo en el otro archivo.

Ah, y nada de texto escrito directo en la vista: todo pasa por `__('messages.algo')`, para que funcione en los dos idiomas.

## Migraciones

Cualquier cambio de esquema es una migración nueva — no se edita una que ya esté en `main`, y no se toca la base de datos a mano con SQL. Las llaves foráneas llevan su `onDelete()` explícito, y las reglas de integridad importantes (como que un cliente no pueda guardar dos veces el mismo juego en su wishlist) van en el esquema como `unique()`, no solo validadas en el controlador.

## Idiomas

Cada clave nueva se agrega en español e inglés en el mismo commit. Una clave que solo existe en un idioma rompe la otra versión de la app apenas alguien la cambie de idioma.

## Git

Nadie hace push directo a `main` — cada quien trabaja en su rama. Los mensajes de commit llevan un prefijo (`feat:`, `fix:`, `docs:`) y describen una sola cosa. Antes de subir, correr Pint y probar que la app levanta. Y ojo con los archivos compartidos (rutas, layouts, idiomas): si tu tarea necesita tocarlos, hazlo lo más chico posible y avísalo en el pull request, para que no choque con lo que está haciendo otro.

---

**De fondo:** si algo se repite dos veces, sácalo a una función o un partial (DRY). Y entre dos formas de resolver algo que funcionan igual, preferimos la que sea más fácil de cambiar después — por eso los textos están en `lang/` y no incrustados, y por eso usamos `route()` en vez de escribir URLs a mano.
