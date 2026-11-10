# Entregable 1: Arquitectura

## 1. Logo del equipo

<img src="logo-gamevault.svg" alt="GameVault" width="360">

**Nombre del equipo:** GameVault

**Concepto:** una bóveda (vault) de videojuegos. El símbolo es un monograma GV: la curva de la G baja a un vértice y sube como una V, y la barra horizontal es el cerrojo de la bóveda. Acompaña al nombre escrito en Geist, la misma tipografía de la aplicación.

---

## 2. Modelo verbal definitivo

### ¿En qué consiste el proyecto?

GameVault es una tienda virtual de videojuegos. Los clientes entran al catálogo, buscan y filtran juegos por nombre, categoría, plataforma y rango de precio, consultan la ficha de cada juego (descripción, precio, stock, DLCs disponibles y requisitos mínimos de PC), leen y escriben reseñas con calificación de 1 a 5 estrellas, guardan juegos en una lista de deseos y compran videojuegos, DLC y tarjetas de regalo con un carrito.

Del otro lado, un administrador gestiona desde un panel independiente el inventario de videojuegos, las categorías, las fichas de requisitos de PC y las tarjetas de regalo.

### Alcance

Dentro del alcance:

- Registro e inicio de sesión con dos roles: `admin` y `cliente`.
- Catálogo público con búsqueda por título y filtros combinables (categoría, plataforma, precio mínimo y máximo).
- Ficha de detalle del videojuego con DLCs, requisitos mínimos de PC, promedio de calificación y reseñas.
- Reseñas: un cliente autenticado puede escribir una única reseña por videojuego, editarla y eliminarla.
- Lista de deseos por cliente (agregar / quitar / consultar).
- Carrito de compras: agregar, comprar de una, cambiar cantidades y confirmar el pedido.
- Pedidos con su detalle, descontando stock al confirmar y devolviéndolo al cancelar.
- Panel de administración en admin con CRUDs de Videojuegos, Categorías, Tarjetas y Requisitos Mínimos PC.
- Interfaz en español e inglés mediante los archivos de `resources/lang/*`.

**Fuera del alcance:**

- Pasarela de pago real: el pago se simula al confirmar el pedido; no se conecta con ninguna entidad financiera.
- Descarga o entrega digital de los juegos.
- Sistema de devoluciones o reembolsos.
- Aplicación móvil nativa.

### Actores involucrados

| Actor | Descripción | Qué puede hacer |
|---|---|---|
| **Visitante** | Usuario no autenticado | Ver el catálogo, buscar y filtrar, consultar fichas de juegos y leer reseñas. Registrarse. |
| **Cliente** | Usuario autenticado con rol `cliente` | Todo lo del visitante, más: escribir/editar/eliminar su reseña, administrar su lista de deseos, usar el carrito y realizar pedidos. |
| **Administrador** | Usuario autenticado con rol `admin` | Acceder a `/admin/*` y ejecutar los CRUDs de videojuegos, categorías, requisitos de PC y tarjetas. Ver las estadísticas del dashboard. |

### Beneficio de la propuesta

Para el cliente, GameVault reúne en un solo lugar la información que normalmente está dispersa: si su PC corre el juego, qué opinan otros compradores, qué DLCs existen y cuánto cuesta todo. La lista de deseos le permite hacer seguimiento a los juegos que le interesan sin comprarlos de inmediato.

Para el negocio, el panel de administración centraliza el inventario y permite mantener el catálogo actualizado sin tocar la base de datos, mientras que las reseñas y la lista de deseos generan información de demanda: qué juegos se desean pero no se compran, y cuáles reciben mejor calificación.

---

## 3. Diagrama de clases

Diagrama del dominio del negocio (solo modelos, sin controladores ni clases auxiliares).

