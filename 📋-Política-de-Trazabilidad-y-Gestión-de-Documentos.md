## 📋 Política de Trazabilidad y Gestión de Documentos

Para mantener el repositorio limpio y garantizar que cualquier desarrolladora entienda el histórico del proyecto sin ensuciar el código visual de la Landing Page, el equipo aplica una separación estricta de responsabilidades en tres capas:

### 1️⃣ `spec.md` (El Plano Presente - Corta Duración)

- **Qué es:** Es un contrato técnico temporal (máximo 10 líneas) para guiar exclusivamente la tarea del micro-paso actual.
- **Dónde vive:** Solo se crea y se lee en la rama de integración activa `dev` durante el desarrollo local.
- **Regla de Oro:** Es efímero. Al terminar la funcionalidad, se sobreescribe o se elimina. No guarda histórico en el código para evitar acumular basura visual.

### 2️⃣ `Git Log` (El Pasado Técnico - Automatizado)

- **Qué es:** El registro automático y real del código.
- **Regla de Oro:** No escribimos a mano en el código qué archivos han cambiado. Delegamos esa tarea en Git mediante mensajes de commit claros, estructurados y semánticos ejecutados desde la terminal de Ubuntu.

**Mensajes semánticos obligatorios:**

```bash
feat: afegit component navbar responsiu
fix: corregit contraste WCAG enlace footer
style: actualitzades variables color
chore: setup astro i npm dependencies
```

### 3️⃣ `PRODUCT_LOG.md` (La Bitácora Comercial - Acumulativo)

- **Qué es:** El diario de hitos del proyecto que recoge la evolución del negocio (Problema, MVP entregado y validación de QA).
- **Dónde vive:** En la raíz del proyecto.
- **Regla de Oro:** Se actualiza de forma obligatoria al finalizar cada funcionalidad para que la Gestora de Proyecto (Paula) y los stakeholders entiendan los avances sin necesidad de leer código fuente.

**Estructura obligatoria:**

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

### ⚠️ Nota del Equipo

**Queda terminantemente prohibido** incluir comentarios metodológicos, explicaciones de flujos de trabajo o textos de gestión interna dentro de los archivos de código visual (`index.astro` o componentes). 

El código fuente consume exclusivamente los textos oficiales en catalán desde `src/i18n/ca.json`.