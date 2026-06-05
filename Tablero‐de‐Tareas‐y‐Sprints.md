# 🌿 Wiki de Red3Conecta

Espacio centralizado de documentación técnica y organización para el equipo de desarrollo de la Landing Page de Red3Conecta (Factoría F5 / Fundació Formació i Treball / UNADA).

Aquí encontrarás toda la información necesaria para configurar tu entorno, seguir los estándares de código y gestionar las tareas del proyecto de manera coordinada.

---

## 🔗 Índice de Documentación

Selecciona la sección que necesites consultar para trabajar en tus tareas asignadas:

- **[Guía de Ramas y Entorno de Trabajo](#guía-de-ramas-y-entorno-de-trabajo)** — Configuración del repositorio local en Ubuntu/Windows, política de ramas Git Flow y estándares visuales.
- **[Tablero de Tareas y Sprints](#tablero-de-tareas-y-sprints)** — Desglose de los 8 componentes de la landing page, asignaciones y criterios de aceptación (DoD).

---

## 👥 Equipo del Proyecto

| Nombre | Rol Institucional | Responsabilidad en el Sprint |
|---|---|---|
| Paula | Gestora de Proyecto | Coordinación general y plazos de entrega. |
| Ana Belén | Scrum Master | Facilitadora del equipo, resolución de bloqueos y Git. |
| Cintia | Desarrolladora Frontend | Maquetación de componentes visuales asignados. |
| Jessica | Desarrolladora Frontend & QA | Maquetación de componentes visuales asignados y Calidad. |

---

## 💻 Guía de Ramas y Entorno de Trabajo

Bienvenidas al entorno de desarrollo de **Red3Conecta**. Para mantener el repositorio limpio y evitar conflictos de código, todas debemos seguir estas directrices estrictas.

### 1. Configuración del Repositorio Local

#### En Ubuntu 24.04 LTS

```bash
# 1. Clonar el repositorio
git clone https://github.com/AnaBHernandez/red3conecta-landing.git
cd red3conecta-landing

# 2. Sincronizar e ir a la rama de integración
git fetch origin
git checkout dev

# 3. Instalar dependencias
npm install
```

#### En Windows (Git Bash o CMD)

```bash
git clone https://github.com/AnaBHernandez/red3conecta-landing.git
cd red3conecta-landing
git checkout dev
npm install
```

### 2. Política de Ramas (Git Flow Simplificado)

| Rama | Descripción |
|---|---|
| **main** | Rama sagrada de producción. **PROHIBIDO** hacer commits directos o push aquí. |
| **dev** | Rama de integración donde se unifica el trabajo de los Sprints. |
| **feature/*** | Ramas de funcionalidad. Cada componente se programa en una rama independiente nacida de `dev`. |

### 3. 📋 Asignación de Ramas por Tarea del Backlog

Busca tu nombre en la lista para revisar tus tareas asignadas en el Backlog y copia el comando exacto en tu terminal para crear la rama de trabajo correspondiente:

#### 👩‍💻 Ana Belén (Scrum Master & Integración)

| ID Task | Tarea Oficial del Backlog | Estado / Comando de Consola |
|---|---|---|
| #13 | [TASK] Componente Navbar.astro - Maquetación, Estilos e i18n (Sprint 1) | 🟢 FUSIONADO EN DEV (PR #28) |
| #12 | [TASK] Inicialización del Entorno, Layout.astro y Base CSS (Sprint 1) | 🟢 COMPLETADO EN DEV |
| #18 | [TASK] Diseño del Plan de Pruebas Base y Criterios WCAG AA (Sprint 1) | `git checkout -b feature/qa-plan-wcag` |
| #19 | [TASK] Componente Hero.astro - Maquetación, Estilos e i18n (Sprint 2) | `git checkout -b feature/hero` |
| #23 | [TASK] Control de Calidad y Revisión de Secciones Centrales (Sprint 2) | `git checkout -b feature/qa-sprint2` |
| #27 | [TASK] Gestión de Integración, Git Merges y Despliegue en Producción (Sprint 3) | `git checkout -b feature/git-merge-main` |

#### 👩‍💻 Cintia (Desarrolladora Frontend)

| ID Task | Tarea Oficial del Backlog | Estado / Comando de Consola |
|---|---|---|
| #14 | [TASK] Componente Footer.astro - Maquetación, Estilos e i18n (Sprint 1) | `git checkout -b feature/footer` |
| #20 | [TASK] Componente About.astro - Maquetación, Estilos e i18n (Sprint 2) | `git checkout -b feature/about` |

#### 👩‍💻 Paula (Gestora de Proyecto & Diseño)

| ID Task | Tarea Oficial del Backlog | Estado / Comando de Consola |
|---|---|---|
| #17 | [TASK] Extracción, Optimización de Gráficos y Guía Visual del Figma (Sprint 1) | `git checkout -b feature/figma-assets` |
| #21 | [TASK] Componente Challenges.astro - Maquetación, Estilos e i18n (Sprint 2) | `git checkout -b feature/challenges` |
| #22 | [TASK] Componente Ally.astro - Maquetación, Estilos e i18n (Sprint 2) | `git checkout -b feature/ally` |
| #26 | [TASK] Gestión de Recursos de Marca y Apoyo en Testeo Visual (Sprint 3) | `git checkout -b feature/brand-visual-test` |

#### 👩‍💻 Jessica (Desarrolladora Frontend & QA)

| ID Task | Tarea Oficial del Backlog | Estado / Comando de Consola |
|---|---|---|
| #24 | [TASK] Componente Ecosystem.astro - Maquetación, Estilos e i18n (Sprint 3) | `git checkout -b feature/ecosystem` |
| #25 | [TASK] Componente Partners.astro - Maquetación, Estilos e i18n (Sprint 3) | `git checkout -b feature/partners` |

**Nota:** Recuerda ejecutar siempre `git checkout dev` y `git pull origin dev` antes de lanzar el comando de tu rama para asegurarte de que naces desde la base limpia y actualizada.

### 4. Flujo de Trabajo Diario

```bash
# 1. Actualizar la rama dev
git checkout dev
git pull origin dev

# 2. Crear tu rama de trabajo
# (Busca tu comando personalizado en las tablas del Punto 3)
git checkout -b feature/tu-rama-asignada

# 3. Hacer cambios y guardar
git add .
git commit -m "feat: descripción atómica del componente"

# 4. Subir tu rama a GitHub
git push origin feature/tu-rama-asignada
```

**Nota:** Al terminar, abre una **Pull Request (PR)** apuntando hacia la rama `dev` para coordinar la revisión conjunta con la Scrum Master.

### 5. Líneas Rojas del Desarrollo Visual

#### 🎨 CSS Puro Obligatorio

Queda **completamente prohibido** el uso de utilidades como Tailwind, Bootstrap o Sass.

- Todo el diseño se estructurará con archivos `.css` nativos
- Usar variables globales en `:root`
- Mantener estilos modulares y reutilizables

#### 🔗 Control de Enlaces

Obligatorio declarar los estados `:visited` y `:active` en los enlaces de componentes para anular los colores por defecto del navegador.

```css
a {
  color: var(--color-primary);
}
a:visited {
  color: var(--color-visited);
}
a:active {
  color: var(--color-active);
}
```

#### 📐 Opacidad de Capas

Componentes fijos (`sticky` o `fixed`) deben llevar un fondo sólido de respaldo para evitar solapamientos al hacer scroll.

```css
.navbar {
  position: sticky;
  top: 0;
  background-color: var(--color-background);
  backdrop-filter: blur(10px);
  z-index: 100;
}
```

#### 🌐 Estrategia i18n (Idiomas)

Siguiendo las instrucciones oficiales de gobernanza y las directrices del cliente (Jesús Rivera), la landing page se implementará bajo una estrategia **unilingüe exclusiva en Catalán**.

- **Archivo base:** `src/i18n/ca.json` (Contiene el 100% de los textos unificados)
- **Línea Roja:** Queda **estrictamente prohibido** escribir texto plano (hardcoded) directamente en los componentes de Astro
- Todas las cadenas de texto del layout, navbar, footer y secciones se deben conocer llamando a las claves del archivo de traducción en catalán

---

## 📋 Tablero de Tareas y Sprints

Este espacio detalla la descomposición de los 8 componentes clave de la Landing Page de Red3Conecta (ConnectaDona) y su distribución temporal en 3 Sprints de desarrollo ágil.

### 🗺️ Ciclo de Vida del Proyecto
[Reserva / Backlog] ──> [Listo] ──> [En Curso] ──> [En Revisión] ──> [Hecho (Merged)]

### 🚀 Desglose de Componentes y Responsabilidades

| Componente Astro | Sprint | Asignado a | Criterios de Aceptación (DoD) | Estado |
|---|---|---|---|---|
| **Layout.astro + Base CSS** | Sprint 1 | @AnaBHernandez | Esqueleto semántico HTML5, configuración de variables root (colores crema y marrón) e inicialización del sistema i18n en catalán. | 🟢 HECHO |
| **Navbar.astro** | Sprint 1 | @AnaBHernandez | Menú responsivo fijo (móvil/escritorio), estados `:visited` y `:active` blindados, opacidad de fondo e integración dinámica con los copys de `ca.json`. | 🟢 HECHO |
| **Footer.astro** | Sprint 1 | Cintia (@Zebdon) | Estructura de pie de página modular con créditos institucionales (Factoría F5, Fundació Formació i Treball), enlaces e integración de copys desde el json. | ⚪ POR HACER |
| **Hero.astro** | Sprint 2 | @AnaBHernandez | Sección de impacto principal con imágenes optimizadas, Media Queries y los dos botones interactivos con sus copys: "Participa ara" y "Saber-ne més". | ⚪ POR HACER |
| **About.astro** | Sprint 2 | Cintia (@Zebdon) | Sección explicativa "Per què ConnectaDona" estructurada con un grid limpio, espaciados simétricos, uso de la etiqueta `<blockquote>` y CSS puro. | ⚪ POR HACER |
| **Challenges.astro** | Sprint 2 | @Paula | Bloque visual de las tarjetas de los desafíos del tercer sector. Enfoque UX centrado en lectura cómoda, bordes y sombras con CSS Puro. | ⚪ POR HACER |
| **Ally.astro** | Sprint 2 | @Paula | Sección informativa "ConnectaDona la teva aliada digital", integración de iconos/gráficos descriptivos y transiciones de interacción nativas en CSS. | ⚪ POR HACER |
| **Ecosystem.astro** | Sprint 3 | @Jessica | Contenedor de la red modular de innovación social con la llamada a la acción. Aplicación de estados `:hover` interactivos en botones "Sol·licitar Demo" y "Sumar-se". | ⚪ POR HACER |
| **Partners.astro** | Sprint 3 | @Jessica | Bloque de logotipos colaboradores ("Impulsat per al Tercer Sector") organizado en una rejilla flexible (flex-wrap o Grid) responsiva sin deformación. | ⚪ POR HACER |

### 🧪 Control de Calidad, Flujo de Revisión y Despliegue (QA Global)

#### Gobernanza de Componentes

Cada desarrolladora es dueña absoluta del ciclo de su bloque, asumiendo su maquetación, sus estilos encapsulados en CSS Puro y la integración exclusiva de los copys oficiales en catalán extraídos del diccionario unilingüe (`ca.json`).

#### Rol de Revisora (QA)

Al finalizar un componente, se moverá a la columna **En revisión**. **@Jessica** auditará de manera estricta el cumplimiento de:
- Accesibilidad (WCAG AA)
- Responsive design
- Integración i18n

Antes de autorizar el paso definitivo a la columna **Hecho**.

#### Cierre del Proyecto

Durante el Sprint 3, **@AnaBHernandez** coordinará:
- Resolución de bugs
- Gestión de Pull Requests de `dev` a `main`
- Ejecución del despliegue automático en producción

### 🧪 Guía Metodológica de QA para Perfiles sin Terminal (Sprint 1)

Para garantizar la inclusión técnica en el equipo, los roles de control de calidad que no tengan experiencia previa con Git o terminal ejecutan sus tareas bajo un modelo de auditoría funcional y guiada en texto plano.

#### 1. Modelo de Execution de Tareas de Pruebas

**Documentación:** El/la responsable redacta los criterios de aceptación en un formato de texto plano estructurado (Markdown o documento compartido externo) sin necesidad de interactuar de forma directa con la consola de comandos de Ubuntu.

**Validación del Código (Red Teaming Funcional):** Las revisiones de código de las Pull Requests se realizan mediante sesiones de pantalla compartida asíncronas o síncronas con la Scrum Master, verificando visualmente los cambios directamente sobre el inspector del navegador en el entorno local (`localhost`).

#### 2. Plantilla Estándar del Plan de Pruebas 
# 📋 Plan de Pruebas de Accesibilidad y Calidad

**Sprint:** 1  
**Responsable:** Ana Belén (Scrum Master)  
**Objetivo:** Validar accesibilidad WCAG AA, responsive design e integración i18n en todos los componentes

---

## ✅ Bloque 1: Pruebas Visuales y Responsive

### Prueba 1.1 - Escritorio (100%)
- [ ] Maximizar ventana al 100%
- [ ] Verificar alineación horizontal de menús
- [ ] Comprobar que los contenedores respeten anchuras máximas
- [ ] Validar espaciados y márgenes

### Prueba 1.2 - Móvil (Responsive)
- [ ] Contraer ancho de pantalla (≤375px)
- [ ] Comprobar que bloques horizontales se oculten
- [ ] Verificar que se active menú alternativo (hamburguesa)
- [ ] Validar legibilidad de textos en móvil

---

## ♿ Bloque 2: Accesibilidad (WCAG AA)

### Prueba 2.1 - Estructura Semántica y Atributos
- [ ] Etiquetas ARIA: `aria-label`, `aria-expanded`, `aria-hidden`
- [ ] Imágenes con atributo `alt` descriptivo
- [ ] Iconos decorativos con `aria-hidden="true"`
- [ ] Estructura HTML semántica: `<nav>`, `<main>`, `<footer>`
- [ ] Encabezados en orden jerárquico (`<h1>`, `<h2>`, `<h3>`)

### Prueba 2.2 - Interactividad y Contraste
- [ ] Estados pseudo-clases implementados: `:hover`, `:focus`, `:visited`, `:active`
- [ ] Diseño Tokens de color oficial utilizado
- [ ] Relación de contraste mínima 4.5:1 (texto normal)
- [ ] Relación de contraste mínima 3:1 (elementos grandes)
- [ ] Indicador de focus visible en todos los elementos interactivos

---

## 🌐 Bloque 3: Control de Contenidos e i18n

### Prueba 3.1 - Integración i18n (Catalán)
- [ ] 100% de textos consumidos desde `src/i18n/ca.json`
- [ ] **Cero texto hardcoded** en componentes `.astro`
- [ ] Validar que todas las claves de traducción existan en ca.json
- [ ] Comprobar que los textos se rendericen correctamente en la UI

---

## 📝 Checklist por Componente

Copia esta tabla y completa un plan por cada componente:

| Componente | Escritorio | Móvil | WCAG AA | i18n | Estado |
|---|---|---|---|---|---|
| Navbar.astro | ✅ | ✅ | ✅ | ✅ | 🟢 HECHO |
| Layout.astro | ✅ | ✅ | ✅ | ✅ | 🟢 HECHO |
| Footer.astro | ⏳ | ⏳ | ⏳ | ⏳ | 🟡 EN REVISIÓN |
| Hero.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ PENDIENTE |
| About.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ PENDIENTE |
| Challenges.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ PENDIENTE |
| Ally.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ PENDIENTE |
| Ecosystem.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ PENDIENTE |
| Partners.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ PENDIENTE |

---

**Última actualización:** Junio 2026