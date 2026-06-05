# 🌿 Wiki de Red3Conecta

Espacio centralizado de documentación técnica y organización para el equipo de desarrollo de la Landing Page de Red3Conecta (Factoría F5 / Fundació Formació i Treball / UNADA).

Aquí encontrarás toda la información necesaria para configurar tu entorno, seguir los estándares de código y gestionar las tareas del proyecto de manera coordinada.

---

## 🔗 Índice de Documentación

- **[Guía de Ramas y Entorno de Trabajo](#guía-de-ramas-y-entorno-de-trabajo)**
- **[Tablero de Tareas y Sprints](#tablero-de-tareas-y-sprints)**
- **[QA Funcional y Política de Trazabilidad](#qa-funcional-en-entorno-local)**
- **[Auditoría de Rendimiento (Yellow Lab Tools)](#-auditoría-de-rendimiento-yellow-lab-tools)**

---

## 👥 Equipo del Proyecto

| Nombre | Rol Institucional | Responsabilidad en el Sprint |
|---|---|---|
| Paula | Gestora de Proyecto | Coordinación general, plazos de entrega y QA Funcional. |
| Ana Belén | Scrum Master | Facilitadora del equipo, Git, Integración, Auditoría de Código y QA Funcional. |
| Cintia | Desarrolladora Frontend | Maquetación de componentes visuales asignados. |
| Jessica | Desarrolladora Frontend | Maquetación de componentes visuales asignados. |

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

## 🌿 Política de Ramas (Git Flow Simplificado)

### Rama Compartida: `landing-page`
- **Origen:** Nace de `dev` al inicio de cada Sprint
- **Propósito:** Una sola rama donde trabaja TODO el equipo
- **Regla de Oro:** Nadie toca `main` ni `dev` directamente

## 📋 Protocolo OBLIGATORIO Antes de Hacer Push

Cada integrante DEBE ejecutar esto en terminal antes de subir código:

```bash
# 1. Traer cambios de compañeras
git pull origin landing-page

# 2. Validar que compila
npm run build

# 3. Testear localmente
npm run dev
# (Abre localhost:3000 y verifica que funciona)

# 4. Si TODO OK, hacer push
git add .
git commit -m "feat: descripción de tu componente"
git push origin landing-page
```

⚠️ **Si `npm run build` falla:** NO hagas push. Resuelve el error en local primero.
⚠️ **Si `npm run dev` muestra error:** NO hagas push. Avisa a Ana Belén.

## Flujo Final (Ana Belén)

Cuando TODAS terminen sus componentes:
```bash
git checkout landing-page
git pull origin landing-page
npm run build
npm run dev
# Verificación final...
git checkout dev
git merge landing-page
git push origin dev
# Luego: merge a main
```

### 3. 📋 Asignación de Ramas por Tarea del Backlog

👩‍💻 Ana Belén (Scrum Master & Integración)

| ID Task | Tarea Oficial del Backlog | Estado / Comando de Consola |
|---|---|---|
| #13 | [TASK] Componente Navbar.astro - Maquetación, Estilos e i18n (Sprint 1) | 🟢 FUSIONADO EN DEV (PR #28) |
| #12 | [TASK] Inicialización del Entorno, Layout.astro y Base CSS (Sprint 1) | 🟢 COMPLETADO EN DEV |
| #18 | [TASK] Diseño del Plan de Pruebas Base y Criterios WCAG AA (Sprint 1) | git checkout -b feature/qa-plan-wcag |
| #19 | [TASK] Componente Hero.astro - Maquetación, Estilos e i18n (Sprint 2) | git checkout -b feature/hero |
| #23 | [TASK] Control de Calidad y Revisión de Secciones Centrales (Sprint 2) | git checkout -b feature/qa-sprint2 |
| #27 | [TASK] Gestión de Integración, Git Merges y Despliegue en Producción (Sprint 3) | git checkout -b feature/git-merge-main |

#### 👩‍💻 Cintia (Desarrolladora Frontend)

| ID Task | Tarea Oficial | Estado / Comando |
|---|---|---|
| #14 | Footer.astro - Sprint 1 | `git checkout -b feature/footer` |
| #20 | About.astro - Sprint 2 | `git checkout -b feature/about` |

#### 👩‍💻 Paula (Gestora de Proyecto & Diseño)

| ID Task | Tarea Oficial | Estado / Comando |
|---|---|---|
| #17 | Figma Assets - Sprint 1 | `git checkout -b feature/figma-assets` |
| #21 | Challenges.astro - Sprint 2 | `git checkout -b feature/challenges` |
| #22 | Ally.astro - Sprint 2 | `git checkout -b feature/ally` |
| #26 | Brand Visual Test - Sprint 3 | `git checkout -b feature/brand-visual-test` |

#### 👩‍💻 Jessica (Desarrolladora Frontend)

| ID Task | Tarea Oficial | Estado / Comando |
|---|---|---|
| #24 | Ecosystem.astro - Sprint 3 | `git checkout -b feature/ecosystem` |
| #25 | Partners.astro - Sprint 3 | `git checkout -b feature/partners` |

**Nota:** Siempre `git checkout dev` + `git pull origin dev` antes de crear tu rama.

### 4. Flujo de Trabajo Diario

```bash
# 1. Actualizar la rama dev
git checkout dev
git pull origin dev

# 2. Crear tu rama de trabajo
git checkout -b feature/tu-rama-asignada

# 3. Hacer cambios y guardar
git add .
git commit -m "feat: descripción atómica del componente"

# 4. Subir tu rama a GitHub
git push origin feature/tu-rama-asignada
```

Al terminar, abre una **Pull Request (PR)** apuntando hacia `dev`.

### 5. 🧩 Coordinación de Props y Contrato de Componentes

Documenta los props esperados en la cabecera de cada archivo `.astro`:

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

**Punto de ensamblaje único:** `src/pages/index.astro` (importa y ordena componentes, nada más).

### 6. Líneas Rojas del Desarrollo Visual

#### 🎨 CSS Puro Obligatorio

❌ **Prohibido:** Tailwind, Bootstrap, Sass  
✅ **Obligatorio:** CSS nativo + variables en `:root` + estilos modulares

#### 🔤 Tokens de Tipografía

```css
:root {
  --font-primary: 'Montserrat', sans-serif;
  --font-secondary: 'Raleway', sans-serif;
  --font-display: 'Google Sans Flex', sans-serif;
}
```

#### ♻️ Botones Globales (Clases Reciclables)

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

#### 🔗 Estados de Enlaces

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

```css
.navbar {
  position: sticky;
  top: 0;
  background-color: var(--color-background);
  backdrop-filter: blur(10px);
  z-index: 100;
}
```

#### 🌐 i18n (Catalán Exclusivo)

- **Archivo base:** `src/i18n/ca.json` (100% de textos)
- **Línea Roja:** ❌ Texto hardcoded en componentes
- ✅ Consumir siempre desde `ca.json`

---

## 📋 Tablero de Tareas y Sprints

### 🗺️ Ciclo de Vida del Proyecto
[Backlog] → [Listo] → [En Curso] → [En Revisión] → [Hecho (Merged)]

### 🚀 Componentes y Estado

| Componente | Sprint | Asignado a | DoD | Estado |
|---|---|---|---|---|
| **Layout.astro + Base CSS** | 1 | Ana Belén | HTML5 semántico, root vars (crema/marrón), i18n catalán | 🟢 HECHO |
| **Navbar.astro** | 1 | Ana Belén | Sticky responsivo, `:visited`/`:active`, dinámica i18n | 🟢 HECHO |
| **Footer.astro** | 1 | Cintia | Modular, créditos oficiales, copys desde json | ⚪ POR HACER |
| **Hero.astro** | 2 | Ana Belén | Imágenes optimizadas, Media Queries, 2 botones i18n | ⚪ POR HACER |
| **About.astro** | 2 | Cintia | Grid limpio, `<blockquote>`, CSS puro | ⚪ POR HACER |
| **Challenges.astro** | 2 | Paula | Tarjetas desafíos, bordes y sombras CSS puro | ⚪ POR HACER |
| **Ally.astro** | 2 | Paula | Iconos/gráficos, transiciones CSS nativas | ⚪ POR HACER |
| **Ecosystem.astro** | 3 | Jessica | Red innovación, botones `:hover` interactivos | ⚪ POR HACER |
| **Partners.astro** | 3 | Jessica | Logotipos colaboradores, grid flexible responsiva | ⚪ POR HACER |

### Cierre del Proyecto (Sprint 3)

| Tarea | Quién | Detalles |
|---|---|---|
| **Resolver bugs globales** | Ana Belén | Auditoría técnica: código limpio, WCAG AA, sin frameworks |
| **Gestionar PRs dev → main** | Ana Belén | Pull Request oficial de cierre |
| **Despliegue a producción** | Ana Belén | CI/CD automático + validación Yellow Lab Tools |
| **Auditoría de rendimiento** | Ana Belén | Yellow Lab Tools (ver sección abajo) |

---

## 🧪 QA Funcional en Entorno Local

### Modelo de Ejecución

| Actividad | Responsable | Dónde |
|---|---|---|
| Redactar criterios de validación | Ana Belén + Paula | Documento compartido |
| Auditar visualmente componentes | Ana Belén + Paula | `localhost:4321` + Inspector |
| Validar contra Figma | Ana Belén + Paula | Lado a lado |

### 📋 Checklist de Validación (por componente)

```markdown
## ✅ Validación: [NOMBRE COMPONENTE]

### 1️⃣ Responsive (Escritorio + Móvil)
- [ ] Escritorio (100%): Menús alineados, contenedores respetan max-width
- [ ] Móvil (≤375px): Bloques colapsan, hamburguesa visible, texto legible

### 2️⃣ Accesibilidad (WCAG AA)
- [ ] ARIA: `aria-label`, `aria-expanded`, `aria-hidden` donde corresponde
- [ ] Imágenes: Todo tiene `alt` descriptivo
- [ ] Contraste: Mínimo 4.5:1 (texto) / 3:1 (texto grande)
- [ ] Navegación: Tab funciona, `:focus` visible
- [ ] Estados: `:hover`, `:focus`, `:visited`, `:active` implementados

### 3️⃣ Contenidos e i18n
- [ ] 100% de textos desde `src/i18n/ca.json`
- [ ] **Cero hardcoded** en archivos `.astro`
- [ ] Textos renderizan correctamente en UI

### 4️⃣ Código
- [ ] CSS Puro (no Tailwind/Bootstrap/Sass)
- [ ] Variables globales desde `:root`
- [ ] Botones usan `.btn`, `.btn-primary`, `.btn-secondary`
- [ ] Sin comentarios metodológicos

### Resultado: ✅ APROBADO / ❌ BLOQUEADO POR...
```

---

## 🚀 Auditoría de Rendimiento: Yellow Lab Tools

### ¿Qué es?

**Yellow Lab Tools** es un analizador web **gratuito** y **open-source** que audita tu página en rendimiento y calidad frontend de forma muy específica.

**Enlace:** https://yellowlab.tools/

### Cómo Usarlo (3 Pasos)

#### Paso 1️⃣ — Desplegar la Página

Asegúrate de que Red3Conecta está publicada en producción:
- URL lista y accesible públicamente
- Ej: `https://red3conecta.com` o similar

#### Paso 2️⃣ — Ir a Yellow Lab Tools

1. Accede a https://yellowlab.tools/
2. Pega el enlace completo de la página en el campo de entrada
3. Haz clic en **"Audit"**

#### Paso 3️⃣ — Revisar el Informe

Yellow Lab Tools te proporciona un **score global** y auditorías específicas:

| Métrica | Qué Audita | Objetivo |
|---|---|---|
| **Page Size** | Tamaño total del DOM y CSS nativo | Minimizar bloat |
| **Requests** | Número de peticiones HTTP | Reducir al mínimo |
| **JavaScript** | Peso y ejecución JS | CSS puro = menos JS |
| **CSS** | Complejidad y cobertura CSS | Código limpio y modular |
| **Speed** | Tiempo de carga | <3s ideal |
| **Best Practices** | Estándares Web | Código semántico |

### Checklist Final (Sprint 3)

Antes de hacer merge a `main`:

- [ ] ✅ Página desplegada en producción
- [ ] ✅ URL funciona correctamente
- [ ] ✅ Pegado enlace en Yellow Lab Tools
- [ ] ✅ **Score global ≥ 90/100**
- [ ] ✅ **Tamaño CSS < 50KB**
- [ ] ✅ **Peticiones HTTP < 20**
- [ ] ✅ **Tiempo de carga < 3s**
- [ ] ✅ **Cero warnings de accesibilidad**
- [ ] ✅ Documento de auditoría guardado en `/docs/YELLOW_LAB_AUDIT.md`

### Documento de Auditoría

Guardar siempre los resultados:

```markdown
# 📊 Auditoría Yellow Lab Tools — Sprint 3

**Fecha:** 04/06/2026  
**URL Auditada:** https://[tu-dominio].com  
**Responsable:** Ana Belén  

## Resultados

| Métrica | Score | Objetivo | ✅/❌ |
|---|---|---|---|
| Global | 94/100 | ≥90 | ✅ |
| Page Size | 45KB | <50KB | ✅ |
| Requests | 15 | <20 | ✅ |
| Speed | 2.8s | <3s | ✅ |
| Best Practices | 95/100 | ≥90 | ✅ |

## Observaciones

- [Notas sobre optimizaciones realizadas]
- [Posibles mejoras futuras]

## Firmado

Ana Belén (Scrum Master) — 04/06/2026
```

---

## 📋 Política de Trazabilidad

### Tres Capas de Documentación

#### 1️⃣ spec.md — Plano Técnico (Corta Vida)

| Aspecto | Detalles |
|---|---|
| **Qué es** | Contrato técnico temporal (máx. 10 líneas) |
| **Vive en** | Rama `dev` local |
| **Duración** | Efímera — se elimina al terminar |
| **Propósito** | Guiar paso actual |

#### 2️⃣ Git Log — Histórico Técnico (Automático)

Mensajes semánticos en terminal:

```bash
feat: afegit component navbar responsiu
fix: corregit contraste WCAG enlace footer
style: actualitzades variables color
chore: setup astro i npm dependencies
```

#### 3️⃣ PRODUCT_LOG.md — Bitácora Comercial (Acumulativa)

Raíz del proyecto, actualizar obligatoriamente al terminar cada funcionalidad:

```markdown
## Sprint 1 - Completado (Jun 01-07)

✅ **Layout + Base CSS**
- Esqueleto semántico HTML5
- Variables color crema/marrón
- i18n catalán activo

✅ **Navbar**
- Responsivo fijo (sticky)
- WCAG AA validado

⏳ **Footer** (Por hacer)
- [Descripción de progreso]
```

---

## ⚠️ Líneas Rojas Finales

### Prohibido en Código Visual

❌ Comentarios metodológicos  
❌ Explicaciones de flujos  
❌ Textos de gestión interna  
❌ Hardcoded strings (todo en `ca.json`)  
❌ Tailwind / Bootstrap / Sass  

### Obligatorio

✅ Código limpio  
✅ Textos desde `src/i18n/ca.json`  
✅ CSS puro nativo  
✅ Variables globales  
✅ WCAG AA cumplido  

---

**Última actualización:** Junio 2026 | **Responsable:** Ana Belén (SM)