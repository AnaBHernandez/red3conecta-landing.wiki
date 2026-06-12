---

## 1. Primera Vez — Clonar el Repo

```bash
# 1. Clonar el repositorio
git clone https://github.com/AnaBHernandez/red3conecta-landing.git

# 2. Entrar en la carpeta (¡Fíjate en el espacio!)
cd red3conecta-landing

# 3. Cambiar a la rama de trabajo
git checkout landing-page

# 4. Instalar todas las librerías necesarias
npm install
```

---

## 2. Mientras Trabajas

En tu editor (VS Code):

1. Crea o edita tu componente en `src/components/TuComponente.astro`
2. Añade estilos CSS en la etiqueta `<style>` del archivo
3. Añade textos en `src/i18n/ca.json` (catalán exclusivamente)
4. Guarda los cambios

---

## 3. Antes de Hacer Push (OBLIGATORIO)

En tu terminal, ejecuta en orden:

```bash
# 1. ¿Compila sin errores?
npm run build

# 2. ¿Se ve bien?
npm run dev
# Abre http://localhost:4321 en tu navegador
# Verifica que todo se vea correcto
```

Si TODO está OK:

```bash
# 3. Hacer push
git add .
git commit -m "feat: descripción breve de tu componente"
git push origin landing-page
```

**⚠️ Reglas de Oro:**
- Si `npm run build` falla → NO hagas push. Arreglalo primero.
- Si `npm run dev` muestra error → NO hagas push. Avisa a Ana Belén.
- Cuando terminas → **Fin. No hagas más cambios en Git.**

---

## 4. Líneas Rojas (NO NEGOCIABLE)

### ❌ Prohibido

- Tailwind, Bootstrap o Sass
- Texto hardcoded en componentes
- Comentarios metodológicos en código

### ✅ Obligatorio

- CSS Puro nativo
- 100% textos en `src/i18n/ca.json`
- WCAG AA cumplido
- Código limpio

---

**Última actualización:** Junio 2026 | **Ana Belén Hernández (Scrum Master)**

