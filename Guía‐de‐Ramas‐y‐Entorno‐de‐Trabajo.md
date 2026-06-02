# 🌿 Guía de Ramas y Entorno de Trabajo

Bienvenidas al entorno de desarrollo de **Red3Conecta**. Para mantener el repositorio limpio y evitar conflictos de código, todas debemos seguir estas directrices estrictas.

## 1. Configuración del Repositorio Local

### En Ubuntu 24.04 LTS (Consola):
```bash
# 1. Clonar el repositorio
git clone [https://github.com/AnaBHernandez/red3conecta-landing.git](https://github.com/AnaBHernandez/red3conecta-landing.git)
cd red3conecta-landing

# 2. Sincronizar e ir a la rama de integración
git fetch origin
git checkout dev

# 3. Instalar dependencias
npm install