# 1. Lenguajes de Programación

- **HTML5**
  - **Descripción:** Se usa en las plantillas de los componentes de Angular para estructurar las vistas de inicio, catálogo, detalle de producto, carrito, checkout, cuenta y administración.
  - **Justificación:** Es el lenguaje base de la interfaz y permite una estructura clara, accesible y compatible con los navegadores.

- **CSS3 / SCSS**
  - **Descripción:** Se usa SCSS para los estilos globales y de cada componente: colores, tipografía, distribución, botones, tarjetas, formularios y diseño adaptable a diferentes dispositivos.
  - **Justificación:** Permite mantener una interfaz moderna y organizada con estilos reutilizables, sin depender de un framework CSS externo.

- **TypeScript**
  - **Descripción:** Lenguaje principal del frontend. Se usa en componentes, servicios, modelos, guards, interceptores y pruebas de Angular.
  - **Justificación:** El tipado estático ayuda a detectar errores antes de ejecutar la aplicación y facilita el mantenimiento del código.

- **Java 25**
  - **Descripción:** Lenguaje del backend. Se usa en controladores, servicios, entidades, repositorios, configuración de seguridad y pruebas.
  - **Justificación:** Es el lenguaje de Spring Boot y ofrece robustez, tipado y un ecosistema maduro para construir la API REST.

- **SQL**
  - **Descripción:** Se usa para consultar y ajustar el esquema de la base de datos, tanto en PostgreSQL 18 (Neon, producción) como en H2 (desarrollo local), incluida la revisión de datos y la migración entre ambos motores.
  - **Justificación:** Permite corregir cambios de esquema que la actualización automática de JPA no cubre y verificar la integridad de los datos migrados.

---

# 2. Frameworks y Librerías

- **Angular 22**
  - **Descripción:** Framework del frontend. Se usan componentes standalone, signals, rutas, formularios reactivos, HttpClient, guards e interceptores para construir la tienda.
  - **Justificación:** Organiza la interfaz en componentes reutilizables y cubre las necesidades de navegación, formularios, estado y comunicación con la API.

- **Angular Router + renderizado en cliente**
  - **Descripción:** Todas las rutas se renderizan en el navegador (SPA) y el router resuelve la navegación. El repositorio conserva la configuración SSR con Express como build alternativo, pero no se usa en producción: el frontend se publica como sitio estático en Cloudflare Pages.
  - **Justificación:** La aplicación depende de una API externa y de la sesión guardada en el navegador, así que el renderizado en cliente evita inconsistencias de hidratación y simplifica el despliegue.

- **RxJS**
  - **Descripción:** Se usa para gestionar peticiones HTTP y flujos de datos en los servicios de Angular.
  - **Justificación:** Es la base reactiva de Angular y facilita la composición de operaciones asíncronas.

- **Spring Boot 4**
  - **Descripción:** Framework del backend. Se usa para exponer la API REST y configurar seguridad, persistencia, validación y el servidor embebido.
  - **Justificación:** Reduce la configuración necesaria y permite concentrar el desarrollo en la lógica de la tienda.

- **Spring Security**
  - **Descripción:** Se usa para autenticar con JWT, cifrar contraseñas y restringir el acceso según el rol de cliente, vendedor o administrador.
  - **Justificación:** Protege las rutas y operaciones sensibles de la plataforma.

- **Spring Data JPA + Hibernate**
  - **Descripción:** Se usan para mapear las entidades y acceder a la base de datos mediante repositorios: PostgreSQL 18 en producción y H2 en desarrollo local.
  - **Justificación:** Simplifican las consultas y mantienen el modelo de datos alineado con las entidades del dominio.

- **PostgreSQL JDBC Driver**
  - **Descripción:** Driver que conecta el backend con Neon PostgreSQL en producción, con TLS obligatorio (`sslmode=require`).
  - **Justificación:** Es el conector oficial de PostgreSQL para Java y el que usa HikariCP en el perfil `prod`.

- **JJWT**
  - **Descripción:** Librería usada para crear, firmar y validar los tokens JWT de las sesiones.
  - **Justificación:** Permite implementar autenticación sin estado de forma estándar y segura.

