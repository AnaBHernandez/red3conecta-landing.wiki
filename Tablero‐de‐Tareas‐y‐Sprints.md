# 📋 Tablero de Tareas y Sprints

Este espacio detalla la descomposición de los **8 componentes clave** de la Landing Page de **Red3Conecta (ConnectaDona)** y su distribución temporal en 3 Sprints de desarrollo ágil.

## 🗺️ Ciclo de Vida del Proyecto
[Reserva / Backlog] ──> [Listo] ──> [En Curso] ──> [En Revisión] ──> [Hecho (Merged)]

## 🚀 Desglose de Componentes y Responsabilidades

| Componente Astro | Sprint | Asignado A | Criterios de Aceptación (DoD) |
| :--- | :--- | :--- | :--- |
| **`Layout.astro + Base CSS`** | Sprint 1 | @AnaBHernandez | Esqueleto semántico HTML5, configuración de variables root (colores crema y marrón) e inicialización del sistema i18n en catalán. |
| **`Navbar.astro`** | Sprint 1 | @AnaBHernandez | Menú responsivo fijo (móvil/escritorio), accesibilidad WCAG AA en enlaces e integración dinámica con los copys de ca.json. |
| **`Footer.astro`** | Sprint 1 | Cintia (@Zebdon) | Estructura de pie de página modular con créditos institucionales (Factoría F5, Fundació Formació i Treball, UNADA), enlaces de redes e integración de los copys oficiales en catalán desde el json. |
| **`Hero.astro`** | Sprint 2 | @AnaBHernandez | Sección de impacto principal con imágenes optimizadas, Media Queries y los dos botones interactivos con sus copys: "Participa ahora" y "Saber más". |
| **`About.astro`** | Sprint 2 | Cintia (@Zebdon) | Sección explicativa "Per què ConnectaDona" estructurada con un grid limpio, espaciados simétricos, uso de la etiqueta `<blockquote>` y CSS puro sin frameworks. |
| **`Challenges.astro`** | Sprint 2 | @Paula | Bloque visual de las tarjetas de los desafíos del tercer sector. Enfoque UX centrado en lectura cómoda, bordes y sombras con CSS Puro. |
| **`Ally.astro`** | Sprint 2 | @Paula | Sección informativa "ConnectaDona la teva aliada digital", integración de iconos/gráficos descriptivos y transiciones de interacción nativas en CSS. |
| **`Ecosystem.astro`** | Sprint 3 | @Jessica | Contenedor de la red modular de innovación social. Aplicación de estados `:hover` interactivos y carga diferida (lazy loading). |
| **`Partners.astro`** | Sprint 3 | @Jessica | Bloque de datos de impacto (KPIs) y rejilla flexible (`flex-wrap` o Grid) de logotipos colaboradores organizados de forma responsiva sin deformación. |

## 🧪 Control de Calidad, Flujo de Revisión y Despliegue (QA Global)
- **Gobernanza de Componentes:** Cada desarrolladora es dueña absoluta del ciclo de su bloque, asumiendo su maquetación, sus estilos encapsulados en CSS Puro y la integración exclusiva de los copys oficiales en catalán extraídos del diccionario unilingüe (`ca.json`).
- **Rol de Revisora (QA):** Al finalizar un componente, se moverá a la columna **En revisión**. @Jessica auditará de manera estricta el cumplimiento de la accesibilidad, el responsive y el i18n antes de autorizar el paso definitivo a la columna **Hecho**.
- **Cierre del Proyecto:** Durante el Sprint 3, @AnaBHernandez coordinará la resolución de bugs, gestionará los Pull Requests de `dev` a `main` y ejecutará el despliegue automático en la plataforma de producción.

---

## 🧪 Guía Metodológica de QA para Perfiles sin Terminal (Sprint 1)

Para garantizar la inclusión técnica en el equipo, los roles de control de calidad que no tengan experiencia previa con Git o terminal ejecutan sus tareas bajo un modelo de **auditoría funcional y guiada** en texto plano:

### 1. Modelo de Execution de Tareas de Pruebas
- **Documentación:** El/la responsable redacta los criterios de aceptación en un formato de texto plano estructurado (Markdown o documento compartido externo) sin necesidad de interactuar de forma directa con la consola de comandos de Ubuntu.
- **Validación del Código (Red Teaming Funcional):** Las revisiones de código de las Pull Requests se realizan mediante sesiones de pantalla compartida asíncronas o síncronas con la Scrum Master, verificando visualmente los cambios directamente sobre el inspector del navegador en el entorno local (`localhost`).

### 2. Plantilla Estándar del Plan de Pruebas (Checklist para Jessica)
```text
===================================================================
📋 PLAN DE PRUEBAS DE ACCESIBILIDAD Y CALIDAD (SPRINT 1)
Responsable: [Nombre]
===================================================================

[BLOQUE 1: PRUEBAS VISUALES Y RESPONSIVE]
- [ ] Prueba 1.1 (Escritorio): Maximizar ventana al 100%. Verificar que los menús mantengan la alineación horizontal de diseño y los contenedores respeten las anchuras máximas.
- [ ] Prueba 1.2 (Móvil): Contraer ancho de pantalla simulando dispositivo móvil. Comprobar que los bloques horizontales se ocultan y se activa el botón/menú alternativo correspondiente.

[BLOQUE 2: ACCESIBILIDAD ACCESIBLE (WCAG AA)]
- [ ] Prueba 2.1 (Atributos): Validar en el código que los componentes semánticos utilicen etiquetas ARIA ('aria-label', 'aria-expanded') y que las imágenes cuenten con su respectivo 'alt'.
- [ ] Prueba 2.2 (Interactividad): Comprobar que los estados interactivos (pseudo-clases ':hover', ':focus') utilicen los Design Tokens de color oficiales de Paula garantizando la relación de contraste exigida por la W3C.

[BLOQUE 3: CONTROL DE CONTENIDOS E i18n]
- [ ] Prueba 3.1: Comprobar que el 100% de las cadenas de texto del componente bajo revisión se consumen exclusivamente desde el diccionario dinámico 'src/i18n/ca.json' (Cero texto hardcoded).