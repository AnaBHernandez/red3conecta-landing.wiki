# 🔍 Red3Conecta — Checklist de Calidad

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
- [ ] Comentarios pedagógicos incluidos (línea a línea, nivel bootcamp)

---

## 🛠️ Comandos de Verificación Técnica

**Verificación de Tipos (TypeScript):**
```bash
npx tsc --noEmit
```

**Construcción del Proyecto (Build):**
```bash
npm run build
```
Resultado esperado: Mensaje "Completed" + número de páginas generadas.

**Auditoría de Dependencias (Seguridad):**
```bash
npm audit
```

---

## 🧹 Procedimientos de Mantenimiento

**Si ves errores "fantasma" tras correcciones:**
```bash
rm -rf .astro dist node_modules/.astro
npm install
```

**Para debuguear datos (props/JSON):**
```astro
<pre>
  {JSON.stringify(variableAInspeccionar, null, 2)}
</pre>
```

---

## 🚀 Flujo de Trabajo Recomendado

| Fase | Comando | Objetivo |
|---|---|---|
| Desarrollo | `npm run dev` | Visualización en tiempo real |
| Control de Calidad | `npx tsc --noEmit` | Validación de tipos |
| Producción | `npm run build` | Compilación final |

---

## 🚀 Pasos Finales (Antes de Push)

```bash
# 0. PRIMERO: traer cambios del equipo
git pull origin landing-page

# 1. Verificar todo
npx tsc --noEmit
npm run build
npm run dev

# 2. Si TODO está OK
git add .
git commit -m "feat: descripción breve"
git push origin landing-page

# 3. Avisa a Ana Belén que terminaste
```

---

## 🛡️ Notas Importantes

- Si hay "vulnerabilidades de severidad alta" en `npm audit`, pero `npm run build` funciona correctamente, el proyecto es estable.
- `git pull` SIEMPRE antes de push — evita conflictos con el equipo.
- Siempre ejecuta `npm run build` antes de cualquier push.
- Cualquier duda: pregunta a Ana Belén.

---

**Última actualización:** 10/06/2026 | Ana Belén Hernández (Scrum Master)