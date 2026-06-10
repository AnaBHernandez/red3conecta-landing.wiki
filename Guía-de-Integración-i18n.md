# 🌐 i18n — Guía Completa por Componente

Cada estudiante copia su sección y sigue los pasos.

---

## 👤 CINTIA

### About.astro (Sprint 2 #20)

#### PASO 1: Copia los Textos de tu Componente

Abre `src/components/About.astro` y busca estos textos:
"Innovació Social Aplicada"
"Per què neix Red3Conecta?"
"Creiem que el tercer sector mereix una infraestructura digital creada específicament per a les seves necessitats."
"Red3Conecta vol facilitar la col·laboració entre entitats, professionals i persones usuàries mitjançant eines compartides."
"El nostre objectiu és reduir el temps dedicat a tasques administratives i augmentar el temps d'atenció a les persones."

#### PASO 2: Pega en `src/i18n/ca.json`

Abre `src/i18n/ca.json` y agrega:

```json
{
  "about": {
    "badge": "Innovació Social Aplicada",
    "title": "Per què neix Red3Conecta?",
    "text1": "Creiem que el tercer sector mereix una infraestructura digital creada específicament per a les seves necessitats.",
    "text2": "Red3Conecta vol facilitar la col·laboració entre entitats, professionals i persones usuàries mitjançant eines compartides.",
    "text3": "El nostre objectiu és reduir el temps dedicat a tasques administratives i augmentar el temps d'atenció a les persones."
  }
}
```

Guarda: Ctrl+S

#### PASO 3: Importa en tu Componente

En `src/components/About.astro`, al inicio agrega:

```astro
---
import t from "../i18n/ca.json";
---
```

#### PASO 4: Reemplaza los Textos

En tu componente, reemplaza:

```astro
<!-- ❌ ANTES -->
<span class="badge">Innovació Social Aplicada</span>

<!-- ✅ DESPUÉS -->
<span class="badge">{t.about.badge}</span>
```

```astro
<!-- ❌ ANTES -->
<h2>Per què neix Red3Conecta?</h2>

<!-- ✅ DESPUÉS -->
<h2>{t.about.title}</h2>
```

```astro
<!-- ❌ ANTES -->
<p>Creiem que el tercer sector mereix...</p>

<!-- ✅ DESPUÉS -->
<p>{t.about.text1}</p>
```

```astro
<!-- ❌ ANTES -->
<p>Red3Conecta vol facilitar...</p>

<!-- ✅ DESPUÉS -->
<p>{t.about.text2}</p>
```

```astro
<!-- ❌ ANTES -->
<p>El nostre objectiu és reduir...</p>

<!-- ✅ DESPUÉS -->
<p>{t.about.text3}</p>
```

#### PASO 5: Verifica

```bash
npm run dev
```

Abre `http://localhost:4321` y verifica que los textos aparecen correctamente.

---

### Footer.astro (Sprint 1 #14)

#### PASO 1: Copia los Textos

Busca en tu `Footer.astro`:
Textos de créditos
Textos de derechos
Textos de enlaces

#### PASO 2: Pega en `ca.json`

```json
{
  "footer": {
    "credits": "Factoría F5, Fundació Formació i Treball, UNADA",
    "copyright": "© 2026 Red3Conecta",
    "link1": "Sobre nosotros",
    "link2": "Contacto"
  }
}
```

#### PASO 3: Importa

```astro
---
import t from "../i18n/ca.json";
---
```

#### PASO 4: Reemplaza

```astro
<!-- ❌ ANTES -->
<p>Factoría F5, Fundació Formació i Treball, UNADA</p>

<!-- ✅ DESPUÉS -->
<p>{t.footer.credits}</p>
```

```astro
<!-- ❌ ANTES -->
<p>© 2026 Red3Conecta</p>

<!-- ✅ DESPUÉS -->
<p>{t.footer.copyright}</p>
```

#### PASO 5: Verifica

