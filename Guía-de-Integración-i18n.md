# 🌐 Gestión de Textos (i18n)

**Regla de Oro:** ❌ Texto hardcoded en `.astro` → ✅ Todo en `src/i18n/ca.json`

---

## 1. Cómo Usar Textos en tu Componente

En tu archivo `.astro`:

```astro
---
import t from "../i18n/ca.json";
---

<h2>{t.footer.title}</h2>
<p>{t.footer.description}</p>
```

---

## 2. Estructura de `ca.json`

Agrega tus textos en `src/i18n/ca.json`:

```json
{
  "navbar": {
    "home": "Inici",
    "about": "Sobre nosaltres"
  },
  "footer": {
    "title": "Peu de pàgina",
    "credits": "Factoría F5"
  }
}
```

---

## 3. Checklist Antes de Push

- [ ] Cero texto en HTML (todo en `ca.json`)
- [ ] Etiquetas semánticas (`<h1>`, `<p>`, `<button>`)
- [ ] Textos no repetidos (usa misma clave)
- [ ] `npm run dev` renderiza correctamente los textos

---

## ⚠️ Ejemplo Incorrecto vs Correcto

### ❌ INCORRECTO

```astro
<h2>Sobre nosaltres</h2>
```

### ✅ CORRECTO

```astro
---
import t from "../i18n/ca.json";
---

<h2>{t.about.title}</h2>
```

---

**Última actualización:** Junio 2026 | **Ana Belén**