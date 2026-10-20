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
  - **Descripción:** Se usa para consultar y ajustar el esquema de la base de datos H2, incluida la migración de los estados de los pedidos y la revisión de datos desde la consola.
  - **Justificación:** Permite corregir cambios de esquema que la actualización automática de JPA no cubre.

---

# 2. Frameworks y Librerías

- **Angular 22**
  - **Descripción:** Framework del frontend. Se usan componentes standalone, signals, rutas, formularios reactivos, HttpClient, guards e interceptores para construir la tienda.
  - **Justificación:** Organiza la interfaz en componentes reutilizables y cubre las necesidades de navegación, formularios, estado y comunicación con la API.

- **Angular SSR + Express.js**
  - **Descripción:** Angular SSR renderiza la aplicación en el servidor y Express sirve los archivos estáticos y atiende las solicitudes de renderizado.
  - **Justificación:** Mejora la carga inicial y permite ejecutar el frontend sobre Node.js.

- **RxJS**
  - **Descripción:** Se usa para gestionar peticiones HTTP y flujos de datos en los servicios de Angular.
  - **Justificación:** Es la base reactiva de Angular y facilita la composición de operaciones asíncronas.

- **Spring Boot 4**
  - **Descripción:** Framework del backend. Se usa para exponer la API REST y configurar seguridad, persistencia, validación y el servidor embebido.
  - **Justificación:** Reduce la configuración necesaria y permite concentrar el desarrollo en la lógica de la tienda.

- **Spring Security**
  - **Descripción:** Se usa para autenticar con JWT, cifrar contraseñas y restringir el acceso según el rol de cliente o administrador.
  - **Justificación:** Protege las rutas y operaciones sensibles de la plataforma.

- **Spring Data JPA + Hibernate**
  - **Descripción:** Se usan para mapear las entidades y acceder a la base de datos H2 mediante repositorios.
  - **Justificación:** Simplifican las consultas y mantienen el modelo de datos alineado con las entidades del dominio.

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
  - **Descripción:** Se usan para las pruebas unitarias del backend, incluyendo pedidos, reseñas y transiciones de estado.
  - **Justificación:** Permiten comprobar la lógica del negocio sin depender de la base de datos.

- **Vitest + jsdom**
  - **Descripción:** Se usan para las pruebas unitarias del frontend en un entorno de navegador simulado.
  - **Justificación:** Permiten validar servicios, modelos y componentes sin abrir un navegador real.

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

- **Node.js 20+**
  - **Descripción:** Entorno necesario para ejecutar Angular, instalar dependencias y servir el frontend con SSR.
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

- **H2 Database**
  - **Descripción:** Base de datos relacional en modo archivo que almacena usuarios, productos, pedidos y reseñas. Incluye una consola web para inspeccionar los datos.
  - **Justificación:** No requiere instalar un servidor de base de datos y conserva la información entre reinicios.

- **Tomcat embebido**
  - **Descripción:** Servidor HTTP incluido en Spring Boot que ejecuta la API en el puerto 8080.
  - **Justificación:** Permite arrancar el backend como una aplicación autónoma.

- **Git + GitHub**
  - **Descripción:** Se usan para el control de versiones, la colaboración y la publicación del repositorio y la wiki.
  - **Justificación:** Facilitan el seguimiento de cambios y el trabajo conjunto.

- **Visual Studio Code**
  - **Descripción:** Editor utilizado para desarrollar el backend y el frontend, con extensiones para Java, Angular y TypeScript.
  - **Justificación:** Es ligero, multiplataforma y cuenta con herramientas para ambos stacks.

- **PowerShell + dev.ps1**
  - **Descripción:** Script de arranque que resuelve el JDK, instala las dependencias del frontend y abre backend y frontend en ventanas separadas.
  - **Justificación:** Permite poner el proyecto en marcha en Windows con un solo comando.
