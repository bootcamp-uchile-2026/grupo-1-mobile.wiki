# StyleNow - Plataforma Mobile

## Resumen del Proyecto (Mobile)
La aplicación móvil de **StyleNow** ha sido diseñada para resolver uno de los mayores desafíos del comercio electrónico de moda: **la desconfianza del usuario al comprar vestuario en línea sin experimentar físicamente el producto**. 

A través de un prototipo interactivo desarrollado en **Kotlin** y **Jetpack Compose** con una arquitectura **MVVM**, el canal móvil se enfoca en proveer una experiencia rápida, visual e inspiracional.

----

## Tecnologías Utilizadas
* **Kotlin**
* **Jetpack Compose**
* **Jetpack Navigation**
* **Arquitectura MVVM (Model-View-ViewModel)**

----

## Changelog (Registro de cambios)

**[26-08-2026] - Finalización de pantalla Catálogo**
* **Evento:** Implementación de la pantalla Catálogo (`CatalogoScreen`) y conexión de navegación desde las tarjetas de la pantalla Home.
* **Evento:** Se corrige la navegación del Navhost usando grafos con anidación, para poder cumplir el flujo de pantallas principales con las flotantes(secundarias).
* **Commit:** [cb05674b5d74f0e2c2e91c6be1c94a720e8c60a4](https://github.com/bootcamp-uchile-2026/grupo-1-mobile/commit/cb05674b5d74f0e2c2e91c6be1c94a720e8c60a4)


**[26-08-2026] - Finalización de pantalla Comunidad**
* **Evento:** Implementación de la pantalla Comunidad (`ComunidadScreen`) y conexión de navegación desde el botón de navegación en la sección 'Comunidad' de la pantalla Home.
* **Commit:** [e3aec3a0d363887c6da782bfd955f7269d90e436](https://github.com/bootcamp-uchile-2026/grupo-1-mobile/commit/e3aec3a0d363887c6da782bfd955f7269d90e436)


**[25-08-2026] - Finalización de pantalla Ayuda + Cambios y Devoluciones**
* **Evento:** Implementación de la pantalla Ayuda (`AyudaScreen`) y conexión de navegación desde el BottomBar.
* **Evento:** Implementación de la pantalla Cambios y Devoluciones (`CambiosYDevolucionesScreen`) y conexión de navegación desde la pantalla Ayuda.
* **Commit:** [a43fbbc5890fed2d54d0f7a56fa3590026d22c9b](https://github.com/bootcamp-uchile-2026/grupo-1-mobile/commit/a43fbbc5890fed2d54d0f7a56fa3590026d22c9b)


**[25-08-2026] - Finalización de pantalla Carrito**
* **Evento:** Implementación de la pantalla Carrito (`CarritoScreen`) y conexión de navegación desde el TopBar.
* **Evento:** Se agrega una pequeña interacción simulada con un IconButton eliminar producto y precio total dinámico.
* **Commit:** [cb98f43b5095834ad9461a0c7dd47c23fd06648a](https://github.com/bootcamp-uchile-2026/grupo-1-mobile/commit/cb98f43b5095834ad9461a0c7dd47c23fd06648a)


**[25-08-2026] - Finalización de pantalla Home + Ficha Producto**
* **Evento:** Implementación de la pantalla Home (`HomeScreen`) y conexión de navegación desde el BottomBar.
* **Evento:** Implementación de la pantalla Ficha Producto (`FichaProductoScreen`) y conexión de navegación desde la columna catalogo dentro del Home.
* **Evento:** Implementación en MainViewModel para manejar el id de los productos para que la navegación sea correspondiente al producto seleccionado.
* **Evento:** Creación de objeto (`DefaultData`) para manejar los datos simulados(listaProductos, listaCategorias, listaTallas, listaColores).
* **Evento:** Creación de enum SecondaryRoutes para manejar las pantallas secundarias(fuera del BottomBar).
* **Commit:** [6780a51f5c4ef9145577f974d2e72490e51ee545](https://github.com/bootcamp-uchile-2026/grupo-1-mobile/commit/6780a51f5c4ef9145577f974d2e72490e51ee545)


**[22-08-2026] - Arquitectura base + Dependencias Iniciales + Navegación básica**
* **Evento:** Implementación de estructura de carpetas MVVM(data, ui(+subcarpetas), viewmodel).
* **Evento:** Implementación de dependencias necesarias para la entrega del Hito 1(viewmodel + navegación).
* **Evento:** Creación Enum (`ScreenRoutes`) para la navegación del BottomBar.
* **Evento:** Modularización del contenido de la app a (`StyleNowApp`).
* **Evento:** Creación estructura base del Scaffold.
* **Commit:** [91321fac0f19853fc6fc2bbea4ce6a3acbf342df](https://github.com/bootcamp-uchile-2026/grupo-1-mobile/commit/91321fac0f19853fc6fc2bbea4ce6a3acbf342df)