# 🎮 GameVault

GameVault es una tienda virtual de videojuegos desarrollada en Laravel 12 + MySQL. La aplicación tiene dos secciones claramente separadas: un catálogo público donde el cliente explora, filtra, reseña y guarda videojuegos en su lista de deseos, y un panel de administración donde se gestionan los datos del negocio mediante CRUDs.

Proyecto del curso **Arquitectura de Software** — Universidad EAFIT.

---

## Integrantes

| Integrante | Rol | Responsabilidades |
|---|---|---|
| Juan José Acevedo Otálvaro | Arquitecto | Skeleton del proyecto, migraciones, modelos, autenticación, CRUD de VideoJuegos, catálogo público, reseñas, layouts, i18n |
| Juanes Peña | Desarrollador | CRUD de Categorías, gestión de Requisitos Mínimos PC, Lista de deseos (Wishlist) |
| Juan David Bedoya | Desarrollador | CRUD de Tarjetas, Pedidos y Detalle de Pedido |

---

## Páginas del wiki

- **[Entregable](Entregable)** — logo del equipo, modelo verbal, diagrama de clases y diagrama de arquitectura MVC.
- **[Guía de estilo de programación](Guia-de-estilo-de-programacion)** — cómo se formatea el código y cómo usar Laravel Pint.
- **[Reglas de programación](Reglas-de-programacion)** — reglas obligatorias por capa (rutas, controladores, modelos, vistas, migraciones, idiomas, Git).
- **[Funcionalidades interesantes](Funcionalidades-interesantes)** — las 4 funcionalidades no-CRUD y el archivo y línea exactos donde están implementadas.
- **[Pantallazos](Pantallazos)** — capturas de las secciones principales de la aplicación.


## Credenciales de prueba

| Rol | Email | Contraseña |
|---|---|---|
| Administrador | `admin@gamevault.com` | `password` |
| Cliente | ver usuarios generados por `DatabaseSeeder` | `password` |