```bash
npm run dev
```

---

## 👤 PAULA

### Sectionfour.astro (Sprint 2 #22)

#### PASO 1: Copia los Textos

Busca en `Sectionfour.astro` todos los títulos y descripciones.

#### PASO 2: Pega en `ca.json`

```json
{
  "sectionfour": {
    "title": "Tu título aquí",
    "subtitle": "Tu subtítulo",
    "item1Title": "Título item 1",
    "item1Desc": "Descripción item 1",
    "item2Title": "Título item 2",
    "item2Desc": "Descripción item 2"
  }
}
```

#### PASO 3: Importa

```astro
---
import t from "../i18n/ca.json";
---
```

#### PASO 4: Reemplaza

```astro
<!-- ❌ ANTES -->
<h2>Tu título aquí</h2>

<!-- ✅ DESPUÉS -->
<h2>{t.sectionfour.title}</h2>
```

```astro
<!-- ❌ ANTES -->
<h3>Título item 1</h3>
<p>Descripción item 1</p>

<!-- ✅ DESPUÉS -->
<h3>{t.sectionfour.item1Title}</h3>
<p>{t.sectionfour.item1Desc}</p>
```

Y así con todos los items.

#### PASO 5: Verifica

```bash
npm run dev
```

---

### Sectionfive.astro (Sprint 2 #21)

#### PASO 1: Copia los Textos

Busca el título y descripción en `Sectionfive.astro`.

#### PASO 2: Pega en `ca.json`

```json
{
  "sectionfive": {
    "title": "Tu título aquí",
    "intro": "Tu introducción aquí",
    "description": "Descripción completa"
  }
}
```

#### PASO 3: Importa

```astro
---
import t from "../i18n/ca.json";
---
```

#### PASO 4: Reemplaza

```astro
<!-- ❌ ANTES -->
<h2>Tu título aquí</h2>

<!-- ✅ DESPUÉS -->
<h2>{t.sectionfive.title}</h2>
```

```astro
<!-- ❌ ANTES -->
<p>Tu introducción aquí</p>

<!-- ✅ DESPUÉS -->
<p>{t.sectionfive.intro}</p>
```

#### PASO 5: Verifica

```bash
npm run dev
```

---

### Sectionsix.astro (Sprint 2 #29)

#### PASO 1: Copia los Textos

Busca:
"No mesurem intencions. Mesurem resultats."
"Red3Conecta s'avalua amb indicadors reals..."

#### PASO 2: Pega en `ca.json`

```json
{
  "sectionsix": {
    "title": "No mesurem intencions. Mesurem resultats.",
    "intro": "Red3Conecta s'avalua amb indicadors reals, des del primer dia de pilotatge. L'impacte es mesura en temps recuperat, derivacions millorades i persones millor ateses."
  }
}
```

#### PASO 3: Importa

```astro
---
import t from "../i18n/ca.json";
---
```

#### PASO 4: Reemplaza

```astro
<!-- ❌ ANTES -->
<h2>No mesurem intencions. Mesurem resultats.</h2>

<!-- ✅ DESPRÉS -->
<h2>{t.sectionsix.title}</h2>
```

```astro
<!-- ❌ ANTES -->
<p>Red3Conecta s'avalua amb indicadors reals...</p>

<!-- ✅ DESPUÉS -->
<p>{t.sectionsix.intro}</p>
```

#### PASO 5: Verifica

```bash
npm run dev
```

---

## 👤 JESSICA

### Sectionseven.astro (Sprint 3 #24)

#### PASO 1: Copia los Textos

Busca títulos, subtítulos y descripciones en tu componente.

#### PASO 2: Pega en `ca.json`

```json
{
  "sectionseven": {
    "title": "Tu título aquí",
    "intro": "Tu introducción aquí",
    "driverTitle": "Título drivers",
    "drivers": [
      { "name": "Driver 1", "description": "Descripción driver 1" },
      { "name": "Driver 2", "description": "Descripción driver 2" }
    ]
  }
}
```

