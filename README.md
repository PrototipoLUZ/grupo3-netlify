# ConvertApp — Grupo 3 · Tarea H5

**Aplicación web de conversión de unidades** desplegada en **Netlify**.

🔗 **URL en producción:** https://grupo3-netlify.netlify.app

---

## Descripción

Conversor de unidades interactivo que permite convertir:
- 🌡 **Temperatura** — Celsius, Fahrenheit, Kelvin
- 📏 **Longitud** — Metro, Kilómetro, Milla, Pie, Pulgada, etc.
- ⚖️ **Peso** — Kilogramo, Libra, Onza, Tonelada, etc.

Funciona completamente en el navegador (HTML + CSS + JS puro), sin dependencias externas ni backend. Ideal para demostrar el despliegue de sitios estáticos en Netlify.

---

## Tecnologías usadas

| Tecnología | Propósito |
|---|---|
| HTML5 | Estructura |
| CSS3 | Estilos y diseño responsivo |
| JavaScript ES6+ | Lógica de conversión |
| Netlify (plan gratuito) | Hosting y despliegue continuo |

---

## Estructura del proyecto

```
grupo3-netlify/
├── index.html       # Aplicación principal (HTML + CSS + JS)
├── netlify.toml     # Configuración de Netlify (headers, redirects)
└── README.md        # Este archivo
```

---

## Cómo desplegar en Netlify paso a paso

### Requisitos previos
- Cuenta en [GitHub](https://github.com)
- Cuenta en [Netlify](https://netlify.com)
- Git instalado en tu computadora ([descargar aquí](https://git-scm.com))

### Paso 1 — Clonar el repositorio
```bash
git clone https://github.com/PrototipoLUZ/grupo3-netlify.git
cd grupo3-netlify
```

### Paso 2 — (Opcional) Hacer cambios y subirlos
```bash
git add .
git commit -m "descripción del cambio"
git push origin main
```

### Paso 3 — Conectar con Netlify
1. Ir a [app.netlify.com](https://app.netlify.com)
2. Clic en **"Add new site"** → **"Import an existing project"**
3. Seleccionar **"Deploy with GitHub"**
4. Buscar y seleccionar el repositorio `grupo3-netlify`

### Paso 4 — Configurar el build
| Campo | Valor |
|---|---|
| Branch to deploy | `main` |
| Base directory | *(vacío)* |
| Build command | *(vacío)* |
| Publish directory | `.` |

### Paso 5 — Desplegar
- Clic en **"Deploy site"**
- Esperar ~10 segundos
- Netlify genera la URL automáticamente

---

## Variables de entorno

Este proyecto **no requiere variables de entorno** — es un sitio estático puro.

---

## Despliegue continuo (CI/CD)

Cada `git push` a la rama `main` dispara un nuevo despliegue automático en Netlify.

```bash
# Flujo de trabajo normal:
git add .
git commit -m "feat: nueva funcionalidad"
git push  # ← Netlify detecta el push y despliega automáticamente
```

---

## Historial de commits

| Commit | Descripción |
|---|---|
| `8a96a29` | `init: estructura base del proyecto` |
| `663f2ea` | `config: netlify.toml con headers de seguridad` |
| `e934842` | `docs: README con instrucciones de despliegue` |

---

## Archivo netlify.toml

Configura el comportamiento del sitio en Netlify:
- `publish = "."` → sirve la carpeta raíz
- Headers de seguridad (X-Frame-Options, XSS-Protection)
- Redirect comodín para compatibilidad SPA

---

## Integrantes — Grupo 3

| integrante | Rol |
|---|---|
| Julio A. Argollo A. | Despliegue técnico, código fuente y README |
| Carlos B. Quispe T. | Informe técnico |
| Eber D. Mamani A. | Guía de despliegue y diapositivas |

---

## Referencias útiles

- [Documentación oficial de Netlify](https://docs.netlify.com)
- [Límites del plan gratuito de Netlify](https://www.netlify.com/pricing/)
- [Repositorio en GitHub](https://github.com/PrototipoLUZ/grupo3-netlify)
- [Sitio en producción](https://grupo3-netlify.netlify.app)