- **Lombok**
  - **Descripción:** Se usa para generar automáticamente getters, setters y otros métodos de las entidades y DTO.
  - **Justificación:** Reduce el código repetitivo y mantiene las clases más legibles.

- **Jakarta Bean Validation**
  - **Descripción:** Se usa para validar los datos de entrada de la API, como correos, contraseñas, precios, stock y reseñas.
  - **Justificación:** Evita datos inválidos y centraliza las reglas de validación.

- **JUnit 5 + Mockito**
  - **Descripción:** Se usan para las pruebas unitarias y de integración del backend: pedidos, reseñas, transiciones de estado, checkout con Wompi, webhook, saldos y correos.
  - **Justificación:** Permiten comprobar la lógica del negocio sin depender de la base de datos ni de servicios externos reales.

- **Vitest + jsdom**
  - **Descripción:** Se usan para las pruebas unitarias del frontend en un entorno de navegador simulado.
  - **Justificación:** Permiten validar servicios, modelos y componentes sin abrir un navegador real.

- **Playwright**
  - **Descripción:** Se usa para verificar la interfaz en un navegador real: checkout, widget de Wompi, pantallas de compra realizada, pendiente y rechazada, además de capturas de evidencia.
  - **Justificación:** Permite comprobar el flujo completo tal como lo ve el comprador y detectar problemas de integración que las pruebas unitarias no cubren.

- **Prettier**
  - **Descripción:** Se usa para mantener un formato uniforme en los archivos TypeScript, HTML y SCSS.
  - **Justificación:** Facilita la lectura del código y evita diferencias de estilo entre los integrantes del equipo.

- **Spring Boot DevTools**
  - **Descripción:** Reinicia automáticamente el backend cuando cambia el código durante el desarrollo.
  - **Justificación:** Acelera las pruebas locales sin reiniciar el servidor manualmente.

---

# 3. Plataforma y Backend

- **JDK 25**
  - **Descripción:** Entorno de ejecución y compilación del backend. Se puede usar el JDK portátil incluido en `.tools/jdk25` o el instalado en el sistema.
  - **Justificación:** Spring Boot 4 y el código del backend requieren Java 25.

- **Node.js 22+**
  - **Descripción:** Entorno necesario para ejecutar Angular, instalar dependencias y compilar el frontend. En local se usa Node.js 24 y en el pipeline Node.js 22.
  - **Justificación:** Angular CLI y npm funcionan sobre Node.js.

- **npm 11**
  - **Descripción:** Gestor de paquetes del frontend. Se usa para instalar dependencias y ejecutar los scripts de desarrollo, compilación y pruebas.
  - **Justificación:** Es el gestor configurado en el proyecto y el que mantiene el archivo `package-lock.json`.

- **Angular CLI**
  - **Descripción:** Herramienta de línea de comandos para crear, servir, compilar y probar la aplicación Angular.
  - **Justificación:** Automatiza las tareas del frontend y mantiene la configuración del proyecto.

- **Maven Wrapper**
  - **Descripción:** Se usa para compilar, probar y ejecutar el backend Spring Boot sin depender de una instalación global de Maven.
  - **Justificación:** Garantiza que todos usen la misma versión de Maven y simplifica el arranque.

- **H2 Database (desarrollo local)**
  - **Descripción:** Base de datos relacional en modo archivo que se usa solo en local, con una consola web para inspeccionar los datos. En producción no se utiliza.
  - **Justificación:** No requiere instalar un servidor de base de datos y conserva la información entre reinicios mientras se desarrolla.

- **PostgreSQL 18 en Neon (producción)**
  - **Descripción:** Base de datos gestionada del entorno de producción, en la rama `production` del proyecto de Neon, con TLS y copias de seguridad por historial de rama.
  - **Justificación:** Ofrece persistencia real, conexiones concurrentes y recuperación ante fallos, algo que un archivo local no puede garantizar.

- **Tomcat embebido**
  - **Descripción:** Servidor HTTP incluido en Spring Boot que ejecuta la API. Escucha en el puerto 8080 en local y en el puerto que asigna Render mediante la variable `PORT` (10000 en producción).
  - **Justificación:** Permite arrancar el backend como una aplicación autónoma y adaptarse al puerto que exige la plataforma.

