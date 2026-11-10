# Guía de estilo de programación

En GameVault el formato del código no se discute en las revisiones: lo decide una herramienta. Usamos Laravel Pint, el formateador oficial de Laravel (viene incluido en `composer.json` como dependencia de desarrollo, no hay que instalar nada aparte).

La regla de fondo: si Pint reformatea tu archivo, tu archivo estaba mal. Si Pint no dice nada, no hay discusión de estilo posible en el pull request.

## Configuración del proyecto

El archivo `pint.json` va en la raíz del repositorio:

```json
{
    "preset": "laravel",
    "rules": {
        "declare_strict_types": false,
        "ordered_imports": {
            "sort_algorithm": "alpha"
        },
        "no_unused_imports": true,
        "concat_space": {
            "spacing": "one"
        },
        "not_operator_with_successor_space": true,
        "trailing_comma_in_multiline": {
            "elements": ["arrays", "arguments", "parameters"]
        }
    }
}
```

Qué garantiza cada regla:

| Regla | Efecto |
|---|---|
| `preset: laravel` | PSR-12 más las convenciones propias de Laravel: 4 espacios de indentación, llaves de clase y método en línea nueva, `<?php` sin cierre `?>`. |
| `ordered_imports` | Los `use` quedan en orden alfabético. Evita conflictos de merge cuando dos personas agregan imports al mismo archivo. |
| `no_unused_imports` | Elimina `use` que quedaron de código borrado. |
| `concat_space` | `'texto ' . $variable` con espacios a ambos lados del punto. |
| `not_operator_with_successor_space` | `if (! $wishlist)` en vez de `if (!$wishlist)`. |
| `trailing_comma_in_multiline` | Coma final en arrays multilínea: el diff de agregar un elemento es de una sola línea. |

---

## Convenciones que Pint **no** puede verificar

Estas son responsabilidad de quien escribe el código y se revisan en el pull request.

### Nombres

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clase de modelo | `StudlyCase`, **singular** | `VideoJuego`, `RequisitosMinimosPc` |
| Tabla | `snake_case`, **plural** | `videojuegos`, `requisitos_minimos_pc` |
| Controlador | `StudlyCase` + sufijo `Controller` | `CategoriaController` |
| Método de controlador | `camelCase`, verbo REST | `index`, `store`, `destroy` |
| Columna | `snake_case` | `fecha_agregado`, `categoria_id` |
| Llave foránea | `<modelo_singular>_id` | `videojuego_id`, `usuario_id` |
| Variable Blade | `camelCase` o `snake_case` coherente con el modelo | `$videojuego`, `$categorias` |
| Nombre de ruta | `recurso.accion` en minúscula con punto | `admin.categorias.index`, `wishlist.store` |
| Vista Blade | `snake_case` o minúscula; partials con guion bajo | `index.blade.php`, `_form.blade.php` |
| Clave de idioma | `snake_case` descriptivo | `messages.wishlist_added` |

### Formato de las validaciones

Siempre en **array**, nunca en string con pipes:

```php
// Así sí
'nombre' => ['required', 'string', 'max:255', 'unique:categorias,nombre'],

// Así no
'nombre' => 'required|string|max:255|unique:categorias,nombre',
```

Es más legible cuando una regla contiene comas, y permite usar objetos de regla sin reescribir la línea.

