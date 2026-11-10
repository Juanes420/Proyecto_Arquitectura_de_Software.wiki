<img src="logo-gamevault.svg" alt="GameVault" width="280">

GameVault es una tienda virtual de videojuegos, DLC y tarjetas de regalo, hecha en Laravel 12. Tiene dos partes separadas:

- **Tienda pública.** El cliente explora el catálogo, filtra, lee y escribe reseñas, guarda juegos en su lista de deseos y compra con un carrito.
- **Panel de administración.** Ahí se gestionan los datos del negocio mediante CRUDs.

Proyecto del curso **Arquitectura de Software**, Universidad EAFIT.

**Aplicación desplegada:** https://proyecto-arquitectura-de-software.onrender.com

---

## Integrantes

| Integrante | Rol | Responsabilidades |
|---|---|---|
| Juan José Acevedo Otálvaro | Arquitecto | Esqueleto del proyecto, migraciones, modelos, autenticación, CRUD de videojuegos, catálogo público, reseñas, layouts, idiomas, carrito y despliegue |
| Juan Esteban Peña Rojas | Desarrollador | CRUD de categorías, requisitos mínimos de PC, lista de deseos |
| Juan David Bedoya Cantor | Desarrollador | CRUD de tarjetas de regalo, pedidos y detalle de pedido |

---

## Páginas de la wiki

| Página | Contenido |
|---|---|
| [Entregable](Entregable) | Logo, modelo verbal, diagrama de clases y diagrama de arquitectura MVC. |
| [Guía de estilo de programación](Guia-de-estilo-de-programacion) | Cómo se formatea el código y cómo usar Laravel Pint. |
| [Reglas de programación](Reglas-de-programacion) | Reglas obligatorias por capa: rutas, controladores, modelos, vistas, migraciones, idiomas y Git. |
| [Funcionalidades interesantes](Funcionalidades-interesantes) | Las funcionalidades que van más allá del CRUD y el archivo y la línea donde están. |
| [Pantallazos](Pantallazos) | Capturas de las secciones principales de la aplicación. |

---

## Credenciales de prueba

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | `admin@gamevault.com` | `password` |
| Cliente | Usuarios generados por `DatabaseSeeder` | `password` |
