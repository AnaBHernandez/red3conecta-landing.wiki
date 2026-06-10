# 💻 Guía de Ramas y Entorno

### 1. Política de Ramas
* **`main`**: Producción. *Prohibido commits directos.*
* **`dev`**: Integración. Unifica el trabajo de sprints.
* **`landing-page`**: **Rama de trabajo compartido**. *Trabajamos todo el equipo aquí.*

### 2. Configuración Inicial
```bash
git clone [https://github.com/AnaBHernandez/red3conecta-landing.git](https://github.com/AnaBHernandez/red3conecta-landing.git)
git checkout landing-page
npm install

3. Flujo Diario
Pull: git pull origin landing-page

Desarrollo: Trabaja en src/components/ y usa src/i18n/ca.json.

Validación:

npm run build (debe compilar sin errores)

npm run dev (verificar en http://localhost:4321)

Push:
git add .
git commit -m "feat: descripción breve"
git push origin landing-page