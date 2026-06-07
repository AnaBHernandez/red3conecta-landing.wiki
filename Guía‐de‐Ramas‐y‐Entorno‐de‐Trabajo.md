<html><head></head><body><h1>🌿 Wiki de Red3Conecta — Landing Page</h1>
<p>Espacio centralizado de documentación técnica y organización para el equipo de desarrollo de la Landing Page de Red3Conecta (Factoría F5 / Fundació Formació i Treball / UNADA).</p>
<p>Este documento es de <strong>obligado cumplimiento</strong> para todos los miembros del equipo. Su objetivo es garantizar la consistencia del código, la accesibilidad y el flujo de integración ágil.</p>
<hr>
<h2>🔗 Índice de Documentación</h2>
<ul>
<li><a href="https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-equipo-del-proyecto">Equipo del Proyecto</a></li>
<li><a href="https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-gu%C3%ADa-de-ramas-y-entorno-de-trabajo">Guía de Ramas y Entorno de Trabajo</a></li>
<li><a href="https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-l%C3%ADneas-rojas-del-desarrollo-visual">Líneas Rojas del Desarrollo Visual</a></li>
<li><a href="https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-tablero-de-tareas-y-sprints">Tablero de Tareas y Sprints</a></li>
<li><a href="https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-qa-funcional-en-entorno-local">QA Funcional en Entorno Local</a></li>
<li><a href="https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-auditor%C3%ADa-de-rendimiento-yellow-lab-tools">Auditoría de Rendimiento — Yellow Lab Tools</a></li>
<li><a href="https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-pol%C3%ADtica-de-trazabilidad">Política de Trazabilidad</a></li>
</ul>
<hr>
<h2>👥 Equipo del Proyecto</h2>

Nombre | Rol | Responsabilidad en el Sprint
-- | -- | --
Paula | Gestora de Proyecto | Coordinación general, plazos de entrega y QA Funcional.
Ana Belén | Scrum Master | Facilitadora del equipo, control del flujo Git, integración, auditoría de código y QA Funcional.
Cintia | Desarrolladora Frontend | Maquetación de componentes visuales asignados (@Zebdon).
Jessica | Desarrolladora Frontend | Maquetación de componentes visuales asignados e i18n en catalán.


<h3>2. Git Log — Histórico Técnico (Automático)</h3>
<p>No se escribe a mano qué archivos cambiaron. Git lo registra mediante mensajes de commit semánticos:</p>
<pre><code class="language-bash">feat: afegit component navbar responsiu
fix: corregit contrast WCAG enllaç footer
style: actualitzades variables de color
chore: setup astro i dependències npm
</code></pre>
<h3>3. <code>PRODUCT_LOG.md</code> — Bitácora Comercial (Acumulativa)</h3>
<p>Ubicado en la raíz del proyecto. Se actualiza obligatoriamente al finalizar cada funcionalidad para que Paula y los stakeholders comprendan la evolución del producto sin necesidad de leer código.</p>
<pre><code class="language-markdown">## Sprint 1 — Completado (Jun 01–07)

✅ Layout + Base CSS
- Esqueleto semántico HTML5
- Variables de color crema/marrón
- i18n catalán activo

✅ Navbar
- Sticky responsivo
- WCAG AA validado

⏳ Footer (Por hacer)
</code></pre>
<hr>
<h2>⚠️ Líneas Rojas Finales</h2>
<h3>Prohibido en el Código Visual</h3>
<p>❌ Comentarios metodológicos o explicaciones de flujo
❌ Textos de gestión interna
❌ Texto hardcoded (todo va en <code>src/i18n/ca.json</code>)
❌ Tailwind, Bootstrap o Sass</p>
<h3>Obligatorio en Todo Momento</h3>
<p>✅ Código limpio y semántico
✅ Textos exclusivamente desde <code>src/i18n/ca.json</code>
✅ CSS nativo puro con variables globales
✅ WCAG AA cumplido en todos los componentes</p>
<hr>
<h2>🔗 Referencias Oficiales</h2>
<ul>
<li><a href="https://developer.mozilla.org/">MDN Web Docs</a> — Desarrollo semántico e i18n con Astro nativo</li>
<li><a href="https://www.w3.org/WAI/">W3C — Web Accessibility Initiative</a> — Estándar WCAG AA</li>
<li><a href="https://docs.github.com/es/communities/documenting-your-project-with-wikis/about-wikis">GitHub Communities — Wikis</a> — Gobernanza y documentación de repositorios</li>
</ul>
<hr>
<p><strong>Última actualización:</strong> Junio 2026 | <strong>Responsable:</strong> Ana Belén Hernández (Scrum Master)</p></body></html># 🌿 Wiki de Red3Conecta — Landing Page

