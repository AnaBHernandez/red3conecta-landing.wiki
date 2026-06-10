# ✅ QA y Validación

Checklist obligatorio antes de hacer `git push origin landing-page`.

**Responsable:** Cada desarrollador valida su componente.  
**Cuándo:** Después de terminar el componente, antes de push.

---
## ✅ Validación por Componente

Antes de `git push`, verifica:

### 1. Responsive

- [ ] **Desktop (100%):** Menús alineados, contenedores respetan max-width
- [ ] **Móvil (≤375px):** Bloques colapsan, texto legible, hamburguesa visible

### 2. Accesibilidad (WCAG AA)

- [ ] Contraste mínimo 4.5:1 entre texto y fondo
- [ ] Etiquetas ARIA (`aria-label`, `aria-expanded`)
- [ ] Imágenes tienen `alt` descriptivo
- [ ] Navegación por teclado funciona (Tab)
- [ ] Estados visibles: `:hover`, `:focus`, `:visited`, `:active`

### 3. Contenidos e i18n

- [ ] 100% de textos desde `src/i18n/ca.json`
- [ ] Cero texto hardcoded en archivos `.astro`
- [ ] Textos renderizan correctamente en UI

### 4. Código

- [ ] `npm run build` sin errores
- [ ] `npm run dev` sin advertencias
- [ ] CSS Puro (sin Tailwind/Bootstrap/Sass)
- [ ] Variables desde `:root`
- [ ] Código limpio, sin comentarios innecesarios

---

## 🚀 Pasos Finales

```bash
# 1. Verificar
npm run build
npm run dev

# 2. Si TODO está OK
git add .
git commit -m "feat: descripción breve"
git push origin landing-page

# 3. Avisa a Ana Belén que terminaste
```

---

Última actualización: Junio 2026 | Ana Belén Hernández (Scrum Master)