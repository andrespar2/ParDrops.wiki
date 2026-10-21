# Diagrama de Clases — ParDrops

Este diagrama representa las clases principales del sistema ParDrops y la funcionalidad propuesta para que los usuarios puedan registrarse como vendedores, publicar productos y recibir ventas.

```mermaid
classDiagram
    direction TB

    class Usuario {
        +Long id
        +String nombre
        +String email
        -String passwordHash
        +String rol
        +registrarse()
        +iniciarSesion()
        +solicitarRolVendedor()
        +consultarPedidos()
    }

    class Vendedor {
        +Long id
        +String telefono
        +String estado
        +Date fechaRegistro
        +registrarseComoVendedor()
        +publicarProducto()
        +editarProducto()
        +consultarVentas()
    }

    class Tienda {
        +Long id
        +String nombre
        +String descripcion
        +String contacto
        +actualizarInformacion()
        +listarProductos()
    }

    class Producto {
        +Long id
        +String nombre
        +String descripcion
        +Decimal precio
        +int stock
        +String imagenUrl
        +String estado
        +actualizarInformacion()
        +actualizarStock()
        +verificarDisponibilidad()
    }

    class Carrito {
        +Long id
        +Date fechaCreacion
        +String estado
        +agregarProducto()
        +eliminarProducto()
        +calcularTotal()
        +vaciarCarrito()
    }

    class ItemCarrito {
        +Long id
        +int cantidad
        +Decimal precioReferencial
        +actualizarCantidad()
        +calcularSubtotal()
    }

    class Pedido {
        +Long id
        +Date fecha
        +String estado
        +Decimal total
        +String direccionEnvio
        +String emailContacto
        +crearPedido()
        +calcularTotal()
        +consultarEstado()
    }

    class DetallePedido {
        +Long id
        +int cantidad
        +Decimal precioUnitario
        +calcularSubtotal()
    }

    class Venta {
        +Long id
        +Date fecha
        +Decimal subtotal
        +String estado
        +consultarDetalle()
        +actualizarEstado()
    }

    class Resena {
        +Long id
        +int calificacion
        +String comentario
        +Date fecha
        +publicarResena()
    }

    Usuario "1" --> "0..1" Vendedor : obtiene perfil
    Vendedor "1" --> "0..1" Tienda : administra
    Tienda "1" --> "0..*" Producto : publica

    Usuario "0..1" --> "0..1" Carrito : utiliza
    Carrito "1" *-- "0..*" ItemCarrito : contiene
    ItemCarrito "0..*" --> "1" Producto : selecciona

    Usuario "0..1" <-- "0..*" Pedido : realiza
    Carrito "0..1" --> "0..1" Pedido : genera
    Pedido "1" *-- "1..*" DetallePedido : contiene
    DetallePedido "0..*" --> "1" Producto : corresponde

    Pedido "1" *-- "1..*" Venta : agrupa
    Venta "0..*" --> "1" Vendedor : pertenece

    Usuario "1" --> "0..*" Resena : escribe
    Producto "1" --> "0..*" Resena : recibe
```

## Funcionalidades principales

- Registro e inicio de sesión de usuarios.
- Registro de usuarios como vendedores.
- Creación y administración de tiendas.
- Publicación y edición de productos.
- Gestión del carrito de compras.
- Creación y consulta de pedidos.
- Registro de ventas asociadas a vendedores.
- Calificación y reseñas de productos.