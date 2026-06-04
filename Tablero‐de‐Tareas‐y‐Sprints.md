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
| #18 | [TASK] Diseño del Plan de Pruebas Base y Criterios WCAG AA (Sprint 1) | `git checkout -b feature/qa-plan-wcag` |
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