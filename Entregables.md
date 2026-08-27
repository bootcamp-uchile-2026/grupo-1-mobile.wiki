# Hito 1: Prototipo Navegable StyleNow [29/08/2026]

Esta página detalla el estado actual, la arquitectura de navegación y las pantallas implementadas para la entrega del **Hito 1** de la aplicación móvil de **StyleNow**. 

El prototipo móvil ha sido construido íntegramente de forma nativa utilizando **Jetpack Compose** y la biblioteca oficial de **Jetpack Navigation**, implementando un diseño adaptativo a partir de los wireframes de baja fidelidad del equipo de UX/UI. Para garantizar su funcionamiento autónomo en esta fase, la interfaz se alimenta localmente de datos de prueba estructurados en la clase `DefaultData`.

## Estructura de carpetas (MVVM)

```text
📦 cl.bootcamp.stylenow
 ┣ 📂 data           
 ┣ 📂 ui             
 ┃ ┣ 📂 components   
 ┃ ┣ 📂 screens      
 ┃ ┣ 📂 screenstates 
 ┃ ┗ 📂 theme        
 ┣ 📂 viewmodel     
 ┗ 📜 MainActivity   
```

## Chasis Global de la Aplicación

La aplicación utiliza un contenedor maestro `Scaffold` en la vista `StyleNowApp.kt` que orquesta la persistencia visual de las barras de navegación. Al documentar estas dos piezas clave primero, queda implícita su presencia y disponibilidad en el resto de las vistas de la aplicación (en las que **no** estén presente habrá una **anotación**).

### 1. Componente: AppTopBar
*   **Nombre:** `AppTopBar` (Composable reutilizable en `ui/components/AppTopBar.kt`)
*   **Objetivo:** Centralizar el acceso rápido a las secciones de utilidad superior (Notificaciones, Favoritos y Carrito) y proporcionar el mecanismo global de retroceso en pantallas secundarias. También en pantallas Home y Catálogo el title del TopBar es un buscador(TextField).
*   **Descripción de Interacciones:**
    *   **Botón de retroceso (NavigationIcon):** Visible únicamente en pantallas secundarias. Al hacer clic, limpia de manera inteligente la pila de retroceso hasta el Home, previniendo la duplicidad de actividades en memoria.
    *   **Acciones rápidas (ActionIcons):** Los iconos de Notificaciones, Favoritos y Carrito redirigen de forma directa a sus respectivas pantallas secundarias apilándolas sobre la pantalla activa.
*   **Visual:**

<img src="https://dmtapp.cl/uploads/demo/1787793817_6a8f91998eb29.jpeg" width="600" alt="TopBar" />


### 2. Componente: AppBottomBar
*   **Nombre:** `AppBottomBar` (Composable reutilizable en `ui/components/AppBottomBar.kt`)
*   **Objetivo:** Ofrecer el menú de navegación principal de pestañas inferiores(Home, Looks, Categorías, Mi Cuenta y Ayuda) para alternar entre los destinos primarios de la aplicación.
*   **Descripción de Interacciones:**
    *   **Visibilidad condicional:** Visible de forma persistente para todas las pantallas.
    *   **Navegación de pestañas:** Cada pestaña está asociada a una ruta del enum `ScreenRoutes`. Al hacer clic en un item, realiza un enrutamiento que limpia la pila hasta el Home, evita instancias duplicadas y restaura los estados de las pestañas.
*   **Visual:** 

<img src="https://dmtapp.cl/uploads/demo/1787794130_6a8f92d2b4887.jpeg" width="600" alt="BottomBar" />


---

## Pantallas Creadas

### 3. Pantalla: Home
*   **Nombre:** `HomeScreen` (`ui/screens/HomeScreen.kt`)
*   **Objetivo:** Actuar como el portal de bienvenida y descubrimiento de StyleNow, presentando las categorías destacadas, colecciones de temporada y una grilla rápida con los productos estrella del catálogo.
*   **Descripción de Interacciones:**
    *   **Tarjeta Categoría o 'Comprar Ahora':** Navega hacia la pantalla de Catálogo (CatalogoScreen).
    *   **Comunidad:** Botón que navega hacia la pantalla Comunidad (ComunidadScreen).
    *   **Tarjeta de Producto:** Al presionar cualquier prenda de la grilla, actualiza reactivamente el estado en el `MainViewModel` y transiciona hacia la Ficha Detalle del Producto (FichaProductoScreen).
*   **Visual:** 

<img src="https://dmtapp.cl/uploads/demo/1787794460_6a8f941c51963.jpeg" width="250" alt="Home" /> <img src="https://dmtapp.cl/uploads/demo/1787794500_6a8f94442f159.jpeg" width="250" alt="Home" />


### 4. Pantalla: Ficha de Detalle de Producto
*   **Nombre:** `FichaProductoScreen` (`ui/screens/FichaProductoScreen.kt`)
*   **Objetivo:** Exhibir la información comercial detallada de un producto seleccionado, precio, descripción, guía de tallas y selectores interactivos de variantes.
*   **Descripción de Interacciones:**
    *   **Selectores de Variante:** Permite al usuario interactuar dinámicamente con los botones de tallas (XS, S, M, L, XL) y colores, actualizando de forma visual e inmediata la opción activa.
    *   **Añadir al Carrito:** Botón interactivo estático que simula la adición del producto configurado al carro de compras (No hace nada).
    *   **Agregar a Favoritos:** Botón interactivo estático que simula la adición del producto a la lista de desados (No hace nada).
    *   **Retroceso Seguro:** Al usar la flecha hacia atrás de la `AppTopBar`, se limpia la pila y regresa a la pantalla anterior.
