# Hito 1: Prototipo Navegable StyleNow [29/08/2026]

Esta página detalla el estado actual, la arquitectura de navegación y las pantallas implementadas para la entrega del **Hito 1** de la aplicación móvil de **StyleNow**. 

El prototipo móvil ha sido construido íntegramente de forma nativa utilizando **Jetpack Compose** y la biblioteca oficial de **Jetpack Navigation**, implementando un diseño adaptativo a partir de los wireframes de baja fidelidad del equipo de UX/UI. Para garantizar su funcionamiento autónomo en esta fase, la interfaz se alimenta localmente de datos de prueba estructurados en la clase `DefaultData`.

## Chasis Global de la Aplicación

La aplicación utiliza un contenedor maestro `Scaffold` en la vista `StyleNowApp.kt` que orquesta la persistencia visual de las barras de navegación. Al documentar estas dos piezas clave primero, queda implícita su presencia y disponibilidad en el resto de las vistas de la aplicación (en las que **no** estén presente habrá una **anotación**).

### 1. Componente: AppTopBar
*   **Nombre:** `AppTopBar` (Composable reutilizable en `ui/components/AppTopBar.kt`)
*   **Objetivo:** Centralizar el acceso rápido a las secciones de utilidad superior (Notificaciones, Favoritos y Carrito) y proporcionar el mecanismo global de retroceso en pantallas secundarias. También en pantallas Home y Catálogo el title del TopBar es un buscador(TextField).
*   **Descripción de Interacciones:**
    *   **Botón de retroceso (NavigationIcon):** Visible únicamente en pantallas secundarias. Al hacer clic, limpia de manera inteligente la pila de retroceso hasta el Home, previniendo la duplicidad de actividades en memoria.
    *   **Acciones rápidas (ActionIcons):** Los iconos de Notificaciones, Favoritos y Carrito redirigen de forma directa a sus respectivas pantallas secundarias apilándolas sobre la pantalla activa.
*   **Visual:**

![TopBar](https://dmtapp.cl/uploads/demo/1787793817_6a8f91998eb29.jpeg)


### 2. Componente: AppBottomBar
*   **Nombre:** `AppBottomBar` (Composable reutilizable en `ui/components/AppBottomBar.kt`)
*   **Objetivo:** Ofrecer el menú de navegación principal de pestañas inferiores para alternar entre los destinos primarios de la aplicación.
*   **Descripción de Interacciones:**
    *   **Visibilidad condicional:** Visible de forma persistente para todas las pantallas.
    *   **Navegación de pestañas:** Cada pestaña está asociada a una ruta del enum `ScreenRoutes`. Al hacer clic en un item, realiza un enrutamiento que limpia la pila hasta el Home, evita instancias duplicadas y restaura los estados de las pestañas.
*   **Visual:** 

![BottomBar](https://dmtapp.cl/uploads/demo/1787794130_6a8f92d2b4887.jpeg)
---