- **Spring Boot Actuator**
  - **Descripción:** Expone `/actuator/health` y `/actuator/info`, usados por Render para comprobar que el servicio está vivo antes y después de cada despliegue.
  - **Justificación:** Permite que la plataforma reinicie o descarte una instancia que no arranca correctamente.

- **Docker**
  - **Descripción:** La imagen del backend se construye con un Dockerfile multi-stage (Maven 3.9 + Eclipse Temurin 25) que ejecuta la aplicación con un usuario sin privilegios.
  - **Justificación:** Garantiza que producción use exactamente el JDK y las dependencias previstas, sin depender del entorno de la plataforma.

- **Render**
  - **Descripción:** Plataforma que ejecuta el backend en un servicio web Docker con el plan gratuito y un health check sobre `/actuator/health`. El despliegue de producción se solicita desde GitHub Actions mediante la API de Render; la autodeploy del panel está desactivada.
  - **Justificación:** Despliega el contenedor desde el repositorio y ofrece HTTPS y dominio público sin configuración adicional.

- **Cloudflare Pages**
  - **Descripción:** Aloja el frontend Angular compilado como sitio estático en el proyecto `pardrops`, con CDN, HTTPS automático, rutas SPA y el dominio personalizado `https://pardrops.qd.je`.
  - **Justificación:** Es gratuito, no exige servidor para una SPA y sirve los assets desde la red de Cloudflare.

- **Wompi (pasarela de pagos)**
  - **Descripción:** Pasarela de pagos colombiana usada con Widget Checkout. El backend calcula la firma de integridad, crea el pedido pendiente, consulta la transacción con la llave privada y recibe los eventos `transaction.updated` en un webhook con validación SHA-256. Tiene ambientes separados de Sandbox y Producción.
  - **Justificación:** Permite cobrar con tarjeta, Nequi, PSE y otros medios de forma segura, sin almacenar datos de tarjeta y con confirmación verificada en el servidor.

- **Brevo (correo transaccional)**
  - **Descripción:** Servicio de correo usado para enviar las confirmaciones de compra al comprador, a cada vendedor y a los administradores. Se usa la API HTTPS de Brevo y el remitente verificado `no-reply@pardrops.qd.je`.
  - **Justificación:** Ofrece entrega fiable sin depender del SMTP bloqueado por la plataforma de despliegue y permite mantener plantillas y registros de envío.

- **Wrangler**
  - **Descripción:** CLI oficial de Cloudflare con la que el pipeline publica el build del frontend en el proyecto de Pages.
  - **Justificación:** Permite desplegar desde GitHub Actions sin depender de integraciones manuales del panel.

- **Neon CLI (`neonctl`)**
  - **Descripción:** Se usa para consultar proyectos, ramas y cadenas de conexión de Neon desde la terminal.
  - **Justificación:** Facilita comprobar el estado de la base de datos y obtener credenciales de conexión sin entrar al panel.

- **GitHub Actions**
  - **Descripción:** Ejecuta CI (compilación y pruebas de backend y frontend) y el despliegue a Render y Cloudflare Pages en cada push a `main`. El backend se publica con la API de Render y el frontend con Wrangler.
  - **Justificación:** Evita publicar versiones rotas y estandariza los despliegues.

- **Git + GitHub**
  - **Descripción:** Se usan para el control de versiones, la colaboración, la gestión de Issues y Projects y la publicación del repositorio y la wiki.
  - **Justificación:** Facilitan el seguimiento de cambios y el trabajo conjunto.

- **Visual Studio Code**
  - **Descripción:** Editor utilizado para desarrollar el backend y el frontend, con extensiones para Java, Angular y TypeScript.
  - **Justificación:** Es ligero, multiplataforma y cuenta con herramientas para ambos stacks.

- **PowerShell + dev.ps1**
  - **Descripción:** Script de arranque que resuelve el JDK, instala las dependencias del frontend y abre backend y frontend en ventanas separadas.
  - **Justificación:** Permite poner el proyecto en marcha en Windows con un solo comando.
