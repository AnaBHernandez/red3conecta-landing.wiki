# 🌿 Wiki de Red3Conecta

Espacio centralizado de documentación técnica y organización para el equipo de desarrollo de la Landing Page de Red3Conecta (Factoría F5 / Fundació Formació i Treball / UNADA).

Aquí encontrarás toda la información necesaria para configurar tu entorno, seguir los estándares de código y gestionar las tareas del proyecto de manera coordinada.

---

## 🔗 Índice de Documentación

- **[Guía de Ramas y Entorno de Trabajo](#guía-de-ramas-y-entorno-de-trabajo)** — Configuración del repositorio local, política de rama compartida `landing-page` y estándares visuales.
- **[Tablero de Tareas y Sprints](#tablero-de-tareas-y-sprints)** — Desglose de los 8 componentes, asignaciones y criterios de aceptación (DoD).

---

## 👥 Equipo del Proyecto

| Nombre | Rol Institucional | Responsabilidad en el Sprint |
|---|---|---|
| Paula | Gestora de Proyecto | Coordinación general y plazos de entrega. |
| Ana Belén | Scrum Master | Facilitadora del equipo, resolución de bloqueos, Git e integración final. |
| Cintia | Desarrolladora Frontend | Maquetación de componentes visuales asignados. |
| Jessica | Desarrolladora Frontend | Maquetación de componentes visuales asignados. |

---

## 💻 Guía de Ramas y Entorno de Trabajo

Bienvenidas al entorno de desarrollo de **Red3Conecta**. Para mantener el repositorio limpio y evitar conflictos, todas debemos seguir estas directrices estrictas.

### 1. Política de Ramas

| Rama | Descripción |
|---|---|
| **main** | Rama sagrada de producción. **PROHIBIDO** hacer commits directos o push aquí. |
| **dev** | Rama de integración donde se unifica el trabajo de los Sprints. |
| **landing-page** | Rama compartida donde trabaja TODO el equipo. Nace de `dev` al inicio de cada Sprint. |

---

### 2. Configuración del Repositorio Local

#### PRIMERA VEZ (todas):

```bash
git clone https://github.com/AnaBHernandez/red3conecta-landing.git
cd red3conecta-landing
git checkout landing-page
npm install
```

#### DESPUÉS DE CLONAR (si ya tienes el repo):

Solo trabajas en `landing-page`. No necesitas hacer nada más.

---

### 3. Flujo de Trabajo (Cintia, Paula, Jessica)

#### ANTES de empezar a trabajar:

```bash
# Verificar que estás en landing-page
git branch

# Si no estás en landing-page:
git checkout landing-page
```

#### MIENTRAS trabajas tu componente:

1. Creas/editas tu componente en `src/components/`
2. Guardas los cambios

#### ANTES de hacer push:

**OBLIGATORIO ejecutar en este orden:**

```bash
# 1. Validar que compila
npm run build

# 2. Testear localmente
npm run dev
# (Abre localhost:3000 en navegador y verifica que funciona)

# 3. Si TODO está OK, hacer push
git add .
git commit -m "feat: descripción breve de tu componente"
git push origin landing-page
```

⚠️ **REGLAS DE ORO:**
- Si `npm run build` falla → **NO hagas push.** Resuelve el error primero.
- Si `npm run dev` muestra error → **NO hagas push.** Avisa a Ana Belén.

**Cuando terminas tu componente: Fin. No haces más cambios en Git.**

---

### 4. Flujo Final (Ana Belén - Scrum Master)

Cuando TODAS terminen sus componentes:

```bash
# 1. Traer todos los cambios
git checkout landing-page
git pull origin landing-page

# 2. Validar que compila
npm run build

# 3. Testear localmente
npm run dev
# (Verificación visual completa de todos los componentes)

# 4. Si TODO está OK, integrar a dev
git checkout dev
git merge landing-page
git push origin dev

# 5. Luego mergear a main (Sprint 3)
git checkout main
git merge dev
git push origin main
```

---

### 5. Líneas Rojas del Desarrollo Visual

#### 🎨 CSS Puro Obligatorio

Queda **completamente prohibido** el uso de Tailwind, Bootstrap o Sass.

- Todo el diseño en archivos `.css` nativos
- Usar variables globales en `:root`
- Mantener estilos modulares y reutilizables

#### 🔗 Control de Enlaces

Obligatorio declarar `:visited` y `:active`:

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

#### 📐 Componentes Fijos

Componentes con `sticky` o `fixed` deben llevar fondo sólido:

```css
.navbar {
  position: sticky;
  top: 0;
  background-color: var(--color-background);
  backdrop-filter: blur(10px);
  z-index: 100;
}
```

#### 🌐 Estrategia i18n (Catalán 100%)

- **Archivo base:** `src/i18n/ca.json`
- **Línea Roja:** **PROHIBIDO texto hardcoded** en componentes
- Todos los textos DEBEN venir desde `ca.json`

---

## 📋 Tablero de Tareas y Sprints

### 🗺️ Ciclo de Vida del Proyecto

[Reserva / Backlog] ──> [Listo] ──> [En Curso] ──> [En Revisión] ──> [Hecho (Merged)]

### 🚀 Desglose de Componentes y Responsabilidades

| Componente Astro | Sprint | Asignado a | Criterios de Aceptación (DoD) | Estado |
|---|---|---|---|---|
| **Layout.astro + Base CSS** | Sprint 1 | @AnaBHernandez | Esqueleto semántico HTML5, variables root (colores crema/marrón), i18n catalán. | 🟢 HECHO |
| **Navbar.astro** | Sprint 1 | @AnaBHernandez | Menú sticky responsivo, `:visited` / `:active`, integración i18n. | 🟢 HECHO |
| **Footer.astro** | Sprint 1 | Cintia | Estructura modular, créditos institucionales, copys desde `ca.json`. | ⚪ POR HACER |
| **Hero.astro** | Sprint 2 | @AnaBHernandez | Imágenes optimizadas, Media Queries, 2 botones interactivos. | ⚪ POR HACER |
| **About.astro** | Sprint 2 | Cintia | Grid limpio, espaciados simétricos, `<blockquote>`, CSS puro. | ⚪ POR HACER |
| **Challenges.astro** | Sprint 2 | @Paula | Tarjetas desafíos, bordes y sombras CSS puro. | ⚪ POR HACER |
| **Ally.astro** | Sprint 2 | @Paula | Iconos/gráficos, transiciones CSS nativas. | ⚪ POR HACER |
| **Ecosystem.astro** | Sprint 3 | @Jessica | Red innovación, botones `:hover` interactivos. | ⚪ POR HACER |
| **Partners.astro** | Sprint 3 | @Jessica | Logotipos colaboradores, grid flexible responsiva. | ⚪ POR HACER |

---

## ✅ Plan de Pruebas de Accesibilidad y Calidad (WCAG AA)

**Sprint:** 1  
**Responsable:** Ana Belén (Scrum Master)  
**Objetivo:** Validar accesibilidad, responsive design e integración i18n

### Bloque 1: Pruebas Visuales y Responsive

- [ ] **Escritorio (100%):** Menús alineados, contenedores respetan max-width, espaciados correctos
- [ ] **Móvil (≤375px):** Bloques colapsan, hamburguesa visible, texto legible

### Bloque 2: Accesibilidad (WCAG AA)

- [ ] Etiquetas ARIA: `aria-label`, `aria-expanded`, `aria-hidden`
- [ ] Imágenes con `alt` descriptivo
- [ ] Estructura semántica: `<nav>`, `<main>`, `<footer>`
- [ ] Encabezados jerárquicos: `<h1>`, `<h2>`, `<h3>`
- [ ] Estados: `:hover`, `:focus`, `:visited`, `:active`
- [ ] Contraste mínimo 4.5:1 (texto normal) / 3:1 (elementos grandes)
- [ ] Indicador de focus visible en elementos interactivos

### Bloque 3: Contenidos e i18n

- [ ] 100% de textos desde `src/i18n/ca.json`
- [ ] **Cero hardcoded** en componentes `.astro`
- [ ] Todas las claves existen en `ca.json`
- [ ] Textos renderizan correctamente

### Checklist por Componente

| Componente | Escritorio | Móvil | WCAG AA | i18n | Estado |
|---|---|---|---|---|---|
| Navbar.astro | ✅ | ✅ | ✅ | ✅ | 🟢 HECHO |
| Layout.astro | ✅ | ✅ | ✅ | ✅ | 🟢 HECHO |
| Footer.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ POR HACER |
| Hero.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ POR HACER |
| About.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ POR HACER |
| Challenges.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ POR HACER |
| Ally.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ POR HACER |
| Ecosystem.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ POR HACER |
| Partners.astro | ⬜ | ⬜ | ⬜ | ⬜ | ⚪ POR HACER |

---

**Última actualización:** Junio 2026 | **Responsable:** Ana Belén (Scrum Master)