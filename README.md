# ConvertApp — Grupo 3 · Tarea H5

**Aplicación web de conversión de unidades** desplegada en **Netlify**.

🔗 **URL en producción:** `https://[tu-subdominio].netlify.app`

---

## Descripción

Conversor de unidades interactivo que permite convertir:
- 🌡 **Temperatura** — Celsius, Fahrenheit, Kelvin
- 📏 **Longitud** — Metro, Kilómetro, Milla, Pie, Pulgada, etc.
- ⚖️ **Peso** — Kilogramo, Libra, Onza, Tonelada, etc.

Funciona completamente en el navegador (HTML + CSS + JS puro), sin dependencias externas ni backend. Ideal para demostrar el despliegue de sitios estáticos en Netlify.

---

## Tecnologías usadas

| Tecnología | Versión | Propósito |
|---|---|---|
| HTML5 | — | Estructura |
| CSS3 | — | Estilos y diseño responsivo |
| JavaScript (ES6+) | — | Lógica de conversión |
| Netlify | Plan gratuito | Hosting y despliegue continuo |

---

## Estructura del proyecto

```
netlify-app/
├── index.html       # Aplicación principal
├── netlify.toml     # Configuración de Netlify (headers, redirects)
└── README.md        # Este archivo
```

---

## Cómo desplegar en Netlify (paso a paso)

### Opción A — Arrastrar y soltar (más simple)

1. Ve a [app.netlify.com](https://app.netlify.com) e inicia sesión
2. En el dashboard, busca la sección **"Sites"**
3. Arrastra la carpeta del proyecto al área indicada
4. ¡Listo! Netlify genera una URL automáticamente

### Opción B — Conectando con GitHub (recomendada)

#### Requisitos previos
- Cuenta en [GitHub](https://github.com)
- Cuenta en [Netlify](https://netlify.com)
- Git instalado en tu computadora

#### Pasos

**1. Clonar o inicializar el repositorio**
```bash
git init
git add .
git commit -m "feat: aplicación de conversión de unidades"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
git push -u origin main
```

**2. Conectar en Netlify**
1. Inicia sesión en [app.netlify.com](https://app.netlify.com)
2. Clic en **"Add new site"** → **"Import an existing project"**
3. Elige **"Deploy with GitHub"**
4. Autoriza el acceso a tu cuenta de GitHub
5. Busca y selecciona tu repositorio
6. Configura el build:
   - **Branch to deploy:** `main`
   - **Build command:** *(dejar vacío — no hay build)*
   - **Publish directory:** `.` *(punto — carpeta raíz)*
7. Clic en **"Deploy site"**

**3. Esperar el despliegue**
- Netlify despliega en ~30 segundos
- Recibirás una URL del tipo `https://amazing-name-123.netlify.app`

**4. (Opcional) Cambiar el nombre del subdominio**
1. Ve a **Site configuration** → **Site information**
2. Clic en **"Change site name"**
3. Escribe el nombre deseado (ej: `grupo3-conversor`)
4. La URL será `https://grupo3-conversor.netlify.app`

---

## Variables de entorno

Este proyecto no requiere variables de entorno (es un sitio estático puro).

Si en el futuro se agrega backend, se configurarían así en Netlify:
```
Site configuration → Environment variables → Add variable
```

---

## Despliegue continuo (CI/CD)

Una vez conectado con GitHub, **cada `git push` a `main` dispara un nuevo despliegue automático** en Netlify. No se requiere ninguna acción manual adicional.

```bash
# Flujo de trabajo normal después de la configuración inicial:
git add .
git commit -m "fix: mejora en la fórmula de temperatura"
git push  # ← Netlify detecta el push y despliega automáticamente
```

---

## Archivo netlify.toml

El archivo `netlify.toml` en la raíz del proyecto configura:
- `publish = "."` → la carpeta raíz como directorio publicado
- Headers de seguridad (X-Frame-Options, XSS-Protection, etc.)
- Redirect comodín para SPA (por si se expande a una SPA en el futuro)

---

## Commits del proyecto

| Commit | Descripción |
|---|---|
| `init: estructura base del proyecto` | Archivos iniciales |
| `feat: conversor de temperatura` | Primera funcionalidad |
| `feat: conversor de longitud y peso` | Añade más conversiones |
| `style: diseño oscuro y responsivo` | Mejoras visuales |
| `config: netlify.toml con headers de seguridad` | Configuración Netlify |
| `docs: README con instrucciones de despliegue` | Documentación |

---

## Integrantes — Grupo 3

| Persona | Rol |
|---|---|
| Persona A | Despliegue técnico, código fuente y README |
| Persona B | Informe técnico (PDF, mín. 8 páginas) |
| Persona C | Guía de despliegue y diapositivas |

---

## Recursos útiles

- [Documentación oficial de Netlify](https://docs.netlify.com)
- [Netlify — Plan gratuito (límites)](https://www.netlify.com/pricing/)
- [Repositorio GitHub del proyecto](https://github.com/TU-USUARIO/TU-REPO)
