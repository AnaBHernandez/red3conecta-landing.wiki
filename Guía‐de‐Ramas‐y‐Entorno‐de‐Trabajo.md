# 🌿 Wiki de Red3Conecta

Espacio centralizado de documentación técnica y organización para el equipo de desarrollo de la Landing Page de Red3Conecta (Factoría F5 / Fundació Formació i Treball / UNADA).

Aquí encontrarás toda la información necesaria para configurar tu entorno, seguir los estándares de código y gestionar las tareas del proyecto de manera coordinada.

---

## 🔗 Índice de Documentación

Selecciona la sección que necesites consultar para trabajar en tus tareas asignadas:

- **[Guía de Ramas y Entorno de Trabajo](#guía-de-ramas-y-entorno-de-trabajo)** — Configuración del repositorio local en Ubuntu/Windows, política de ramas Git Flow, contratos de Props, tokens y estándares visuales.
- **[Tablero de Tareas y Sprints](#tablero-de-tareas-y-sprints)** — Desglose de los 8 componentes de la landing page, asignaciones y criterios de aceptación (DoD).
- **[Política de Trazabilidad](#política-de-trazabilidad-y-gestión-de-documentos)** — Reglas de uso para spec.md, Git Log automatizado y PRODUCT_LOG.md.

---

## 👥 Equipo del Proyecto

| Nombre | Rol Institucional | Responsabilidad en el Sprint |
|---|---|---|
| Paula | Gestora de Proyecto | Coordinación general, plazos de entrega y QA Funcional. |
| Ana Belén | Scrum Master | Facilitadora del equipo, Git, Integración y QA Funcional. |
| Cintia | Desarrolladora Frontend | Maquetación de componentes visuales asignados. |
| Jessica | Desarrolladora Frontend & QA | Maquetación de componentes visuales y Auditoría Técnica WCAG AA. |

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

**Nota:** Al terminar, abre una **Pull Request (PR)** apuntando siempre hacia la rama `dev` para coordinar la revisión conjunta con la Scrum Master.

### 5. 🧩 Coordinación de Props y Contrato de Componentes

Para asegurar el trabajo en equipo y que los bloques encajen limpiamente sin pisar el trabajo de otras compañeras, debemos acordar los nombres de las Props antes de empezar a programar. Cada archivo `.astro` debe documentar sus parámetros aceptados en la cabecera:

```astro
---
// Props esperados por contrato:
// icon: string (emoji o nombre de icono visual)
// title: string (llave de traducción)
// description: string (llave de traducción)
// highlighted?: boolean (opcional, por defecto false)

const { icon, title, description, highlighted = false } = Astro.props;
---
```

La página `src/pages/index.astro` actuará exclusivamente como el punto de unión y ensamblador modular donde se importan y ordenan las secciones desarrolladas:

```astro
---
import Layout from '../layouts/Layout.astro';
import Hero from '../components/Hero.astro';
import ChallengesSection from '../components/ChallengesSection.astro';
import FeaturesSection from '../components/FeaturesSection.astro';
import Footer from '../components/Footer.astro';
---

<Layout>
  <Hero />
  <ChallengesSection />
  <FeaturesSection />
  <Footer />
</Layout>
```

Cada desarrolladora toca únicamente su archivo asignado y el index actúa simplemente como ensamblador para evitar conflictos de código.

### 6. Líneas Rojas del Desarrollo Visual

#### 🎨 CSS Puro Obligatorio

Queda **completamente prohibido** el uso de utilidades como Tailwind, Bootstrap o Sass.

- Todo el diseño se estructurará con archivos `.css` nativos
- Usar variables globales en `:root`
- Mantener estilos modulares y reutilizables

#### 🔤 Tokens de Tipografía Oficiales (Google Fonts)

Se integran de manera estricta las tres familias tipográficas del proyecto en el `:root` global:

```css
:root {
  /* Fuentes oficiales de Red3Conecta */
  --font-primary: 'Montserrat', sans-serif;
  --font-secondary: 'Raleway', sans-serif;
  --font-display: 'Google Sans Flex', sans-serif;
}
```

#### ♻️ Elementos Reciclables Obligatorios (Botones Globales)

Para evitar código duplicado o un diseño inconsistente, cualquier sección que incluya botones debe consumir obligatoriamente estas clases globales inyectadas en `global.css`:

```css
/* Base común de botones reciclables */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-primary);
  font-weight: 600;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.1s ease;
  text-decoration: none;
}

/* Botón Principal (Color Marrón Sólido) */
.btn-primary {
  background-color: var(--color-brand-marron);
  color: var(--color-bg-crema);
}
.btn-primary:hover {
  background-color: var(--color-brand-marron-hover);
}

/* Botón Secundario (Outline / Contorno) */
.btn-secondary {
  background-color: transparent;
  color: var(--color-brand-marron);
  border: 2px solid var(--color-brand-marron);
}
.btn-secondary:hover {
  background-color: var(--color-brand-marron);
  color: var(--color-bg-crema);
}

/* Control táctil/clic */
.btn:active {
  transform: scale(0.98);
}
```

#### 🔗 Control de Enlaces

Obligatorio declarar los estados `:visited` y `:active` en los enlaces:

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

Componentes fijos (`sticky` o `fixed`) deben llevar un fondo sólido de respaldo:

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

Siguiendo las instrucciones oficiales de gobernanza, la landing page se implementará bajo una estrategia **unilingüe exclusiva en Catalán**.

- **Archivo base:** `src/i18n/ca.json` (Contiene el 100% de los textos unificados)
- **Línea Roja:** Queda **estrictamente prohibido** escribir texto plano (hardcoded) directamente en los componentes de Astro
- Todas las cadenas de texto se deben consumir llamando a las claves del archivo de traducción en catalán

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

**Jessica (@jessica)** audita:
- ✅ Etiquetas ARIA + atributos `alt` en imágenes
- ✅ Contraste WCAG AA (mínimo 4.5:1)
- ✅ HTML semántico
- ✅ Código limpio sin comentarios innecesarios

**Bloquea merge si:**
- Hay texto hardcoded (debe estar en `ca.json`)
- Falta accesibilidad
- Usa Tailwind/Bootstrap (prohibido)

---

### Cierre del Proyecto (Sprint 3)

Ana Belén coordina:

| Tarea | Quién |
|---|---|
| Resolver bugs globales | Ana Belén |
| Gestionar PRs dev → main | Ana Belén |
| Despliegue a producción | Ana Belén + CI/CD automático |

---

## 🧪 QA Funcional en Entorno Local

### Modelo de Ejecución

| Actividad | Responsable | Dónde |
|---|---|---|
| **Redactar criterios de validación** | Ana Belén + Paula | Documento compartido |
| **Auditar visualmente componentes** | Ana Belén + Paula | `localhost:4321` (Inspector) |
| **Validar contra Figma** | Ana Belén + Paula | Lado a lado |

---

### 📋 Checklist de Validación por Componente

Copiar y completar para cada componente:

```markdown
## ✅ Validación: [NOMBRE COMPONENTE]

### 1️⃣ Responsive (Escritorio + Móvil)

- [ ] **Escritorio (100%)**: Menús alineados, contenedores respetan max-width
- [ ] **Móvil (≤375px)**: Bloques colapsan, hamburguesa visible, texto legible

### 2️⃣ Accesibilidad (WCAG AA)

- [ ] ARIA: `aria-label`, `aria-expanded`, `aria-hidden` donde corresponde
- [ ] Imágenes: Todo tiene atributo `alt` descriptivo
- [ ] Contraste: Mínimo 4.5:1 (texto normal) / 3:1 (texto grande)
- [ ] Navegación: Tab funciona, `:focus` visible en todos lados
- [ ] Estados: `:hover`, `:focus`, `:visited`, `:active` implementados

### 3️⃣ Contenidos e i18n

- [ ] 100% de textos desde `src/i18n/ca.json`
- [ ] **Cero hardcoded** en archivos `.astro`
- [ ] Textos se renderizan correctamente en UI

### 4️⃣ Código

- [ ] CSS Puro (no Tailwind/Bootstrap/Sass)
- [ ] Variables globales desde `:root`
- [ ] Botones usan clases `.btn`, `.btn-primary`, `.btn-secondary`
- [ ] Sin comentarios metodológicos

### Resultado: ✅ APROBADO / ❌ BLOQUEADO POR...
```

---

## 📋 Política de Trazabilidad

### Tres Capas de Documentación

#### 1️⃣ spec.md — Plano Técnico (Corta vida)

| Aspecto | Detalles |
|---|---|
| **Qué es** | Contrato técnico temporal (máx. 10 líneas) |
| **Vive en** | Rama `dev` local, durante desarrollo |
| **Duración** | Efímera — se elimina al terminar tarea |
| **Propósito** | Guiar paso actual, no guardar histórico |

**Ejemplo:**
```markdown
# spec.md - Navbar Sprint 1

- Menú responsivo fijo (sticky)
- Estados :visited, :active con Design Tokens
- i18n desde ca.json
- Mobile: hamburguesa visible ≤768px
```

#### 2️⃣ Git Log — Histórico Técnico (Automático)

| Aspecto | Detalles |
|---|---|
| **Qué es** | Registro automático de commits |
| **Responsabilidad** | Git lo genera, nosotras escribimos commits semánticos |
| **Regla** | Mensajes claros en terminal, no en código |

**Estándar Conventional Commits:**
```bash
feat: afegit component navbar responsiu
fix: corregit contraste WCAG enlace footer
style: actualitzades variables color
chore: setup astro i npm dependencies
```

#### 3️⃣ PRODUCT_LOG.md — Bitácora Comercial (Acumulativa)

| Aspecto | Detalles |
|---|---|
| **Qué es** | Diario de hitos para stakeholders |
| **Vive en** | Raíz del proyecto |
| **Actualización** | Obligatoria al terminar cada funcionalidad |
| **Lectura** | Paula + Stakeholders (no técnicos) |

**Estructura:**
```markdown
## Sprint 1 - Completado (Jun 01-07)

✅ **Layout + Base CSS**
- Esqueleto semántico HTML5
- Variables color crema/marrón
- i18n catalán activo

✅ **Navbar**
- Responsivo fijo (sticky)
- WCAG AA validado

⏳ **Footer** (En revisión)
- [Descripción de progreso]
```

---

## ⚠️ Líneas Rojas

### Prohibido en Código Visual

❌ Comentarios metodológicos  
❌ Explicaciones de flujos de trabajo  
❌ Textos de gestión interna  
❌ Hardcoded strings (todo en `ca.json`)  
❌ Tailwind / Bootstrap / Sass  

**Solo:** Código limpio + textos desde `src/i18n/ca.json`

---

**Última actualización:** Junio 2026 | **Responsable:** Ana Belén (SM)
