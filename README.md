# Asistente Clínico en Arbovirosis
**Red Federal de Referentes Clínicos — Ministerio de Salud de la Nación Argentina**

Chatbot clínico gratuito para consultas sobre dengue, chikungunya y zika, basado en guías oficiales del MSAL 2024-2025.

---

## Deploy en 5 pasos (gratis, una sola vez)

### Paso 1 — Obtener API Key de Groq (gratis)
1. Ir a [console.groq.com](https://console.groq.com)
2. Crear cuenta (gratis, no requiere tarjeta de crédito)
3. Ir a **API Keys** → **Create API Key**
4. Copiar la key (empieza con `gsk_...`)

### Paso 2 — Subir el proyecto a GitHub
1. Ir a [github.com](https://github.com) → crear cuenta si no tenés
2. Crear un repositorio nuevo (puede ser privado)
3. Subir todos estos archivos manteniendo la estructura de carpetas:
   ```
   chatbot-arbovirosis/
   ├── api/
   │   └── chat.js
   ├── public/
   │   ├── index.html
   │   └── logo.png
   ├── vercel.json
   └── package.json
   ```

### Paso 3 — Crear cuenta en Vercel (gratis)
1. Ir a [vercel.com](https://vercel.com)
2. Registrarse con la cuenta de GitHub

### Paso 4 — Conectar el repositorio
1. En Vercel: **Add New Project** → seleccionar el repositorio
2. No cambiar ninguna configuración de build
3. Antes de hacer deploy, ir a **Environment Variables** y agregar:
   - **Name:** `GROQ_API_KEY`
   - **Value:** la key que obtuviste en el Paso 1
4. Click en **Deploy**

### Paso 5 — Compartir la URL
Vercel genera una URL pública del tipo `https://tu-proyecto.vercel.app`.
Esa URL ya podés compartir por WhatsApp, mail o lo que quieras.
No requiere instalación ni configuración por parte del usuario.

---

## Actualizar el contenido
Cada vez que modifiques un archivo y lo subas a GitHub, Vercel hace el redeploy automáticamente en ~30 segundos.

## Dominio personalizado (opcional)
En Vercel podés agregar un dominio propio (ej. `arbovirosis.msal.gob.ar`) gratis desde **Settings → Domains**.

---

## Estructura del proyecto

| Archivo | Descripción |
|---------|-------------|
| `api/chat.js` | Función serverless que guarda la API key de Groq y hace el proxy seguro |
| `public/index.html` | Frontend completo con UI y lógica del chat |
| `public/logo.png` | Logo del Ministerio de Salud |
| `vercel.json` | Configuración de rutas de Vercel |
| `package.json` | Metadatos del proyecto |

## Modelo de IA usado
**Llama 3.3 70B** via Groq — modelo open-source de Meta, gratuito para este nivel de uso.

---

*Desarrollado por la Red Federal de Referentes Clínicos en Arbovirosis — MSAL Argentina*
