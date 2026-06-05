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
| Jessica | Desarrolladora Frontend & QA | Maquetación de componentes visuales asignados. |

---

## 💻 Guía de Ramas y Entorno de Trabajo

Bienvenidas al entorno de desarrollo de **Red3Conecta**. Para mantener el repositorio limpio y evitar conflictos de código, todas debemos seguir estas directrices estrictas.

### 1. Configuración del Repositorio Local

#### PRIMERA VEZ (todas):
```bash
git clone https://github.com/AnaBHernandez/red3conecta-landing.git
cd red3conecta-landing
git checkout landing-page
npm install
```

#### FLUJO DE TRABAJO (Cintia, Paula, Jessica):
1. Trabajar tu componente
2. `npm run build` + `npm run dev` (verificar localmente)
3. `git push origin landing-page`
4. **Fin.** No haces más pull.

#### FLUJO FINAL (Ana Belén - Scrum Master):
```bash
git pull origin landing-page
npm run build
npm run dev
# Verificación completa...
git checkout dev
git merge landing-page
git push origin dev
```
### 2. Política de Ramas (Git Flow Simplificado)

| Rama | Descripción |
|---|---|
| **main** | Rama sagrada de producción. **PROHIBIDO** hacer commits directos o push aquí. |
| **dev** | Rama de integración donde se unifica el trabajo de los Sprints. |
| landing-page | Rama compartida donde trabaja TODO el equipo. Nace de `dev` al inicio de cada Sprint. |

### 3. 📋 Asignación de Ramas por Tarea del Backlog
### 🌿 Rama Compartida: `landing-page`

Todas las tareas se trabajan en la **misma rama compartida**: `landing-page`

**Comandos iniciales (Solo Ana - una sola vez):**
```bash
git checkout dev
git pull origin dev
git checkout -b landing-page
git push -u origin landing-page
```

**Para el resto del equipo:**
```bash
git fetch origin
git checkout landing-page
```


### 4. Flujo de Trabajo Diario

## 4. Protocolo OBLIGATORIO Antes de Hacer Push

**ANTES de subir cualquier código, CADA integrante DEBE ejecutar:**

```bash
# 1. Traer cambios de compañeras
git pull origin landing-page

# 2. Validar que compila
npm run build

# 3. Testear localmente
npm run dev
# (Abre localhost:3000 en navegador y verifica que funciona)

# 4. Si TODO está OK, hacer push
git add .
git commit -m "feat: descripción breve de tu componente"
git push origin landing-page
```

⚠️ **REGLAS DE ORO:**
- Si `npm run build` falla → NO hagas push. Resuelve el error primero.
- Si `npm run dev` muestra error → NO hagas push. Avisa a Ana Belén.
- Siempre haz `git pull` ANTES de push (evita conflictos).

## 5. Flujo Final (Ana Belén - Verificación)

Cuando TODAS terminen sus componentes:

```bash
git checkout landing-page
git pull origin landing-page
npm run build
npm run dev
# Verificación visual completa...

# Si TODO OK:
git checkout dev
git merge landing-page
git push origin dev

# Luego merge a main (Sprint 3)
git checkout main
git merge dev
git push origin main
```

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