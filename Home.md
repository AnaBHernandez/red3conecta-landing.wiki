# 🌿 Bienvenidos a la Wiki de Red3Conecta

Espacio centralizado de documentación técnica, gobernanza y organización para el equipo de desarrollo de la Landing Page de Red3Conecta (**Factoría F5 / Fundació Formació i Treball / UNADA**). 

Este documento actúa como la **fuente única de verdad** del proyecto. Es de obligado cumplimiento para todos los miembros del equipo con el fin de garantizar la consistencia del código, la accesibilidad y el flujo de integración ágil.

---

## 🔗 Índice de Documentación

Selecciona la sección que necesites consultar para trabajar en tus tareas asignadas:
1. **Guía de Ramas y Entorno de Trabajo:** Configuración del repositorio local en Ubuntu, política de ramas Git Flow simplificada (`dev`) y estándares visuales.
2. **Tablero de Tareas y Sprints:** Desglose de los componentes de la landing page, asignaciones y Definición de Hecho (DoD).
3. **Política de Trazabilidad y Gestión de Documentos:** Reglas de uso y ciclo de vida para `spec.md` (efímero), Git Log (técnico) y `PRODUCT_LOG.md` (comercial/hitos).

---

## 🛑 Líneas Rojas del Desarrollo (Obligatorio)

1. **Protección de Ramas:** Queda estrictamente prohibido hacer `push` directo a la rama `main`. Todo el trabajo de los Sprints se integra y acumula exclusivamente en la rama `dev`. El paso a `main` solo se realizará mediante Pull Request formal al finalizar el proyecto completo (Sprint 3).
2. **CSS Puro y Nativo:** Prohibido el uso de utilidades o frameworks externos como Tailwind, Bootstrap o preprocesadores como Sass. Todo el diseño se estructura con CSS nativo consumiendo de forma estricta las variables globales configuradas en el `:root` de `src/styles/global.css`.
3. **Control de Estados en Enlaces (`<a>`):** En todos los componentes interactivos, es obligatorio declarar explícitamente los estados `.clase:visited` y `.clase:active` vinculados al token cromático correspondiente para evitar que el navegador aplique los colores azul o morado por defecto del sistema.
4. **Impermeabilidad en Bloques Fijos:** Cualquier barra de navegación o elemento con posicionamiento flotante (`sticky` o `fixed`) debe llevar siempre un color de fondo sólido de respaldo (e.g., `#ffffff`) y su sombra correspondiente para impedir el solapamiento visual del contenido inferior al hacer scroll.
5. **Estrategia i18n Unilingüe:** Por decisión unánime del equipo, la landing page se maquetará única y exclusivamente en **Catalán** (`lang="ca"` obligado en el chasis). Queda prohibido escribir textos fijos (*hardcoded*) en el HTML; todos los contenidos literales deben ser consumidos desde el archivo centralizado `src/i18n/ca.json`.
6. **Layouts de Astro:** Al tratarse de una landing page informativa de sección única (SPA), se prescinde de la carpeta `layouts/`. El archivo `src/pages/index.astro` actúa como el chasis HTML5 directo del sitio.

---

## 👥 Equipo del Proyecto y Matriz de Roles Híbrida

El desarrollo se articula mediante un modelo de orquestación híbrido que combina el talento humano con el soporte de modelos de Inteligencia Artificial para optimizar el flujo de trabajo y el consumo de tokens:

### 👤 Equipo Humano
| Nombre | Rol Institucional | Responsabilidad en el Sprint |
| :--- | :--- | :--- |
| **Paula** | Gestora de Proyecto | Coordinación general, validación de diseño conceptual y plazos de entrega. |
| **Ana Belén** | Scrum Master | Facilitadora del equipo, resolución de bloqueos lógicos, control del flujo Git e i18n. |
| **Cynthia** | Desarrolladora Frontend | Maquetación semántica y desarrollo de componentes visuales en CSS puro. |
| **Jessica** | Desarrolladora Frontend & QA | Auditoría técnica, pruebas físicas de responsive/i18n en local y aprobaciones de PRs. |

### 🤖 Ecosistema de Orquestación (IA)
* **Gemini (Nube):** Arquitecto Senior y Mentor. Encargado de la validación de la lógica, revisión de specs técnicas, control de calidad y Red Teaming.
* **Claude (Nube):** Especialista en refactorización avanzada, optimización de layouts y cumplimiento de accesibilidad estricta (WCAG AA).
* **Ollama (Local en VS Code):** Ejecutor atómico para autocompletado en local, generación de código repetitivo y ahorro eficiente de tokens en la nube.

---

## 🔗 Referencias y Buenas Prácticas Oficiales
* **Documentación de Proyectos con Wikis:** Conforme a las directrices de [GitHub Communities Guide](https://docs.github.com/es/communities/documenting-your-project-with-wikis/about-wikis) para la separación de documentación e histórico de código.
* **Desarrollo Semántico:** Estándares oficiales de Astro e i18n basados en [MDN Web Docs](https://developer.mozilla.org/).
* **Accesibilidad Web:** Directrices oficiales del [W3C (Web Accessibility Initiative)](https://www.w3.org/WAI/) para asegurar el estándar de navegación universal WCAG AA.