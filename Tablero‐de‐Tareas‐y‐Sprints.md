```markdown
# 📋 Tablero de Tareas y Sprints

Este espacio detalla la descomposición de los **8 componentes clave** de la Landing Page de **Red3Conecta (ConnectaDona)** y su distribución temporal en 3 Sprints de desarrollo ágil.

## 🗺️ Ciclo de Vida del Proyecto
[Reserva / Backlog] ──> [Listo] ──> [En Curso] ──> [En Revisión] ──> [Hecho (Merged)]

## 🚀 Desglose de Componentes y Responsabilidades

| Componente Astro | Sprint | Asignado A | Criterios de Aceptación (DoD) |
| :--- | :---: | :--- | :--- |
| **`Layout.astro` + Base CSS** | Sprint 1 | @AnaBHernandez | Etiquetas semánticas HTML5 completas, configuración de variables `:root` (colores crema y marrón del Figma) e inyección de i18n base. |
| **`Navbar.astro`** | Sprint 1 | @AnaBHernandez | Menú responsivo (móvil/escritorio), accesibilidad WCAG AA en enlaces y selector de idioma (CA/ES). |
| **`Footer.astro`** | Sprint 1 | @Cynthia | Estructura de cierre con créditos institucionales (Factoría F5, Fundació Formació i Treball, UNADA), enlaces legales y redes sociales. |
| **`Hero.astro`** | Sprint 2 | @AnaBHernandez | Sección principal llamativa con los copys oficiales en catalán, botones interactivos con microanimaciones y optimización de imágenes pesadas. |
| **`About.astro`** | Sprint 2 | @Cynthia | Sección explicativa de la propuesta de valor con grid limpio y espaciados simétricos en CSS Puro. |
| **`Challenges.astro`** | Sprint 2 | @Paula | Bloque visual enfocado en los problemas del tercer sector que ConnectaDona resuelve. Enfoque UX centrado en la lectura cómoda. |
| **`Ally.astro`** | Sprint 2 | @Paula | Sección interactiva o de testimonios/alianzas. Validación estricta de contraste texto-fondo. |
| **`Ecosystem.astro`** | Sprint 3 | @Jessica | Red modular que representa la infraestructura conectada. Carga diferida de recursos para optimizar rendimiento. |
| **`Partners.astro`** | Sprint 3 | @Jessica | Logotipos de los financiadores y entidades aliadas organizados de forma responsiva sin deformación de imágenes. |

## 🧪 Control de Calidad y Despliegue (QA Global)
Al finalizar el Sprint 3, **todo el equipo** participará en la auditoría multi-dispositivo y responsive en entornos móviles bajo la supervisión de Jessica para asegurar una puntuación óptima en Lighthouse de rendimiento y accesibilidad antes del merge definitivo a `main`.