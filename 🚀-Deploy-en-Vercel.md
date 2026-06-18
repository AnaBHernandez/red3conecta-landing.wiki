Guía paso a paso para desplegar Red3Conecta en Netlify.

---

## PASO 1: Crear Cuenta en Netlify

1. Ve a https://www.netlify.com/
2. Haz clic en **"Sign up"**
3. Elige **"Sign up with GitHub"**
4. Autoriza Netlify a acceder a tu GitHub

---

## PASO 2: Conectar el Repositorio

1. En Netlify, haz clic en **"New site from Git"**
2. Selecciona **"GitHub"**
3. Busca `red3conecta-landing`
4. Haz clic en el repositorio para conectarlo

---

## PASO 3: Configurar Build Settings

Netlify debería detectar automáticamente que es un proyecto Astro.

**Si no lo detecta, configura manualmente:**

| Campo | Valor |
|---|---|
| **Build command** | `npm run build` |
| **Publish directory** | `dist` |
| **Node version** | `18.17.0` o superior |

---

## PASO 4: Variables de Entorno (si necesitas)

Si tu proyecto usa variables `.env`:

1. En Netlify, ve a **Site settings → Build & deploy → Environment**
2. Haz clic en **"Edit variables"**
3. Agrega tus variables (ejemplo: `API_KEY=xxx`)
4. Guarda

Para este proyecto, probablemente NO necesites.

---

## PASO 5: Deploy

### Opción A: Deploy Automático (Recomendado)

Cuando hagas push a la rama `main`:

```bash
git checkout main
git merge dev
git push origin main
```

Netlify detectará el push automáticamente y desplegará.

### Opción B: Deploy Manual

1. En Netlify, haz clic en **"Deploy"**
2. Arrastra la carpeta `dist` (después de ejecutar `npm run build`)

---

## PASO 6: Verificar Deploy

1. Espera a que el build termine (2-5 minutos)
2. Netlify te dará una URL: `https://xxx.netlify.app`
3. Abre el link y verifica que todo funciona

---

## ✅ Checklist Final

- [ ] Cuenta en Netlify creada
- [ ] Repositorio conectado a Netlify
- [ ] Build settings configurados (`npm run build` → `dist`)
- [ ] Rama `main` protegida (solo merges desde `dev`)
- [ ] Primer deploy exitoso
- [ ] URL en vivo verificada

---

## 🔐 Política de Deploy (DECIDIR CON EQUIPO)

### ¿Quién puede desplegar?
- [ ] Solo Ana Belén (Scrum Master)
- [ ] Ana Belén + Paula (Project Manager)
- [ ] Todo el equipo

### ¿Cuándo se deploya?
- [ ] Manual (cuando lo decide Ana)
- [ ] Automático en push a main
- [ ] Solo después de QA completado (#18)

### Proceso de Autorización
- [ ] Quien deployea avisa al equipo
- [ ] Se espera aprobación antes (si es manual)
- [ ] Rollback: si algo falla, revertir inmediatamente a versión anterior

### Acceso a Netlify
- Ana Belén: Owner
- Paula: ?
- Cintia: ?
- Jessica: ?

### ## 🔗 URL Oficial (cuando esté en vivo)

Última actualización: Junio 2026 | Ana Belén Hernández (Scrum Master)
