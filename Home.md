# ParDrops 📦


## Contexto


El presente proyecto es una aplicación web de comercio electrónico. La aplicación está siendo desarrollada para facilitar la compra y venta de productos de manera rápida, sencilla y accesible.

La app permitirá acceder a una plataforma de comercio digital por la cual se podrá explorar productos, consultar su información, gestionar compras y confirmar pedidos con seguimiento de estado, con panel propio para vendedores y administración.

La versión desplegada está disponible en **https://pardrops.qd.je**, con el frontend en Cloudflare Pages, la API en Render, la base de datos en Neon PostgreSQL, los pagos con Wompi y el correo transaccional con Brevo.

## Grupo de trabajo


| **Miembro** | **Código** | **Rol** | **Tareas** |
|-------------|------------|---------|------------|
| Jorge Pardo | 2220241051 | Back-end developer | • Modelo de datos del catálogo: productos, imágenes, categorías, etiquetas y stock.<br>• API REST de productos: listado, detalle y administración del catálogo.<br>• Registro e inicio de sesión con autenticación JWT.<br>• Control de acceso por roles de cliente y administrador.<br>• Carga inicial del administrador y catálogo de ejemplo. |
| Iván Castillo | 2220241087 | Front-end developer | • Vistas de inicio, catálogo con búsqueda y filtros, y detalle de producto con galería.<br>• Carrito de compras con persistencia, control de cantidades y resumen de totales.<br>• Checkout para invitados y clientes registrados, con confirmación del pedido.<br>• Registro, inicio de sesión, perfil e historial de pedidos.<br>• Paneles de administración de productos y pedidos, con aviso de nuevas compras.<br>• Diseño responsive y componentes reutilizables de la interfaz. |
| Cristian Cardona | 2220231001 | Back-end developer | • Modelo y API de pedidos con cálculo de subtotal, IVA del 19 %, envío y comisión de la plataforma en pesos colombianos (COP).<br>• Historial de compras del cliente y consulta de todos los pedidos para administración.<br>• Flujo de estados del pedido y validación de los cambios permitidos.<br>• API de reseñas con validación de compra entregada y una reseña por cliente y producto.<br>• Cálculo de la valoración media y el número de reseñas del producto. |

*Tareas planificadas al inicio del proyecto y completadas durante el desarrollo.*