*   **Visual:** 

<img src="https://dmtapp.cl/uploads/demo/1787795183_6a8f96ef770dd.jpeg" width="250" alt="Ficha Producto" /> <img src="https://dmtapp.cl/uploads/demo/1787795236_6a8f972406113.jpeg" width="250" alt="Selectores y Botones" />


### 5. Pantalla: Comunidad
*   **Nombre:** `ComunidadScreen` (`ui/screens/ComunidadScreen.kt`)
*   **Objetivo:** Inspirar al usuario mediante un feed visual de outfits subidos por la comunidad y reseñas de productos, contrarrestando la incertidumbre de compra.
*   **Descripción de Interacciones:**
    *   **Exploración de Feed:** Navegación vertical fluida a través de tarjetas con desplazamiento horizontal.
    *   **Retroceso Seguro:** Al usar la flecha hacia atrás de la `AppTopBar`, se limpia la pila y regresa a la pantalla anterior.
*   **Visual:**

<img src="https://dmtapp.cl/uploads/demo/1787795652_6a8f98c49cf5b.jpeg" width="250" alt="Comunidad" /> <img src="https://dmtapp.cl/uploads/demo/1787795677_6a8f98dd904e5.jpeg" width="250" alt="Reseñas y banner inferior" />


### 6. Pantalla: Carrito de Compras
*   **Nombre:** `CarritoScreen` (`ui/screens/CarritoScreen.kt`)
*   **Objetivo:** Permitir al usuario visualizar el listado de productos para compra y ver el desglose de totales antes de iniciar el flujo de pago.
*   **Descripción de Interacciones:**
    *   **Resumen de Precios:** Muestra el subtotal y el total de la orden de forma automatizada.
    *   **Finalizar Compra:** Botón que simula el llamado de checkout de forma estática (No hace nada).
    *   **Retroceso Seguro:** Al usar la flecha hacia atrás de la `AppTopBar`, se limpia la pila y regresa a la pantalla anterior.
*   **Anotación:** Esta pantalla no cuenta con iconos para navegar mediante el TopBar
*   **Visual:** 

<img src="https://dmtapp.cl/uploads/demo/1787795920_6a8f99d097f0a.jpeg" width="250" alt="Carrito de compras" />


### 7. Pantalla: Ayuda
*   **Nombre:** `AyudaScreen` (`ui/screens/AyudaScreen.kt`)
*   **Objetivo:** Centralizar las opciones de atención al cliente y soporte de postventa, facilitando enlaces directos de autoservicio para el usuario.
*   **Descripción de Interacciones:**
    *   **Cambios y Devoluciones:** Botón que redirige al usuario a la pantalla detallada de políticas de postventa (`CambiosYDevolucionesScreen`).
    *   **Retroceso Seguro:** Al usar la flecha hacia atrás de la `AppTopBar`, se limpia la pila y regresa a la pantalla anterior.
*   **Visual:** 

<img src="https://dmtapp.cl/uploads/demo/1787796151_6a8f9ab7f09a8.jpeg" width="250" alt="Pantalla Ayuda" />


### 8. Pantalla: Cambios y Devoluciones
*   **Nombre:** `CambiosYDevolucionesScreen` (`ui/screens/CambiosYDevolucionesScreen.kt`)
*   **Objetivo:** Informar de manera clara y transparente sobre el paso a paso y condiciones para gestionar cambios y reembolsos de prendas adquiridas en la plataforma.
*   **Descripción de Interacciones:**
    *   **Retroceso Seguro:** Retorna de manera controlada a la vista general de Soporte (`AyudaScreen`) sin romper el grafo de navegación ni recargar la pila.
*   **Anotación:** Esta pantalla no cuenta con iconos para navegar mediante el TopBar
*   **Visual:** 

<img src="https://dmtapp.cl/uploads/demo/1787796306_6a8f9b5271efc.jpeg" width="250" alt="Cambios y Devoluciones" />


### 9. Pantalla: Catálogo
*   **Nombre:** `CatalogoScreen` (`ui/screens/CatalogoScreen.kt`)
*   **Objetivo:** Desplegar una grilla estructurada de productos filtrada bajo la categoría seleccionada por el usuario (Mujer, Hombre, Accesorios, etc.) desde la pantalla de inicio.
*   **Descripción de Interacciones:**
    *   **Filtrar y Ordenar:** Botones que simulan la organización de la grilla de productos (No hacen nada).
    *   **Grilla de Productos:** Al presionar un producto de la categoría, actualiza el ViewModel y redirige a la PDP de dicho artículo.
    *   **Retroceso Seguro:** Saca la pantalla del catálogo de la pila y regresa de manera limpia a la pantalla anterior.
*   **Visual:** 

<img src="https://dmtapp.cl/uploads/demo/1787796634_6a8f9c9a4fff8.jpeg" width="250" alt="Catalogo de Productos" />