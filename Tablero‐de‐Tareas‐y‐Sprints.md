# 📋 Tablero de Tareas y Sprints

Este espacio detalla la descomposición de los **8 componentes clave** de la Landing Page de **Red3Conecta (ConnectaDona)** y su distribución temporal en 3 Sprints de desarrollo ágil.

## 🗺️ Ciclo de Vida del Proyecto
[Reserva / Backlog] ──> [Listo] ──> [En Curso] ──> [En Revisión] ──> [Hecho (Merged)]

## 🚀 Desglose de Componentes y Responsabilidades

| Componente Astro | Sprint | Asignado A | Criterios de Aceptación (DoD) |
| :--- | :---: | :--- | :--- |
| **`Layout.astro` + Base CSS** | Sprint 1 | @AnaBHernandez | Esqueleto semántico HTML5, configuración de variables `:root` (colores crema y marrón) e inicialización del sistema i18n base. |
| **`Navbar.astro`** | Sprint 1 | @AnaBHernandez | Menú responsivo fijo (móvil/escritorio), accesibilidad WCAG AA en enlaces y selector activo de idioma (CA/ES) con textos oficiales. |
| **`Footer.astro`** | Sprint 1 | @Cynthia | Estructura de cierre con créditos institucionales (Factoría F5, Fundació Formació i Treball, UNADA), enlaces legales en columnas y estados activos. |
| **`Hero.astro`** | Sprint 2 | @AnaBHernandez | Sección de impacto principal con imágenes optimizadas, Media Queries y los dos botones interactivos con sus copys: "Participa ahora" y "Saber más". |
| **`About.astro`** | Sprint 2 | @Cynthia | Sección explicativa "Per què ConnectaDona" estructurada con un grid limpio, espaciados simétricos y uso de la etiqueta `<blockquote>`. |
| **`Challenges.astro`** | Sprint 2 | @Paula | Bloque visual de las tarjetas de los desafíos del tercer sector. Enfoque UX centrado en lectura cómoda, bordes y sombras con CSS Puro. |
| **`Ally.astro`** | Sprint 2 | @Paula | Sección informativa "ConnectaDona la teva aliada digital", integración de iconos/gráficos descriptivos y transiciones de interacción nativas en CSS. |
| **`Ecosystem.astro`** | Sprint 3 | @Jessica | Contenedor de la red modular de innovación social. Aplicación de estados `:hover` interactivos y carga diferida (lazy loading). |
| **`Partners.astro`** | Sprint 3 | @Jessica | Bloque de datos de impacto (KPIs) y rejilla flexible (`flex-wrap` o Grid) de logotipos colaboradores organizados de forma responsiva sin deformación. |

## 🧪 Control de Calidad, Flujo de Revisión y Despliegue (QA Global)
- **Gobernanza de Componentes:** Cada desarrolladora es dueña absoluta del ciclo de su bloque, asumiendo su maquetación, sus estilos encapsulados en CSS Puro y la integración bilingüe de los copys oficiales (Catalán/Castellano) extraídos del documento de contenidos.
- **Rol de Revisora (QA):** Al finalizar un componente, se moverá a la columna **En revisión**. @Jessica auditará de manera estricta el cumplimiento de la accesibilidad, el responsive y el i18n antes de autorizar el paso definitivo a la columna **Hecho**.
- **Cierre del Proyecto:** Durante el Sprint 3, @AnaBHernandez coordinará la resolución de bugs, gestionará los Pull Requests de `dev` a `main` y ejecutará el despliegue automático en la plataforma de producción.