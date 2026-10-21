
# Diagrama Entidad–Relación — ParDrops

Este diagrama representa el modelo de datos propuesto para ParDrops, incluyendo usuarios, carritos de compras, productos, pedidos y reseñas.

```mermaid
erDiagram
    USUARIO ||--o| CARRITO : posee
    CARRITO ||--o{ ITEM_CARRITO : contiene
    PRODUCTO ||--o{ ITEM_CARRITO : aparece_en

    USUARIO o|--o{ PEDIDO : realiza
    CARRITO o|--o| PEDIDO : genera
    PEDIDO ||--|{ DETALLE_PEDIDO : contiene
    PRODUCTO ||--o{ DETALLE_PEDIDO : aparece_en

    USUARIO ||--o{ RESENA : escribe
    PRODUCTO ||--o{ RESENA : recibe

    USUARIO {
        bigint id PK
        string nombre
        string email UK
        string password_hash
        string rol
    }

    CARRITO {
        bigint id PK
        bigint usuario_id FK
        string session_token
        string estado
        datetime fecha_creacion
        datetime ultima_actualizacion
    }

    ITEM_CARRITO {
        bigint id PK
        bigint carrito_id FK
        bigint producto_id FK
        int cantidad
        decimal precio_referencial
    }

    PRODUCTO {
        bigint id PK
        string nombre
        string slug UK
        decimal precio
        string descripcion
        string imagen_url
        int stock
    }

    PEDIDO {
        bigint id PK
        bigint usuario_id FK
        bigint carrito_id FK
        string nombre_contacto
        string email_contacto
        string direccion_envio
        decimal total
        string estado
        datetime fecha
    }

    DETALLE_PEDIDO {
        bigint id PK
        bigint pedido_id FK
        bigint producto_id FK
        int cantidad
        decimal precio_unitario
    }

    RESENA {
        bigint id PK
        bigint usuario_id FK
        bigint producto_id FK
        int calificacion
        string comentario
        datetime fecha
    }
```
