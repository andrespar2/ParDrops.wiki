
# Diagrama User Flow — ParDrops

Este diagrama muestra el recorrido de un usuario dentro de ParDrops, desde que ingresa a la plataforma hasta que realiza una compra y consulta sus pedidos.

```mermaid
flowchart TD
    A([Inicio]) --> B["Página principal"]
    B --> C["Catálogo de productos"]
    C --> D["Ver detalle del producto"]

    D --> E{"¿Agregar al carrito?"}
    E -->|No| C
    E -->|Sí| F["Agregar producto al carrito"]

    F --> G["Ver carrito de compras"]
    G --> H{"¿Qué desea hacer?"}

    H -->|Seguir comprando| C
    H -->|Modificar carrito| I["Actualizar cantidades o eliminar productos"]
    I --> G
    H -->|Finalizar compra| J{"¿Tiene sesión iniciada?"}

    J -->|Sí| K["Datos de envío"]
    J -->|No| L{"¿Cómo desea continuar?"}

    L -->|Iniciar sesión| M["Ingresar credenciales"]
    M --> N{"¿Credenciales válidas?"}
    N -->|No| M
    N -->|Sí| K

    L -->|Registrarse| O["Crear cuenta"]
    O --> P["Iniciar sesión"]
    P --> K

    L -->|Comprar como invitado| K

    K --> Q["Revisar resumen del pedido"]
    Q --> R{"¿Confirmar pedido?"}

    R -->|No| G
    R -->|Sí| S["Registrar pedido"]

    S --> T["Mostrar confirmación"]
    T --> U{"¿Usuario autenticado?"}

    U -->|Sí| V["Consultar historial de pedidos"]
    U -->|No| W([Fin de compra])

    V --> X{"¿Pedido entregado?"}
    X -->|No| Y["Consultar estado del pedido"]
    Y --> Z([Fin])
    X -->|Sí| AA["Calificar y reseñar producto"]
    AA --> Z

    style A fill:#d5f5e3,stroke:#239b56
    style Z fill:#d5f5e3,stroke:#239b56
    style W fill:#d5f5e3,stroke:#239b56
    style G fill:#d6eaf8,stroke:#2874a6
    style S fill:#d6eaf8,stroke:#2874a6
    style E fill:#fcf3cf,stroke:#b7950b
    style J fill:#fcf3cf,stroke:#b7950b
    style L fill:#fcf3cf,stroke:#b7950b
    style R fill:#fcf3cf,stroke:#b7950b
```
