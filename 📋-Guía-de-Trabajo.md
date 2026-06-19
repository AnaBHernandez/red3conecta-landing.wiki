# 🌅 Red3Conecta — Guia de Treball per a l'Equip

## 1. Primera Vez — Clonar el Repo
```bash
# 1. Clonar el repositorio
git clone https://github.com/AnaBHernandez/red3conecta-astro-landing.git
# 2. Entrar en la carpeta
cd red3conecta-astro-landing
# 3. Cambiar a la rama de trabajo
git checkout landing-page
# 4. Instalar todas las librerías necesarias
npm install
# 5. Arrancar el servidor local
npm run dev
# Abre http://localhost:4321 en tu navegador
```

---

## 2. Mientras Trabajas
En tu editor (VS Code):
1. Crea o edita tu componente en `src/components/TuComponente.astro`
2. Añade estilos CSS en la etiqueta `<style>` del archivo
3. Añade textos en `src/i18n/ca.json` (catalán) y `src/i18n/es.json` (castellano)
4. Importa el componente en `src/pages/ca/index.astro` **y** `src/pages/es/index.astro`
5. Guarda los cambios

---

## 3. Antes de Hacer Push (OBLIGATORIO)
```bash
# 1. Traer cambios del equipo antes de subir los tuyos
git pull origin landing-page

# 2. Verificar que compila sin errores
npm run build

# 3. Verificar visualmente
npm run dev
# Abre http://localhost:4321 · comprueba ca y es
```

Si TODO está OK:
```bash
git add .
git commit -m "feat: descripción breve de tu componente"
git push origin landing-page
```

**⚠️ Reglas de Oro:**
- `git pull` SIEMPRE antes de tu push — evita conflictos
- Si `npm run build` falla → NO hagas push. Arréglalo primero.
- Si `npm run dev` muestra error → NO hagas push. Avisa a Ana Belén.
- Cuando terminas → **Fin. No hagas más cambios en Git.**

---

## 4. Si Hay Conflicto de Git
```bash
# Ver qué archivos están en conflicto
git status

# Abrir el archivo conflictivo en VS Code
# Busca las marcas: <<<<<<< HEAD
# Elige qué versión conservar y borra las marcas
# Guarda el archivo

# Marcar como resuelto
git add src/components/ArchivoConflictivo.astro
git commit -m "fix: resolt conflicte de merge en ArchivoConflictivo"
```
⚠️ Si no sabes qué versión conservar → **avisa a Ana Belén antes de hacer commit.**

---

## 5. Líneas Rojas (NO NEGOCIABLE)

### ❌ Prohibido
- Tailwind, Bootstrap o Sass
- Texto hardcoded en componentes `.astro`
- Push sin `npm run build` exitoso
- Commit directamente en `main`

### ✅ Obligatorio
- CSS puro nativo
- 100% textos en `ca.json` + `es.json`
- WCAG AA cumplido
- `git pull` antes de cada push

---

## 6. Convención de Commits

Estructura: `tipo(alcance): descripción breve`

| Tipo | Uso |
|------|-----|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de error |
| `style` | Cambios CSS sin afectar lógica |
| `docs` | Documentación y Wiki |
| `chore` | Mantenimiento, npm, config |

# 7. CLI Cheatsheet - Red3Conecta

### Gestión de Repositorio (Git)
* `git branch`: Ver rama actual y lista de ramas.
* `git checkout <branch>`: Cambiar de rama (ej. `git checkout landing-page`).
* `git checkout -b <branch>`: Crear y cambiar a una nueva rama.
* `git add .`: Preparar todos los cambios para commit.
* `git commit -m "feat: short description"`: Guardar cambios (commits en inglés).
* `git push origin <branch>`: Enviar cambios al repositorio remoto.
* `git pull origin <branch>`: Descargar cambios del repositorio remoto.
* `git merge <branch>`: Integrar rama origen en la rama actual.
* `git status`: Ver estado de los archivos (modificados/staged).

### Gestión de Automatización (GitHub CLI)
* `gh auth login`: Autenticar terminal con GitHub.
* `gh run list`: Listar ejecuciones de workflows recientes.
* `gh run view <id> --log`: Ver logs de una ejecución específica (sin descargar).
* `gh run download <id> --name logs`: Descargar logs.
* `gh run delete <id>`: Eliminar una ejecución de workflow fallida o antigua.