#### PASO 3: Importa

```astro
---
import t from "../i18n/ca.json";
---
```

#### PASO 4: Reemplaza

```astro
<!-- ❌ ANTES -->
<h2>Tu título aquí</h2>

<!-- ✅ DESPUÉS -->
<h2>{t.sectionseven.title}</h2>
```

```astro
<!-- ❌ ANTES -->
{drivers.map(driver => (
  <div>
    <h4>Driver 1</h4>
    <p>Descripción driver 1</p>
  </div>
))}

<!-- ✅ DESPUÉS -->
{t.sectionseven.drivers.map(driver => (
  <div>
    <h4>{driver.name}</h4>
    <p>{driver.description}</p>
  </div>
))}
```

#### PASO 5: Verifica

```bash
npm run dev
```

---

### Sectioneight.astro (Sprint 3 #25)

#### PASO 1: Copia los Textos

Busca todos los textos en tu componente.

#### PASO 2: Pega en `ca.json`

```json
{
  "sectioneight": {
    "title": "Tu título aquí",
    "content": "Tu contenido aquí",
    "description": "Descripción completa"
  }
}
```

#### PASO 3: Importa

```astro
---
import t from "../i18n/ca.json";
---
```

#### PASO 4: Reemplaza

```astro
<!-- ❌ ANTES -->
<h2>Tu título aquí</h2>

<!-- ✅ DESPUÉS -->
<h2>{t.sectioneight.title}</h2>
```

```astro
<!-- ❌ ANTES -->
<p>Tu contenido aquí</p>

<!-- ✅ DESPUÉS -->
<p>{t.sectioneight.content}</p>
```

#### PASO 5: Verifica

```bash
npm run dev
```

---

### Sectionnine.astro (Sprint 3 #26)

#### PASO 1: Copia los Textos

Busca textos finales en tu componente.

#### PASO 2: Pega en `ca.json`

```json
{
  "sectionnine": {
    "title": "Tu título aquí",
    "message": "Tu mensaje aquí",
    "cta": "Call to action"
  }
}
```

#### PASO 3: Importa

```astro
---
import t from "../i18n/ca.json";
---
```

#### PASO 4: Reemplaza

```astro
<!-- ❌ ANTES -->
<h2>Tu título aquí</h2>

<!-- ✅ DESPUÉS -->
<h2>{t.sectionnine.title}</h2>
```

```astro
<!-- ❌ ANTES -->
<p>Tu mensaje aquí</p>

<!-- ✅ DESPUÉS -->
<p>{t.sectionnine.message}</p>
```

#### PASO 5: Verifica

```bash
npm run dev
```

---

## ✅ CHECKLIST FINAL (TODAS)

- [ ] Copié TODOS los textos de mi componente
- [ ] Los pegué en `ca.json` con estructura clara
- [ ] Puse `import t from "../i18n/ca.json";` al inicio
- [ ] Reemplacé CADA texto por `{t.clave.subclave}`
- [ ] Guardé ambos archivos (Ctrl+S)
- [ ] Ejecuté `npm run dev`
- [ ] Vi los textos correctamente en localhost:4321
- [ ] Ejecuté `npm run build` sin errores

---

## ⚠️ Errores Comunes

### Error: Olvidé la coma en ca.json

```json
{
  "about": { "title": "..." }
  "footer": { "credits": "..." }
}
```

✅ **Solución:**

```json
{
  "about": { "title": "..." },
  "footer": { "credits": "..." }
}
```

### Error: El nombre no coincide

```astro
{t.about.titulo}     ❌
{t.about.title}      ✅
```

### Error: Olvidas el import

```astro
{t.about.title}   ❌ Error: "t is not defined"
```

Siempre importa:

```astro
---
import t from "../i18n/ca.json";
---
```

---

**Última actualización:** Junio 2026 | **Ana Belén Hernández (Scrum Master)**