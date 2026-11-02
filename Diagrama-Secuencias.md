# Diagrama de Secuencia — ParDrops (Compra + Registro de vendedor)

Este diagrama representa dos flujos principales del proyecto:
1. Registro de un usuario como vendedor y publicación de productos.
2. Compra de esos productos por parte de un cliente dentro de la plataforma.

```mermaid
sequenceDiagram
    autonumber

    actor V as Usuario que quiere vender
    actor C as Cliente comprador
    participant F as Frontend Angular
    participant Auth as API Autenticación
    participant U as API Usuarios
    participant P as API Productos
    participant CA as API Carrito
    participant PE as API Pedidos
    participant DB as Base de Datos PostgreSQL (Neon)

    Note over V,DB: FLUJO 1 - REGISTRO COMO VENDEDOR

    V->>F: Ingresa a la opción "Registrarse"
    F-->>V: Muestra formulario de registro
    V->>F: Envía datos personales
    F->>Auth: POST /auth/register
    Auth->>DB: Guardar usuario nuevo
    DB-->>Auth: Usuario creado
    Auth-->>F: Registro exitoso
    F-->>V: Muestra confirmación de cuenta

    V->>F: Solicita registrarse como vendedor
    F-->>V: Muestra formulario de vendedor
    V->>F: Envía información adicional\n(nombre de tienda, contacto, descripción)
    F->>U: PUT /usuarios/{id}/convertir-vendedor
    U->>DB: Actualizar rol a VENDEDOR
    DB-->>U: Rol actualizado
    U-->>F: Confirmación
    F-->>V: Acceso al panel de vendedor

    Note over V,DB: FLUJO 2 - PUBLICACIÓN DE PRODUCTOS

    V->>F: Selecciona "Publicar producto"
    F-->>V: Muestra formulario de producto
    V->>F: Ingresa nombre, descripción,\nprecio, stock e imagen
    F->>P: POST /productos
    P->>DB: Guardar producto asociado al vendedor
    DB-->>P: Producto registrado
    P-->>F: Confirmación con ID del producto
    F-->>V: Producto publicado correctamente

    Note over C,DB: FLUJO 3 - COMPRA DE PRODUCTOS EN LA TIENDA

    C->>F: Ingresa al catálogo
    F->>P: GET /productos
    P->>DB: Consultar productos disponibles
    DB-->>P: Lista de productos
    P-->>F: Catálogo
    F-->>C: Muestra productos publicados

    C->>F: Abre detalle del producto
    F->>P: GET /productos/{id}
    P->>DB: Consultar producto
    DB-->>P: Datos del producto
    P-->>F: Detalle del producto
    F-->>C: Muestra precio, descripción y stock

    C->>F: Agrega producto al carrito
    F->>CA: POST /carrito/agregar
    CA->>DB: Guardar o actualizar ítem del carrito
    DB-->>CA: Carrito actualizado
    CA-->>F: Confirmación
    F-->>C: Muestra carrito actualizado

    C->>F: Selecciona finalizar compra
    F-->>C: Solicita datos de envío
    C->>F: Ingresa datos y confirma compra
    F->>PE: POST /pedidos

    PE->>DB: Consultar carrito y productos
    DB-->>PE: Datos del carrito y stock actual

    alt Stock disponible
        PE->>DB: Crear pedido
        PE->>DB: Guardar detalle del pedido
        PE->>DB: Descontar stock del producto
        DB-->>PE: Pedido registrado
        PE-->>F: Compra confirmada
        F-->>C: Muestra número de pedido y confirmación
    else Stock insuficiente
        PE-->>F: Error de disponibilidad
        F-->>C: Solicita modificar el carrito
    end

    Note over C,DB: FLUJO 4 - RESULTADO PARA EL VENDEDOR

    PE->>DB: Asociar venta al producto del vendedor
    DB-->>PE: Venta registrada
    PE-->>F: Actualización disponible
    F-->>V: El vendedor puede ver su producto vendido\nen el panel o historial de ventas
```