```mermaid
classDiagram
    class User {
        +int id
        +string nombre
        +string email
        +string password
        +string role
        +isAdmin()
        +isCliente()
    }

    class Categoria {
        +int id
        +string nombre
        +string descripcion
    }

    class VideoJuego {
        +int id
        +string titulo
        +string plataforma
        +decimal precio
        +int stock
        +string descripcion
        +string imagen
        +getPromedioCalificacion()
    }

    class Dlc {
        +int id
        +string nombre
        +string descripcion
        +decimal precio
        +string imagen
        +date fecha_lanzamiento
    }

    class RequisitosMinimosPc {
        +int id
        +string sistema_operativo
        +string procesador
        +string memoria_ram
        +string tarjeta_grafica
        +string almacenamiento
        +string directx
    }

    class Resena {
        +int id
        +int calificacion
        +string comentario
    }

    class Wishlist {
        +int id
        +datetime fecha_agregado
    }

    class Tarjeta {
        +int id
        +string nombre
        +string plataforma
        +decimal precio
        +int stock
        +string descripcion
        +string imagen
    }

    class Pedido {
        +int id
        +datetime fecha
        +decimal total
        +string estado
    }

    class DetallePedido {
        +int id
        +int cantidad
        +decimal precio_unit
    }

    Categoria "1" --> "0..*" VideoJuego : clasifica
    VideoJuego "1" --> "0..*" Dlc : ofrece
    VideoJuego "1" --> "0..1" RequisitosMinimosPc : exige
    User "1" --> "0..*" Resena : escribe
    VideoJuego "1" --> "0..*" Resena : recibe
    User "1" --> "0..*" Wishlist : desea
    VideoJuego "1" --> "0..*" Wishlist : es deseado
    User "1" --> "0..*" Pedido : realiza
    Pedido "1" --> "1..*" DetallePedido : contiene
    VideoJuego "1" --> "0..*" DetallePedido : aparece en
    Tarjeta "1" --> "0..*" DetallePedido : aparece en
    Dlc "1" --> "0..*" DetallePedido : aparece en
```

---

## 4. Diagrama de arquitectura MVC

```mermaid
flowchart TB
    subgraph CLIENTE["Cliente (navegador)"]
        NAV["HTML + Tailwind CSS<br/>Formularios y enlaces"]
    end

    subgraph SERVIDOR["Servidor: Laravel 12 en Render (Docker)"]
        ROUTER["routes/web.php<br/>Enrutador + Middleware<br/>(auth, admin, guest)"]

        subgraph CONTROLLER["CONTROLADOR"]
            CPUB["Controllers públicos<br/>VideoJuegoController<br/>ResenaController<br/>WishlistController<br/>PedidoController"]
            CADM["Controllers admin<br/>Admin\\VideoJuegoController<br/>Admin\\CategoriaController<br/>Admin\\RequisitosMinimosPcController<br/>Admin\\TarjetaController"]
        end

        subgraph VIEW["VISTA"]
            VPUB["Blade público<br/>layouts.app<br/>videojuegos.*, wishlist.*"]
            VADM["Blade admin<br/>layouts.admin<br/>admin.videojuegos.*, admin.categorias.*"]
            LANG["resources/lang/{es,en}<br/>Textos traducidos"]
        end

        subgraph MODEL["MODELO"]
            ELOQ["Modelos Eloquent<br/>User, VideoJuego, Categoria,<br/>Dlc, RequisitosMinimosPc, Resena,<br/>Wishlist, Tarjeta, Pedido, DetallePedido"]
            MIG["Migrations + Factories + Seeders"]
        end
    end

    DB[("MySQL (TiDB Cloud)<br/>gamevault")]

    NAV -->|"HTTP request<br/>GET / POST / PUT / DELETE"| ROUTER
    ROUTER --> CPUB
    ROUTER --> CADM
    CPUB <-->|"consulta y persiste"| ELOQ
    CADM <-->|"consulta y persiste"| ELOQ
    ELOQ <-->|"SQL"| DB
    MIG -.->|"define el esquema"| DB
    CPUB -->|"pasa datos con compact()"| VPUB
    CADM -->|"pasa datos con compact()"| VADM
    LANG -.->|"__('messages.*')"| VPUB
    LANG -.->|"__('messages.*')"| VADM
    VPUB -->|"HTML renderizado"| NAV
    VADM -->|"HTML renderizado"| NAV
```

### Cómo se separan las capas

- **Modelo:** las clases de `app/Models`. Contienen los `$fillable`, los casts, las relaciones Eloquent y los accessors de negocio (por ejemplo el promedio de calificación). Son el único punto que habla con MySQL.
- **Vista:** las plantillas Blade de `resources/views`. Las vistas públicas extienden `layouts.app` y las de administración extienden `layouts.admin`; nunca se comparten entre secciones. Todo el texto visible sale de `resources/lang`.
- **Controlador:** las clases de `app/Http/Controllers`. Reciben el `Request`, validan, invocan al modelo y devuelven una vista o un `redirect`. No contienen HTML ni SQL crudo.
- **Enrutador y middleware:** `routes/web.php` asocia cada URL a un método de controlador. `AdminMiddleware` protege todo el prefijo `/admin`, y el middleware `auth` protege las acciones de cliente (reseñas, wishlist, pedidos).
