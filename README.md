# Apex Parts - Sistema de Control y Gestión de Inventarios

## Descripción del Proyecto
Este proyecto consiste en el desarrollo de un panel administrativo (dashboard) moderno y de alto rendimiento diseñado para Apex Parts, una plataforma orientada al control técnico, logístico y comercial de componentes automotrices de alta gama. El sistema implementa una interfaz limpia y optimizada, desarrollada exclusivamente con tecnologías web nativas, garantizando un despliegue ligero y una ejecución fluida sin dependencias externas.

---

## Especificaciones Técnicas y Arquitectura

| Componente | Tecnología Aplicada | Rol en la Arquitectura |
| :--- | :--- | :--- |
| **Estructura** | HTML5 Semántico y Roles ARIA | Definición de contenedores maestros con semántica pura (`aside`, `header`, `main`, `footer`) para la correcta interpretación del navegador y tecnologías de asistencia. |
| **Maquetación Global** | CSS Grid Layout | Distribución espacial del layout principal mediante áreas declaradas (`grid-template-areas`), asegurando una separación estricta de las zonas del software. |
| **Componentes Internos** | CSS Flexbox | Alineación modular, empaquetado y distribución elástica de elementos dentro de la barra de navegación, tarjetas de métricas, cabeceras y celdas de datos. |
| **Mantenimiento** | CSS Custom Properties | Centralización de tokens de diseño (variables globales) para la gestión del esquema de color premium, tipografías del sistema y tiempos de transición. |

---

## Accesibilidad y Buenas Prácticas
El desarrollo del panel se rigió bajo estándares de inclusión y semántica limpia:

* **Estructuración ARIA**: Implementación explícita de atributos `role="navigation"`, `role="main"`, `role="banner"` y `role="contentinfo"` para delimitar las áreas operativas del sistema.
* **Navegación Secuencial**: Configuración de elementos interactivos mediante selectores `:hover` y `:focus` visibles junto con indexación por teclado a través de atributos `tabindex`. Esto asegura que el sistema sea completamente operable mediante el uso de la tecla Tab sin necesidad de puntero.
* **Optimización de Recursos**: Estilos aplicados de manera modular sin recurrir a frameworks pesados, garantizando un renderizado rápido adecuado para estaciones de trabajo con recursos de hardware limitados.

---

## Adaptabilidad y Comportamiento Responsivo
El comportamiento dinámico de la interfaz se controla mediante puntos de ruptura (Media Queries) estratégicos, reorganizando la estructura del grid según el dispositivo de visualización:

### Vista de Escritorio
Mantiene una arquitectura clásica de doble columna con un menú lateral (sidebar) extendido para la navegación rápida y un panel de visualización principal amplio.

### Vista de Tableta
El menú lateral reduce su escala automáticamente hacia un formato compacto optimizado para iconos, ocultando las cadenas de texto extensas para priorizar el espacio de las tablas de datos y métricas comerciales.

### Vista Móvil
La cuadrícula maestra se reestructura en un diseño unidimensional vertical. El menú lateral se transforma en una barra de navegación superior horizontal adaptada a interacciones táctiles, mientras que las tarjetas informativas se apilan ocupando el ancho total de la pantalla para evitar desplazamientos horizontales innecesarios.

---

## Registro de Evidencias de la Interfaz

### Visualización en Escritorio
![Interfaz en Escritorio](evidencias/desktop.png)

### Visualización en Tableta
![Interfaz en Tableta](evidencias/tablet.png)

### Visualización en Dispositivo Móvil
![Interfaz en Móvil](evidencias/mobile.png)