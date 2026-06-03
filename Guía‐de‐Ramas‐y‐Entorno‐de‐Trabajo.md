# 🌿 Guía de Ramas y Entorno de Trabajo

Bienvenidas al entorno de desarrollo de **Red3Conecta**. Para mantener el repositorio limpio y evitar conflictos de código, todas debemos seguir estas directrices estrictas.

---

## 1. Configuración del Repositorio Local

### En Ubuntu 24.04 LTS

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

### En Windows (Git Bash o CMD)

```bash
git clone https://github.com/AnaBHernandez/red3conecta-landing.git
cd red3conecta-landing
git checkout dev
npm install
```

---

## 2. Política de Ramas (Git Flow Simplificado)

| Rama | Descripción |
|------|---|
| **main** | Rama sagrada de producción. **PROHIBIDO** hacer commits directos o push aquí. |
| **dev** | Rama de integración donde se unifica el trabajo de los Sprints. |
| **feature/*** | Ramas de funcionalidad. Cada componente se programa en una rama independiente nacida de `dev`. |

### Formato de Nombres de Features
feature/nombre-componente
**Ejemplos:** `feature/hero`, `feature/navbar`, `feature/footer`

---

## 3. Flujo de Trabajo Diario

```bash
# 1. Actualizar la rama dev
git checkout dev
git pull origin dev

# 2. Crear tu rama de trabajo
git checkout -b feature/mi-componente

# 3. Hacer cambios y guardar
git add .
git commit -m "feat: descripción atómica del componente"

# 4. Subir tu rama a GitHub
git push origin feature/mi-componente
```

**Nota:** Al terminar, abre un **Pull Request (PR)** apuntando hacia la rama `dev` para que sea revisado.

---

## 4. Líneas Rojas del Desarrollo Visual

### CSS Puro Obligatorio

Queda completamente **prohibido** el uso de utilidades como Tailwind, Bootstrap o Sass.

- Todo el diseño se estructurará con archivos `.css` nativos
- Usar variables globales en `:root`
- Mantener estilos modulares y reutilizables

### Estrategia i18n (Idiomas)
Siguiendo las instrucciones oficiales de gobernanza y las directrices del cliente (Jesús Rivera), la landing page se implementará bajo una **estrategia unilingüe exclusiva en Catalán**.
- **Archivo base:** `src/i18n/ca.json` (Contiene el 100% de los textos unificados).
- **Línea Roja:** Queda estrictamente prohibido escribir texto plano (*hardcoded*) directamente en los componentes de Astro. Todas las cadenas de texto del layout, la navbar, el footer y las secciones se deben consumir llamando a las claves del archivo de traducción en catalán.
---

**Última actualización:** Mayo 2026