Espacio centralizado de documentación técnica y organización para el equipo de desarrollo de la Landing Page de Red3Conecta (Factoría F5 / Fundació Formació i Treball / UNADA).

Este documento es de **obligado cumplimiento** para todos los miembros del equipo. Su objetivo es garantizar la consistencia del código, la accesibilidad y el flujo de integración ágil.

---

## 🔗 Índice de Documentación

- [[Equipo del Proyecto](https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-equipo-del-proyecto)](#-equipo-del-proyecto)
- [[Guía de Ramas y Entorno de Trabajo](https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-gu%C3%ADa-de-ramas-y-entorno-de-trabajo)](#-guía-de-ramas-y-entorno-de-trabajo)
- [[Líneas Rojas del Desarrollo Visual](https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-l%C3%ADneas-rojas-del-desarrollo-visual)](#-líneas-rojas-del-desarrollo-visual)
- [[Tablero de Tareas y Sprints](https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-tablero-de-tareas-y-sprints)](#-tablero-de-tareas-y-sprints)
- [[QA Funcional en Entorno Local](https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-qa-funcional-en-entorno-local)](#-qa-funcional-en-entorno-local)
- [[Auditoría de Rendimiento — Yellow Lab Tools](https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-auditor%C3%ADa-de-rendimiento-yellow-lab-tools)](#-auditoría-de-rendimiento-yellow-lab-tools)
- [[Política de Trazabilidad](https://claude.ai/chat/8971b7cf-0ae3-4ced-a779-3d20df2f3647#-pol%C3%ADtica-de-trazabilidad)](#-política-de-trazabilidad)

---

## 👥 Equipo del Proyecto

| Nombre | Rol | Responsabilidad en el Sprint |
|---|---|---|
| **Paula** | Gestora de Proyecto | Coordinación general, plazos de entrega y QA Funcional. |
| **Ana Belén** | Scrum Master | Facilitadora del equipo, control del flujo Git, integración, auditoría de código y QA Funcional. |
| **Cintia** | Desarrolladora Frontend | Maquetación de componentes visuales asignados (`@Zebdon`). |
| **Jessica** | Desarrolladora Frontend | Maquetación de componentes visuales asignados e i18n en catalán. |

**Ecosistema de orquestación IA:**

| Agente | Función |
|---|---|
| **Gemini** (Nube) | Arquitecto Senior. Validación de lógica, revisión de specs y Red Teaming. |
| **Claude** (Nube) | Especialista en refactorización, optimización de layouts y cumplimiento WCAG AA. |
| **Ollama** (Local) | Ejecutor atómico para autocompletado local y ahorro de tokens en la nube. |

---

## 💻 Guía de Ramas y Entorno de Trabajo

### 1. Política de Ramas

| Rama | Descripción |
|---|---|
| `main` | Rama sagrada de producción. **PROHIBIDO** hacer commits directos o push aquí. |
| `dev` | Rama de integración donde se unifica el trabajo de los Sprints. |
| `landing-page` | Rama compartida activa. Aquí trabaja **todo el equipo**. Nace de `dev` al inicio de cada Sprint. |

> ⚠️ Solo se trabaja en `landing-page`. No se hacen commits directos ni a `main` ni a `dev`.

---

### 2. Configuración del Repositorio Local

**Primera vez (todas):**

```bash
git clone https://github.com/AnaBHernandez/red3conecta-landing.git
cd red3conecta-landing
git checkout landing-page
npm install
```

**Después de clonar (si ya tienes el repo):**

```bash
git checkout landing-page
git pull origin landing-page
```

---

### 3. Flujo de Trabajo Diario (Cintia, Paula, Jessica)

**Mientras trabajas tu componente** — en VS Code:

1. Crea o edita tu componente en `src/components/TuComponente.astro`
2. Añade estilos CSS puro en `<style>` dentro del archivo
3. Añade textos en `src/i18n/ca.json` (catalán exclusivo)
4. Guarda los cambios

**Antes de hacer push (OBLIGATORIO):**

```bash
# 1. Validar que compila sin errores
npm run build

# 2. Verificar visualmente en el navegador
npm run dev
# Abre http://localhost:4321 — verifica que el componente se vea correctamente

# 3. Si TODO está OK, hacer push
git add .
git commit -m "feat: descripción breve de tu componente"
git push origin landing-page
```

**Reglas de oro:**

- Si `npm run build` falla → **NO hagas push.** Corrige el error primero.
- Si `npm run dev` muestra error → **NO hagas push.** Avisa a Ana Belén.
- Si todo compila y se ve bien → **Fin. No hagas más cambios en Git.**

---

### 4. Flujo de Integración (Ana Belén — Scrum Master)

Cuando todas las compañeras hayan terminado sus componentes:

```bash
# 1. Descargar todos los cambios de landing-page
git checkout landing-page
git pull origin landing-page

# 2. Validar que compila
npm run build

# 3. Verificar visualmente todos los componentes
npm run dev
# Abre http://localhost:4321

# 4. Si TODO está OK, integrar a dev
git checkout dev
git merge landing-page
git push origin dev

# 5. Al cierre del Sprint 3 — merge a main
git checkout main
git merge dev
git push origin main
```

---

### 5. Contrato de Props por Componente

Documenta los props esperados en la cabecera de cada archivo `.astro`:

```astro
---
// Props esperados por contrato:
// icon: string (emoji o nombre de icono visual)
// title: string (llave de traducción desde ca.json)
// description: string (llave de traducción desde ca.json)
// highlighted?: boolean (opcional, por defecto false)

const { icon, title, description, highlighted = false } = Astro.props;
---
```

**Punto de ensamblaje único:** `src/pages/index.astro` — importa y ordena componentes. Nada más.

---

## 🛑 Líneas Rojas del Desarrollo Visual

### CSS Puro Obligatorio

❌ Prohibido: Tailwind, Bootstrap, Sass
✅ Obligatorio: CSS nativo + variables globales en `:root` + estilos modulares encapsulados

### Tokens de Tipografía

```css
:root {
  --font-primary: 'Montserrat', sans-serif;
  --font-secondary: 'Raleway', sans-serif;
  --font-display: 'Google Sans Flex', sans-serif;
}
```

### Botones Globales (Clases Reciclables)

```css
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
}

.btn-primary {
  background-color: var(--color-brand-marron);
  color: var(--color-bg-crema);
}
.btn-primary:hover {
  background-color: var(--color-brand-marron-hover);
}

.btn-secondary {
  background-color: transparent;
  color: var(--color-brand-marron);
  border: 2px solid var(--color-brand-marron);
}
.btn-secondary:hover {
  background-color: var(--color-brand-marron);
  color: var(--color-bg-crema);
}

.btn:active {
  transform: scale(0.98);
}
```

### Control de Estados en Enlaces

En **todos** los componentes con enlaces `<a>`, es obligatorio declarar `:visited` y `:active` para evitar que el navegador aplique sus colores por defecto (azul/morado del sistema):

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

### Componentes con Posición Fija o Sticky

Cualquier elemento con `position: sticky` o `fixed` debe llevar fondo sólido opaco y sombra para impedir el solapamiento visual del contenido inferior al hacer scroll:

```css
.navbar {
  position: sticky;
  top: 0;
  background-color: #ffffff;
  backdrop-filter: blur(10px);
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
  z-index: 100;
}
```

### Estrategia i18n — Catalán Exclusivo

Por decisión unánime del equipo (validada por Jesús Rivera), la landing se maqueta **exclusivamente en catalán**.

- **Archivo base:** `src/i18n/ca.json` — contiene el 100% de los textos
- ❌ Prohibido escribir texto hardcoded en archivos `.astro`
- ✅ Obligatorio consumir todos los textos desde `ca.json`

### Layouts de Astro

Al ser una landing page de sección única (SPA), **se prescinde por completo de la carpeta `src/layouts/`**. El archivo `src/pages/index.astro` actúa como el chasis HTML5 directo.

---

## 📋 Tablero de Tareas y Sprints

### Ciclo de Vida del Proyecto

```
[Backlog] → [Listo] → [En Curso] → [En Revisión] → [Hecho (Merged)]
```

### Desglose de Componentes

| Componente | Sprint | Asignado a | Criterios de Aceptación (DoD) | Estado |
|---|---|---|---|---|
| `Layout.astro` + Base CSS | 1 | Ana Belén | HTML5 semántico, variables `:root` (crema/marrón), i18n catalán activo | 🟢 HECHO |
| `Navbar.astro` | 1 | Ana Belén | Sticky responsivo, `:visited`/`:active`, i18n dinámico | 🟢 HECHO |
| `Footer.astro` | 1 | Cintia | Estructura modular, créditos institucionales, textos desde `ca.json` | ⚪ POR HACER |
| `Hero.astro` | 2 | Ana Belén | Imágenes optimizadas, Media Queries, 2 botones interactivos i18n | ⚪ POR HACER |
| `About.astro` | 2 | Cintia | Grid limpio, `<blockquote>`, CSS puro | ⚪ POR HACER |
| `Challenges.astro` | 2 | Paula | Tarjetas de desafíos, bordes y sombras CSS puro | ⚪ POR HACER |
| `Ally.astro` | 2 | Paula | Iconos y gráficos, transiciones CSS nativas | ⚪ POR HACER |
| `Impact.astro` | 2 | Paula | KPIs visuales: +200 usuàries, +23 entitats, −50% temps, +30% autonomia, 9+ ciclos, SROI 3,5:1–5:1. Tarjetas responsivas, i18n | ⚪ POR HACER |
| `Ecosystem.astro` | 3 | Jessica | Red de innovación, botones `:hover` interactivos | ⚪ POR HACER |
| `Partners.astro` | 3 | Jessica | Logotipos colaboradores, grid flexible responsivo | ⚪ POR HACER |

### Tareas de Cierre — Sprint 3

| Tarea | Responsable | Detalle |
|---|---|---|
| Resolver bugs globales | Ana Belén | Auditoría técnica: código limpio, WCAG AA, sin frameworks |
| Gestionar PRs `dev → main` | Ana Belén | Pull Request oficial de cierre |
| Despliegue a producción | Ana Belén | CI/CD automático + validación Yellow Lab Tools |
| Auditoría de rendimiento | Ana Belén | Yellow Lab Tools (ver sección correspondiente) |
| Gestión de recursos de marca | Paula | Assets Figma optimizados y testeo visual |

---

## 🧪 QA Funcional en Entorno Local

### Modelo de Ejecución

| Actividad | Responsable | Dónde |
|---|---|---|
| Redactar criterios de validación | Ana Belén + Paula | Documento compartido |
| Auditar visualmente componentes | Ana Belén + Paula | `localhost:4321` + Inspector de navegador |
| Validar contra Figma | Ana Belén + Paula | Lado a lado |

### Checklist de Validación por Componente

```markdown
## ✅ Validación: [NOMBRE DEL COMPONENTE]

### 1. Responsive (Escritorio + Móvil)
- [ ] Escritorio (100%): menús alineados, contenedores respetan max-width
- [ ] Móvil (≤375px): bloques colapsan, hamburguesa visible, texto legible

### 2. Accesibilidad (WCAG AA)
- [ ] ARIA: `aria-label`, `aria-expanded`, `aria-hidden` donde corresponde
- [ ] Imágenes: atributo `alt` descriptivo en todas
- [ ] Contraste: mínimo 4.5:1 (texto normal) / 3:1 (texto grande)
- [ ] Navegación por teclado: Tab funciona, `:focus` visible
- [ ] Estados: `:hover`, `:focus`, `:visited`, `:active` implementados

### 3. Contenidos e i18n
- [ ] 100% de textos desde `src/i18n/ca.json`
- [ ] Cero hardcoded en archivos `.astro`
- [ ] Textos renderizan correctamente en la UI

### 4. Código
- [ ] CSS puro (sin Tailwind / Bootstrap / Sass)
- [ ] Variables globales desde `:root`
- [ ] Botones usan `.btn`, `.btn-primary`, `.btn-secondary`
- [ ] Sin comentarios metodológicos en el código visual

### Resultado: ✅ APROBADO / ❌ BLOQUEADO POR...
```

---

## 🚀 Auditoría de Rendimiento — Yellow Lab Tools

**Yellow Lab Tools** es un analizador web gratuito y open-source que audita rendimiento y calidad frontend.

🔗 https://yellowlab.tools/

### Cómo Usarlo

1. Despliega Red3Conecta en producción con URL pública accesible.
2. Accede a https://yellowlab.tools/
3. Pega la URL completa y haz clic en **"Audit"**.

### Métricas Objetivo

| Métrica | Qué Audita | Objetivo |
|---|---|---|
| Page Size | Tamaño total del DOM y CSS | Minimizar bloat |
| Requests | Número de peticiones HTTP | < 20 |
| JavaScript | Peso y ejecución JS | Mínimo (CSS puro = menos JS) |
| CSS | Complejidad y cobertura | Código limpio y modular |
| Speed | Tiempo de carga | < 3s |
| Best Practices | Estándares web | ≥ 90/100 |

### Checklist Final — Sprint 3

- [ ] Página desplegada en producción con URL funcional
- [ ] Score global ≥ 90/100
- [ ] Tamaño CSS < 50 KB
- [ ] Peticiones HTTP < 20
- [ ] Tiempo de carga < 3s
- [ ] Cero warnings de accesibilidad
- [ ] Documento de auditoría guardado en `/docs/YELLOW_LAB_AUDIT.md`

### Plantilla del Documento de Auditoría

```markdown
# 📊 Auditoría Yellow Lab Tools — Sprint 3

**Fecha:**
**URL Auditada:**
**Responsable:** Ana Belén (Scrum Master)

## Resultados

| Métrica | Score | Objetivo | Estado |
|---|---|---|---|
| Global | | ≥ 90/100 | |
| Page Size | | < 50 KB | |
| Requests | | < 20 | |
| Speed | | < 3s | |
| Best Practices | | ≥ 90/100 | |

## Observaciones
- [Optimizaciones realizadas]
- [Posibles mejoras futuras]

## Firmado
Ana Belén (Scrum Master) —
```

---

## 📋 Política de Trazabilidad

El equipo aplica una separación estricta en tres capas de documentación:

### 1. `spec.md` — Plano Técnico (Corta Duración)

| Aspecto | Detalle |
|---|---|
| Qué es | Contrato técnico temporal de máximo 10 líneas |
| Dónde vive | Rama `dev` local, durante el desarrollo activo |
| Duración | Efímero — se elimina al terminar la funcionalidad |
| Propósito | Guiar exclusivamente el micro-paso actual |

### 2. Git Log — Histórico Técnico (Automático)

No se escribe a mano qué archivos cambiaron. Git lo registra mediante mensajes de commit semánticos:

```bash
feat: afegit component navbar responsiu
fix: corregit contrast WCAG enllaç footer
style: actualitzades variables de color
chore: setup astro i dependències npm
```

### 3. `PRODUCT_LOG.md` — Bitácora Comercial (Acumulativa)

Ubicado en la raíz del proyecto. Se actualiza obligatoriamente al finalizar cada funcionalidad para que Paula y los stakeholders comprendan la evolución del producto sin necesidad de leer código.

```markdown
## Sprint 1 — Completado (Jun 01–07)

✅ Layout + Base CSS
- Esqueleto semántico HTML5
- Variables de color crema/marrón
- i18n catalán activo

✅ Navbar
- Sticky responsivo
- WCAG AA validado

⏳ Footer (Por hacer)
```

---

## ⚠️ Líneas Rojas Finales

### Prohibido en el Código Visual

❌ Comentarios metodológicos o explicaciones de flujo
❌ Textos de gestión interna
❌ Texto hardcoded (todo va en `src/i18n/ca.json`)
❌ Tailwind, Bootstrap o Sass

### Obligatorio en Todo Momento

✅ Código limpio y semántico
✅ Textos exclusivamente desde `src/i18n/ca.json`
✅ CSS nativo puro con variables globales
✅ WCAG AA cumplido en todos los componentes

---

## 🔗 Referencias Oficiales

- [[MDN Web Docs](https://developer.mozilla.org/)](https://developer.mozilla.org/) — Desarrollo semántico e i18n con Astro nativo
- [[W3C — Web Accessibility Initiative](https://www.w3.org/WAI/)](https://www.w3.org/WAI/) — Estándar WCAG AA
- [[GitHub Communities — Wikis](https://docs.github.com/es/communities/documenting-your-project-with-wikis/about-wikis)](https://docs.github.com/es/communities/documenting-your-project-with-wikis/about-wikis) — Gobernanza y documentación de repositorios

---

**Última actualización:** Junio 2026 | **Responsable:** Ana Belén Hernández (Scrum Master)