# 🌿 Wiki de Red3Conecta — Landing Page

Espacio centralizado de documentación técnica y organización para el equipo de desarrollo de la Landing Page de Red3Conecta (Factoría F5 / Fundació Formació i Treball / UNADA).

Este documento es de **obligado cumplimiento** para todos los miembros del equipo. Su objetivo es garantizar la consistencia del código, la accesibilidad y el flujo de integración ágil.

---

## 🔗 Índice de Documentación

- [Equipo del Proyecto](#-equipo-del-proyecto)
- [Guía de Ramas y Entorno de Trabajo](#-guía-de-ramas-y-entorno-de-trabajo)
- [Líneas Rojas del Desarrollo Visual](#-líneas-rojas-del-desarrollo-visual)
- [Tablero de Tareas y Sprints](#-tablero-de-tareas-y-sprints)
- [QA Funcional en Entorno Local](#-qa-funcional-en-entorno-local)
- [Auditoría de Rendimiento (Yellow Lab Tools)](#-auditoría-de-rendimiento-yellow-lab-tools)
- [Política de Trazabilidad](#-política-de-trazabilidad)

---

## 👥 Equipo del Proyecto

| Nombre | Rol Institucional | Responsabilidad en el Sprint |
|---|---|---|
| Paula | Gestora de Proyecto | Coordinación general, plazos de entrega y QA Funcional. |
| Ana Belén | Scrum Master | Facilitadora del equipo, Git, Integración, Auditoría de Código y QA Funcional. |
| Cintia | Desarrolladora Frontend | Maquetación de componentes visuales asignados. |
| Jessica | Desarrolladora Frontend | Maquetación de componentes visuales asignados. |

---

## 💻 Guía de Ramas y Entorno de Trabajo

Bienvenidas al entorno de desarrollo de **Red3Conecta**.

### 1. Política de Ramas
| Rama | Descripción |
|---|---|
| **main** | Rama sagrada de producción. **PROHIBIDO** hacer commits directos o push aquí. |
| **dev** | Rama de integración donde se unifica el trabajo de los Sprints. |
| **landing-page** | Rama compartida donde trabaja TODO el equipo. Nace de `dev` al inicio de cada Sprint. |

### 2. Configuración del Repositorio Local
**Primera vez:** `git clone ...`, `git checkout landing-page`, `npm install`.
**Mientras trabajas:** Crea tu componente en `src/components/`, añade estilos `<style>` y textos en `ca.json`.

**Antes de hacer push (OBLIGATORIO):**
```bash
npm run build
npm run dev
git add .
git commit -m "feat: descripción breve"
git push origin landing-page