# FASE 13 — Sesión 14 | Guía del estudiante: **crear, ejecutar, entender y desplegar**
**Lideratec Academy · ISIL · Programación Web Avanzada**  
**Proyecto:** Mensajes en la nube · **Frontend:** React/Vite · **Backend:** Express/Mongoose · **Base:** MongoDB Atlas.  
**Objetivo de aprendizaje:** publicar una aplicación mínima con **exactamente dos endpoints**, un campo de texto y un botón, comprendiendo cada acción necesaria.

> **Cómo usar esta guía:** realiza los pasos **en orden**. Cada bloque indica **UBICACIÓN → ACCIÓN → MOTIVO → PRUEBA → RESULTADO**. El código que se muestra es exactamente el incluido en la FASE_15. **No necesitas abrir la FASE_15 para desarrollar esta guía.**
>
> **Seguridad:** este ejercicio no tiene autenticación. Usa solo mensajes ficticios, sin nombres, correos, contraseñas ni datos personales. No publiques credenciales de Atlas. Los menús de los servicios pueden cambiar.

## Qué vas a conseguir
- En `http://localhost:5173` tendrás una pantalla que consulta y guarda mensajes.
- En Render publicarás la API con **GET `/api/mensajes`** y **POST `/api/mensajes`**.
- En Vercel publicarás la misma pantalla React, conectada a la API de Render.
- En Atlas comprobarás que los datos siguen existiendo después de recargar.

**Tiempo orientativo para 120 minutos:** 10 min introducción, 25 min preparación/lectura de código, 25 min Atlas, 15 min GitHub, 20 min Render, 15 min Vercel, 10 min validación. Para lograrlo conviene tener listas las cuentas de GitHub, Render, Vercel y Atlas antes de la sesión.

## Antes de comenzar: dónde escribir cada cosa
1. **VS Code → Explorador (panel izquierdo):** allí crearás carpetas y archivos. Para un archivo, selecciona la carpeta y pulsa el icono **Nuevo archivo**. Cuando veas `backend/package.json`, significa: «dentro de la carpeta `backend`, crea un archivo que se llame exactamente `package.json`».
2. **VS Code → Terminal → Nueva terminal:** allí se ejecutan comandos como `npm install`. **No copies los comandos dentro de un archivo `.js` o `.json`.**
3. **Panel web del proveedor:** las acciones «New Web Service», «Add Project» o «Environment Variables» se realizan en el navegador, **no** en la terminal.
4. En los bloques de código, copia **solo el contenido dentro de la caja**, sin los tres acentos graves. Guarda cada archivo con **Ctrl+S** (Windows/Linux) o **Cmd+S** (macOS).
5. Cuando aparezca `TU_USUARIO`, `TU_API` o `TU_FRONTEND`, reemplaza ese texto por el valor real asignado a tu cuenta.

**Herramientas:** Node.js LTS, Git y Visual Studio Code instalados; navegador y acceso a GitHub, MongoDB Atlas, Render y Vercel. Si algún servicio solicita verificación, un método de pago o autorizaciones no disponibles, no elijas un plan de pago sin autorización; utiliza la alternativa permitida por tu institución.


## EJ01 / T01 — Preparar las carpetas y proteger secretos antes de programar

### Paso 1.1 — Abrir una carpeta nueva
**DÓNDE:** abre VS Code y selecciona **Archivo → Abrir carpeta**. Crea o selecciona una carpeta vacía llamada `s14-mensajes-cloud`. Confirma que en la barra lateral aparece esa carpeta.

**POR QUÉ:** este directorio será la raíz del proyecto. Contendrá `backend/` y `frontend/` y será el mismo repositorio que GitHub, Render y Vercel utilizarán.

**QUÉ HACER EN TERMINAL:** VS Code → **Terminal → Nueva terminal**. Comprueba herramientas (introduce un comando y pulsa Enter antes de escribir el siguiente):

```bash
node -v
npm -v
git --version
```

**RESULTADO:** cada comando debe imprimir una versión. Si aparece «comando no reconocido», detén esta etapa: falta instalar o reiniciar la terminal tras instalar.

### Paso 1.2 — Crear carpetas desde el Explorador
**DÓNDE:** en el panel izquierdo de VS Code haz clic derecho sobre `s14-mensajes-cloud` → **Nueva carpeta** → escribe `backend`. Repite con `frontend`; dentro de `frontend` crea `src`.

**DEBE QUEDAR:**

```text
s14-mensajes-cloud/
├── backend/
└── frontend/
    └── src/
```

**POR QUÉ:** Vercel necesitará ubicar el frontend y Render el backend. Separarlos ahora evita errores con el directorio raíz al publicar.

### Paso 1.3 — Crear `.gitignore` en la carpeta PRINCIPAL
**DÓNDE:** selecciona `s14-mensajes-cloud` (no `backend` ni `frontend`) → icono **Nuevo archivo** → escribe `.gitignore` (con el punto inicial). Ábrelo y copia exactamente:


**Archivo exacto: `.gitignore`**

```gitignore
node_modules/
**/node_modules/
dist/
**/dist/
.env
.env.*
**/.env
**/.env.*
!.env.example
!**/.env.example
.vercel/
*.log
.DS_Store
```


**GUARDA** con Ctrl+S. **POR QUÉ EXISTE CADA PARTE:** `node_modules/` impide subir miles de dependencias descargadas; `dist/` evita subir archivos compilados que Vercel creará; `.env` y `.env.*` evitan incluir credenciales y configuraciones locales; `!.env.example` mantiene visible una plantilla segura; `.vercel/` y `*.log` evitan subir datos locales o registros.

**PRUEBA AHORA:** en la terminal, desde la raíz, ejecuta:

```bash
git init
git status --short
```

**RESULTADO:** Git habrá iniciado un repositorio. `.gitignore` aparecerá como archivo nuevo mientras aún no hagas commit. Después comprobaremos que los `.env` quedan excluidos.

**T01 — Comprobación:** ¿por qué `backend/.env` debe ignorarse, mientras `backend/.env.example` sí puede subirse?


## EJ02 / T02 — Crear el backend (solo GET y POST)

### Paso 2.1 — Crear `backend/package.json`
**DÓNDE:** Explorador de VS Code → selecciona carpeta **backend** → **Nuevo archivo** → escribe `package.json` → Enter. **No crees el archivo en la raíz del proyecto.**

**ACCIÓN:** abre el archivo vacío, pega todo este bloque, guarda con Ctrl+S:


**Archivo exacto: `backend/package.json`**

```json
{
  "name": "s14-backend-minimo",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js",
    "check": "node --check server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.4.7",
    "express": "^4.21.2",
    "mongoose": "^8.12.0"
  }
}
```


**QUÉ SIGNIFICA:** `name` identifica el paquete; `private: true` evita publicarlo accidentalmente como paquete npm; `scripts` guarda comandos cortos; `dependencies` declara librerías necesarias.

**CADA SCRIPT Y CUÁNDO SE USA:**
- `npm start`: ejecuta `node server.js`; lo usaremos localmente y será el comando de arranque en Render.
- `npm run dev`: ejecuta `node --watch server.js`; útil durante cambios locales, reinicia cuando editas; no es el comando de Render.
- `npm run check`: ejecuta `node --check server.js`; comprueba **sintaxis**, no conexión a Atlas.

**PARA QUÉ SE INSTALA CADA LIBRERÍA:** Express crea las rutas HTTP; CORS autoriza llamadas desde el origen React; dotenv lee variables locales de `.env`; Mongoose define el mensaje y conversa con MongoDB Atlas.

### Paso 2.2 — Instalar dependencias del backend
**DÓNDE:** terminal de VS Code abierta en la raíz `s14-mensajes-cloud`. Escribe:

```bash
cd backend
npm install
```

**QUÉ HACE:** `cd backend` mueve la terminal a la carpeta que contiene el `package.json`; `npm install` descarga las cuatro dependencias y genera `package-lock.json`. **No copia código de la API ni inicia el servidor.**

**RESULTADO:** aparece `backend/node_modules/` y `backend/package-lock.json`. El primero se ignora con Git; el segundo **sí debe subirse** para registrar dependencias.

**SI FALLA:** revisa que estés en `backend` y que exista `package.json` válido; comprueba `npm -v`.

### Paso 2.3 — Crear `backend/server.js`
**DÓNDE:** en el Explorador selecciona **backend** → **Nuevo archivo** → `server.js`. Ábrelo, pega el siguiente código completo y guarda:


**Archivo exacto: `backend/server.js`**

```javascript
// Configurar los servidores DNS para Node.js
const dns = require('node:dns');
dns.setServers(['8.8.8.8', '8.8.4.4']);

// Cargar variables de entorno
require('dotenv').config();

// Importar las librerías
const express = require('express');
const cors = require('cors');
const mongoose = require('mongoose');

const app = express();
const origenes = ['http://localhost:5173'];
if (process.env.FRONTEND_URL) origenes.push(process.env.FRONTEND_URL.replace(/\/$/, ''));
app.use(cors({ origin: origenes }));
app.use(express.json());

const Mensaje = mongoose.model('Mensaje', new mongoose.Schema({
  texto: { type: String, required: true, trim: true, maxlength: 100 }
}, { timestamps: true }));

// Endpoint 1: consultar mensajes.
app.get('/api/mensajes', async (_req, res) => {
  try {
    res.json(await Mensaje.find().sort({ createdAt: -1 }).limit(20));
  } catch (_error) {
    res.status(500).json({ error: 'No se pudieron consultar los mensajes' });
  }
});

// Endpoint 2: guardar un mensaje.
app.post('/api/mensajes', async (req, res) => {
  const texto = typeof req.body?.texto === 'string' ? req.body.texto.trim() : '';
  if (!texto || texto.length > 100) return res.status(400).json({ error: 'Escribe entre 1 y 100 caracteres' });
  try {
    res.status(201).json(await Mensaje.create({ texto }));
  } catch (_error) {
    res.status(500).json({ error: 'No se pudo guardar el mensaje' });
  }
});

async function iniciar() {
  if (!process.env.MONGODB_URI) throw new Error('Falta MONGODB_URI');
  await mongoose.connect(process.env.MONGODB_URI);
  console.log('MongoDB conectado');
  app.listen(process.env.PORT || 5000, '0.0.0.0', () => console.log('API lista'));
}
iniciar().catch(error => { console.error('Error de inicio:', error.message); process.exit(1); });

```


### Paso 2.4 — Comprender el backend SIN memorizarlo
**Bloque de importaciones:** `require('dotenv').config()` carga variables privadas del archivo `.env` local; `express`, `cors` y `mongoose` traen las librerías instaladas en el paso 2.2.

**Configuración de Express:** `const app = express()` crea la aplicación; `app.use(express.json())` transforma el JSON enviado por el formulario en `req.body`. Sin este middleware, el POST no podría leer `{ "texto": "..." }` como esperas.

**Configuración CORS:** el arreglo `origenes` incluye `http://localhost:5173` para tu computadora. Más adelante `process.env.FRONTEND_URL` incorporará la dirección real de Vercel; la barra final se elimina para que el origen coincida. **CORS no es autenticación**: solo regula acceso desde navegadores.

**Modelo `Mensaje`:** `mongoose.Schema(...)` define un campo `texto` obligatorio, recorta espacios y limita longitud a 100. `timestamps: true` agrega fechas. La colección se crea al almacenar el primer documento.

**Endpoint 1 — GET `/api/mensajes`:** se activa al consultar el listado. `Mensaje.find()` lee documentos; `.sort({createdAt:-1})` ordena recientes primero; `.limit(20)` reduce la cantidad; `res.json(...)` devuelve JSON. Si Atlas falla, devuelve un error HTTP 500.

**Endpoint 2 — POST `/api/mensajes`:** recibe el texto de `req.body`, verifica que sea una cadena con 1–100 caracteres y guarda con `Mensaje.create(...)`. El **201** confirma que se creó el recurso; el **400** significa que el texto es inválido; el **500** significa error del servidor.

**Función `iniciar()`:** primero exige `MONGODB_URI` y conecta a Atlas; solo luego abre un puerto con `app.listen(process.env.PORT || 5000, '0.0.0.0')`. `5000` se usa localmente; Render proporciona el puerto mediante `PORT`. Si no conecta, el proceso muestra un error en lugar de fingir éxito.

**PRUEBA SOLO DE SINTAXIS, TODAVÍA SIN ATLAS:** en terminal, asegurándote de estar en `backend`:

```bash
npm run check
```

**RESULTADO:** si no imprime un error, la sintaxis del JS es válida. **Todavía NO ejecutes `npm start`**: el backend requiere `MONGODB_URI`, que crearemos en EJ04.

**T02 — Comprobación:** identifica en `server.js` cuál bloque atiende GET, cuál POST, qué datos recibe POST y por qué el servidor espera a conectar a MongoDB.


## EJ03 / T03 — Crear el frontend con UN campo y UN botón

> **Importante:** la terminal del EJ02 quedó dentro de `backend`. Para trabajar en el frontend vuelve a la raíz mediante `cd ..` y luego entra en `frontend`.

### Paso 3.1 — Crear `frontend/package.json`
**DÓNDE:** en VS Code → selecciona carpeta **frontend** → **Nuevo archivo** → `package.json`. Copia y guarda:


**Archivo exacto: `frontend/package.json`**

```json
{
  "name": "s14-frontend-minimo",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "dev": "vite", "build": "vite build", "preview": "vite preview" },
  "dependencies": { "react": "^18.3.1", "react-dom": "^18.3.1" },
  "devDependencies": { "vite": "^6.1.0" }
}
```


**POR QUÉ:** React crea la interfaz; React DOM la muestra en la página; Vite inicia el servidor local y compila la web. `npm run dev` abre el entorno de práctica, `npm run build` crea `dist/` (lo que publicará Vercel) y `npm run preview` permite probar esa versión compilada.

### Paso 3.2 — Instalar frontend
**DÓNDE:** en la terminal que está dentro de `backend`, ejecuta uno por uno:

```bash
cd ..
cd frontend
npm install
```

**QUÉ PASA:** `cd ..` regresa a `s14-mensajes-cloud`; `cd frontend` entra en el frontend; `npm install` lee el archivo `frontend/package.json` y crea `frontend/node_modules/` y `frontend/package-lock.json`. **Si estás en la carpeta equivocada**, instalarás dependencias donde no corresponde.

**PRUEBA:** confirma que el explorador muestra `frontend/package-lock.json` y que no aparece un error de npm.

### Paso 3.3 — Crear `frontend/index.html`
**DÓNDE:** selecciona la carpeta **frontend** → **Nuevo archivo** → `index.html` (no lo crees dentro de `src`). Pega y guarda:


**Archivo exacto: `frontend/index.html`**

```html
<!doctype html>
<html lang="es"><head><meta charset="UTF-8"/><meta name="viewport" content="width=device-width, initial-scale=1"/><title>Mensajes en la nube</title></head>
<body><div id="root"></div><script type="module" src="/src/main.jsx"></script></body></html>
```


**POR QUÉ:** es la página HTML inicial. `id="root"` reserva el contenedor donde React mostrará el formulario; el `script` carga `src/main.jsx`.

### Paso 3.4 — Crear `frontend/src/main.jsx`
**DÓNDE:** expande `frontend` → selecciona `src` → **Nuevo archivo** → `main.jsx`. Pega y guarda:


**Archivo exacto: `frontend/src/main.jsx`**

```jsx
import React from 'react';
import { createRoot } from 'react-dom/client';
import App from './App.jsx';
createRoot(document.getElementById('root')).render(<App />);
```


**POR QUÉ:** `createRoot(document.getElementById('root'))` busca el contenedor de `index.html` y `.render(<App />)` muestra el componente `App`. Si escribes mal `root` o `App.jsx`, verás una página en blanco o un error de compilación.

### Paso 3.5 — Crear `frontend/src/App.jsx`
**DÓNDE:** en la misma carpeta `frontend/src`, crea `App.jsx` (A mayúscula). Pega y guarda:


**Archivo exacto: `frontend/src/App.jsx`**

```jsx
import React, { useEffect, useState } from 'react';
const API = import.meta.env.VITE_API_URL;

export default function App() {
  const [texto, setTexto] = useState('');
  const [mensajes, setMensajes] = useState([]);
  const [estado, setEstado] = useState('');

  async function listar() {
    try {
      const respuesta = await fetch(`${API}/api/mensajes`);
      if (!respuesta.ok) throw new Error('No se pudo consultar la API');
      setMensajes(await respuesta.json());
      setEstado('Conectado');
    } catch (error) { setEstado(error.message); }
  }

  useEffect(() => { listar(); }, []);

  async function guardar(evento) {
    evento.preventDefault();
    if (!texto.trim()) return;
    try {
      const respuesta = await fetch(`${API}/api/mensajes`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ texto })
      });
      if (!respuesta.ok) throw new Error('No se pudo guardar');
      setTexto('');
      await listar();
    } catch (error) { setEstado(error.message); }
  }

  return <main style={{ maxWidth: 560, margin: '48px auto', fontFamily: 'Arial', padding: 20 }}>
    <h1>Mensajes en la nube</h1>
    <p>React (Vercel) → Express (Render) → MongoDB Atlas</p>
    <form onSubmit={guardar}>
      <input aria-label="Mensaje" value={texto} maxLength={100} onChange={e => setTexto(e.target.value)} placeholder="Escribe un mensaje de prueba" required style={{ padding: 10, width: '70%' }}/>
      <button style={{ padding: 10 }} type="submit">Guardar</button>
    </form>
    <p role="status">Estado: {estado}</p>
    <ul>{mensajes.map(m => <li key={m._id}>{m.texto}</li>)}</ul>
  </main>;
}
```


### Paso 3.6 — Comprender el formulario por secciones
- `useState('')`: guarda lo escrito en el campo (`texto`) y el mensaje de conexión (`estado`); `useState([])` guarda el listado de mensajes recibido de la API.
- `const API = import.meta.env.VITE_API_URL`: lee la URL que apuntará primero a tu backend local y después a Render. **Debe contener una URL, jamás la contraseña de Atlas**: Vite incorpora esas variables al frontend público.
- `listar()`: `fetch(`${API}/api/mensajes`)` llama al **GET**; si la respuesta es correcta, `.json()` transforma los datos en objetos y `setMensajes(...)` los muestra.
- `useEffect(() => { listar(); }, [])`: consulta los mensajes cuando el formulario aparece por primera vez.
- `guardar(evento)`: `preventDefault()` impide que el navegador recargue la página por el envío tradicional; `fetch(..., {method:'POST', headers, body})` envía el JSON con el texto. Al terminar, limpia el campo y vuelve a consultar la lista.
- `<form onSubmit={guardar}>`: conecta botón y función; `<input value={texto} onChange={...}>` recoge escritura; `<button type="submit">` ejecuta el POST; `<ul>` dibuja los mensajes.

**¿POR QUÉ AÚN NO VEMOS DATOS?** Falta conectar MongoDB (EJ04) y crear `frontend/.env`; si pruebas el formulario ahora fallará la conexión. Este es el orden esperado.

**T03 — Comprobación:** subraya en `App.jsx` las dos llamadas `fetch`, indica cuál lista y cuál guarda, y ubica el botón que dispara el envío.


## EJ04 / T04 — Crear MongoDB Atlas y probar ambos programas EN LOCAL

### Paso 4.1 — Entrar a Atlas
**DÓNDE:** abre un navegador y entra en **https://www.mongodb.com/atlas**. Pulsa **Try Free / Get Started / Sign Up**, crea o ingresa a una cuenta autorizada y verifica el correo si se solicita. **No pegues una contraseña en el chat ni en el repositorio.**

### Paso 4.2 — Crear proyecto y base administrada
**DÓNDE:** dentro del panel Atlas, usa **Projects → New Project** (si todavía no tienes uno). Nombre sugerido: `Clase-S14`. En **Database / Clusters** pulsa **Create / Build a Database**. Elige la opción **Free (M0)** si está disponible; verifica que la selección no requiera pago. Escoge región y nombre `Cluster0`; confirma la creación.

**POR QUÉ:** Atlas hospedará los documentos. No necesitas instalar MongoDB Server en tu computadora.

### Paso 4.3 — Crear usuario de base de datos
**DÓNDE:** **Security → Database Access → Add New Database User** (los nombres pueden variar). Crea un usuario de aplicación, genera una contraseña fuerte y guárdala privadamente. Usa permisos de lectura/escritura **limitados a la base del ejercicio** si está disponible. **Este usuario no es tu usuario de inicio de sesión a Atlas.**

**POR QUÉ:** Mongoose requiere credenciales propias para conectarse; evita permisos excesivos.

### Paso 4.4 — Autorizar conexión de tu computadora
**DÓNDE:** **Security → Network Access → Add IP Address → Add Current IP Address**. Guarda y espera que el permiso quede activo.

**POR QUÉ:** Atlas bloquea conexiones desde direcciones no autorizadas. Más adelante Render puede requerir otra regla de salida. Si por las IP dinámicas de un proveedor solo es viable una autorización temporal más amplia para la demostración, acuerda su uso con el docente, utiliza contraseña fuerte y datos ficticios, y retírala al finalizar. No la presentes como ajuste seguro por defecto en producción.

### Paso 4.5 — Obtener la cadena de conexión
**DÓNDE:** regresa a **Database → Cluster → Connect → Drivers / Connect your application → Node.js**. Copia la URI `mongodb+srv://...`. Sustituye los marcadores de usuario, contraseña y host por los valores de tu propia cuenta y añade el nombre de base `s14_mensajes` a la ruta. Si la contraseña tiene símbolos especiales, codifícala como componente de URI antes de insertarla.

**POR QUÉ:** el backend necesita conocer dirección y credenciales para abrir la conexión. **Nunca escribas la cadena real en `.env.example`, `server.js` ni GitHub**.

### Paso 4.6 — Crear `backend/.env.example` (plantilla pública)
**DÓNDE:** vuelve a VS Code → selecciona **backend** → **Nuevo archivo** → `.env.example`. Pega y guarda:


**Archivo exacto: `backend/.env.example`**

```dotenv
MONGODB_URI=mongodb+srv://USUARIO:CLAVE@CLUSTER.mongodb.net/s14_mensajes?retryWrites=true&w=majority
FRONTEND_URL=http://localhost:5173
```


**POR QUÉ:** muestra los nombres obligatorios sin secretos. Los valores `USUARIO`, `CLAVE` y `CLUSTER` **no funcionan**: solo son marcadores de posición. Esta plantilla **sí se sube a GitHub**.

### Paso 4.7 — Crear `backend/.env` (configuración real, PRIVADA)
**DÓNDE:** en **backend**, crea un archivo diferente llamado exactamente `.env`. Copia la plantilla anterior **en este nuevo archivo** y sustituye **solo aquí** los marcadores por tu URI real. Mantén `FRONTEND_URL=http://localhost:5173` para la prueba local. Guarda.

**POR QUÉ DOS ARCHIVOS:** `.env.example` documenta qué variables necesita otro estudiante; `.env` contiene los valores reales de tu computadora y `.gitignore` lo excluye del repositorio.

**PRUEBA DEL `.gitignore`:** en terminal abierta en la raíz (`cd ..` si estabas en `frontend`):

```bash
git check-ignore backend/.env
```

**RESULTADO:** debe imprimir `backend/.env`. Si no lo imprime, revisa que `.gitignore` está en la raíz y que el archivo se llama exactamente `.env`.

### Paso 4.8 — Iniciar el backend por primera vez
**DÓNDE:** abre **Terminal → Nueva terminal** y desde la raíz ejecuta:

```bash
cd backend
npm start
```

**QUÉ HACE:** lee el script `start` de `backend/package.json`; Node carga `.env`, conecta Mongoose a Atlas y, si tuvo éxito, abre el puerto 5000.

**RESULTADO:** terminal con mensajes `MongoDB conectado` y `API lista`. **DEJA ESTA TERMINAL ABIERTA**: si la cierras, el backend local se apaga. Si aparece `Falta MONGODB_URI`, comprueba el nombre del archivo y la variable. Si Atlas rechaza acceso, revisa usuario, URI e IP.

### Paso 4.9 — Probar GET desde el navegador
**DÓNDE:** abre `http://localhost:5000/api/mensajes` en el navegador. **RESULTADO INICIAL:** `[]` si la base aún no contiene mensajes. Eso significa que GET puede consultar; **no significa** que ya hiciste un POST.

### Paso 4.10 — Crear `frontend/.env.example`
**DÓNDE:** VS Code → selecciona **frontend** → **Nuevo archivo** → `.env.example`. Pega y guarda:


**Archivo exacto: `frontend/.env.example`**

```dotenv
VITE_API_URL=http://localhost:5000
```


**POR QUÉ:** documenta la variable pública del frontend sin depender de una URL privada de cada persona.

### Paso 4.11 — Crear `frontend/.env` (URL local)
**DÓNDE:** en `frontend` crea otro archivo llamado `.env`. Escribe exactamente:

```dotenv
VITE_API_URL=http://localhost:5000
```

**POR QUÉ:** `App.jsx` necesita saber dónde funciona la API mientras trabajas localmente. Esta URL **no sirve cuando publiques en Vercel**: allí cambiaremos la variable por la URL pública de Render.

### Paso 4.12 — Abrir el frontend (SEGUNDA terminal)
**DÓNDE:** deja el backend ejecutándose y abre **otra** terminal nueva desde la raíz:

```bash
cd frontend
npm run dev
```

**QUÉ HACE:** Vite inicia un servidor de desarrollo. Abre en el navegador la URL que indique, normalmente `http://localhost:5173`.

**PRUEBA:** escribe `Hola desde local` en el campo, pulsa **Guardar**, observa la lista y recarga la página. El mensaje debe seguir visible porque se guardó en Atlas. Desde el panel de Atlas puedes entrar a **Browse Collections** y buscar base `s14_mensajes` y colección `mensajes`.

**SI FALLA:** revisa ambas terminales, la consola del navegador (F12 → Console), Network y la configuración CORS. Si cambiaste `.env` en frontend, detén Vite con Ctrl+C y ejecuta `npm run dev` de nuevo.

### Paso 4.13 — Compilar antes de publicar
**DÓNDE:** terminal de frontend. Detén Vite con `Ctrl+C` y ejecuta:

```bash
npm run build
```

**RESULTADO:** aparece `frontend/dist/` y un mensaje de compilación correcta. Esta carpeta **no se sube**: Vercel la generará en la nube.

**T04 — Evidencia:** captura el formulario local con un mensaje ficticio y explica por qué el dato permanece al recargar.


## EJ05 / T05 — Subir el proyecto a GitHub y publicar el backend en Render

### Paso 5.1 — Revisar archivos antes de GitHub
**DÓNDE:** abre una terminal nueva y asegúrate de estar en la raíz `s14-mensajes-cloud`. Si estás en `backend` o `frontend`, ejecuta `cd ..`.

```bash
git check-ignore backend/.env frontend/.env
git status --short
```

**RESULTADO:** la primera línea de comandos debe mostrar los dos `.env`. En `git status`, **no deben aparecer** `.env`, `node_modules/` ni `dist/`. **Sí** deben estar `.env.example`, `package.json` y, después de `npm install`, `package-lock.json`. Si Git ya rastreaba algún secreto, no basta con `.gitignore`: quítalo del índice, revoca/cambia la credencial y revisa historial antes de compartir.

### Paso 5.2 — Crear repositorio GitHub
**DÓNDE:** navegador → **https://github.com** → inicia sesión → botón **+ → New repository**. Nombre: `s14-mensajes-cloud`. Elige la visibilidad aprobada por la institución y pulsa **Create repository**. Si ya tienes archivos locales, no marques «Initialize with README» para evitar un conflicto inicial.

### Paso 5.3 — Registrar y enviar los archivos
**DÓNDE:** terminal VS Code **en la raíz**, no dentro de `backend` o `frontend`. Ejecuta **una línea, Enter, revisa**, y continúa:

```bash
git add .
git status --short
git commit -m "Preparar frontend y backend para nube"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/s14-mensajes-cloud.git
git push -u origin main
```

**EXPLICACIÓN LÍNEA POR LÍNEA:** `git add .` prepara archivos (respetando `.gitignore`); `git status --short` permite revisar qué se enviará **antes de confirmar**; `git commit` guarda una versión local; `git branch -M main` llama `main` a la rama principal; `git remote add origin` conecta el repositorio remoto; `git push` envía los commits a GitHub.

**ATENCIÓN:** reemplaza `TU_USUARIO` por el usuario real de GitHub. Si `origin` ya existe, usa `git remote -v` y no repitas `git remote add`. Si Git pide nombre/correo de autor, configúralos siguiendo las instrucciones de tu propia cuenta. **No pegues tokens ni contraseñas en los archivos.**

**RESULTADO:** al recargar GitHub deben verse las carpetas `frontend/` y `backend/`, los `.env.example` y `.gitignore`; **jamás los `.env` reales**.

### Paso 5.4 — Abrir Render y crear un Web Service
**DÓNDE:** navegador → **https://dashboard.render.com**. Inicia sesión o regístrate con una cuenta autorizada. Conecta GitHub y concede acceso al repositorio del ejercicio. En el Dashboard elige **New → Web Service** (el texto exacto puede variar). Selecciona tu repositorio `s14-mensajes-cloud`.

### Paso 5.5 — Completar la ficha del servicio
**DÓNDE:** formulario de Render. Configura:

| Campo de Render | Valor para escribir | Por qué |
|---|---|---|
| Name | `s14-mensajes-api` (o disponible) | Nombre del backend |
| Branch | `main` | Rama que subiste a GitHub |
| Language/Runtime | `Node` | Ejecutamos Express con Node |
| Root Directory | `backend` | El `package.json` del servidor está allí |
| Build Command | `npm install` | Render descarga librerías |
| Start Command | `npm start` | Ejecuta `node server.js` |
| Plan / Instance | opción disponible/autorizada | No asumir que sea gratuita |

**ERROR MUY COMÚN:** poner Root Directory `frontend` en Render. Entonces `npm start` buscaría un script del frontend, que no existe. **También es un error escribir `cd backend` en Build Command si ya seleccionaste Root Directory `backend`.**

### Paso 5.6 — Configurar secreto en Render (sin ponerlo en GitHub)
**DÓNDE:** formulario del Web Service → sección **Environment Variables**, o, si ya se creó, **tu servicio → Environment**. Añade:

```text
KEY:   MONGODB_URI
VALUE: [pega tu cadena real de Atlas, solo en el campo privado de Render]
```

**POR QUÉ:** Render no recibe el `.env` local debido a `.gitignore`; debes declarar aquí las variables necesarias. **No definas `PORT=5000`**: deja que Render proporcione el puerto. `FRONTEND_URL` se completará después de obtener la URL de Vercel.

### Paso 5.7 — Desplegar y leer los logs
**DÓNDE:** pulsa **Create Web Service / Deploy**. En el panel de tu servicio abre **Logs / Events**. Busca los mensajes `MongoDB conectado` y `API lista`. **Si hay error**, confirma `MONGODB_URI`, la IP permitida en Atlas, `Root Directory` y los comandos.

**Sobre la IP de Render:** algunos planes pueden utilizar direcciones de salida variables; revisa las opciones de conectividad del servicio y la lista de acceso de Atlas. Para la práctica puede requerirse una autorización temporal compatible con el servicio; mantenla tan restringida como sea viable y revócala al finalizar.

**Nota:**
En caso salga error:
`Error de inicio: Could not connect to any servers in your MongoDB Atlas cluster. One common reason is that you're trying to access the database from an IP that isn't whitelisted. Make sure your current IP address is on your Atlas cluster's IP whitelist: https://www.mongodb.com/docs/atlas/security-whitelist/`
Agregar la IP de render a Mongo, para ello ir al proyecto, opcion deploys y luego boton connect, de ahi copir las ips indicadas en Outbound IP Addresses.
Luego ir a Mongo DB:
Cuando tengas las direcciones de Render:
1. Ingresa a MongoDB Atlas.
2. Abre tu proyecto.
3. Ve a Security → Database & Network Access → IP Access List.
4. Haz clic en Add IP Address.
5. Introduce el primer rango proporcionado por Render.
6. En la descripción escribe Backend Render - Semana 14.
7. Haz clic en Confirm.
8. Repite el procedimiento para los demás rangos.
Acto seguiro volver a desplegar servicio en render

### Paso 5.8 — Probar la API EN INTERNET
**DÓNDE:** Render te mostrará una URL propia, parecida a `https://s14-mensajes-api.onrender.com` (es solo ejemplo). Cópiala sin barra final; abre en navegador **la URL más `/api/mensajes`**:

```text
https://TU_API.onrender.com/api/mensajes
```

**RESULTADO:** una lista JSON con mensajes o `[]`. La ruta raíz `/` no existe en este ejercicio y puede devolver 404; **eso no significa que el backend esté fallando**.

**T05 — Evidencia:** anota la URL de GET y captura logs de éxito, ocultando cualquier información sensible.


## EJ06 / T06 — Publicar React en Vercel, completar CORS y verificar todo

### Paso 6.1 — Entrar a Vercel
**DÓNDE:** navegador → **https://vercel.com** o **https://vercel.com/new**. Inicia sesión o crea una cuenta autorizada. En el panel selecciona **Add New → Project** o **New Project**, conecta GitHub y busca el repositorio `s14-mensajes-cloud`. Pulsa **Import**.

### Paso 6.2 — Indicar cuál carpeta contiene la web
**DÓNDE:** formulario de importación de Vercel. Indica **Root Directory = `frontend`** (elige **Edit** si hace falta). Comprueba la detección de **Framework Preset: Vite**, **Install Command: `npm install`**, **Build Command: `npm run build`**, **Output Directory: `dist`**. **POR QUÉ:** Vercel debe construir React; si apunta a la raíz del repositorio, no encontrará el `package.json` que corresponde al frontend.

### Paso 6.3 — Indicar la URL de Render ANTES de desplegar
**DÓNDE:** sección **Environment Variables** del proyecto en Vercel. Agrega la variable:

```text
KEY:   VITE_API_URL
VALUE: https://TU_API.onrender.com
```

**ACCIONES:** reemplaza el valor por tu URL real de Render **SIN `/api/mensajes` ni barra final**, selecciona Production si se ofrece y guarda. **POR QUÉ:** el código `App.jsx` añade por sí mismo `/api/mensajes`, y Vite incorpora esta URL cuando compila. **NO coloques `MONGODB_URI` ni contraseñas en variables `VITE_`.**

### Paso 6.4 — Pulsar Deploy y abrir la web
**DÓNDE:** botón **Deploy**. Cuando la compilación termine con éxito, pulsa **Visit**. Copia la dirección asignada a tu web, similar a `https://s14-mensajes-cloud.vercel.app`.

**RESULTADO PARCIAL:** debe abrir el formulario React. Si ves «Failed to fetch» al principio, es posible que falte completar CORS con la dirección exacta de esta web. Esto se resuelve en el siguiente paso.

### Paso 6.5 — Volver a Render y autorizar el origen real de Vercel
**DÓNDE:** otra pestaña → **https://dashboard.render.com** → tu servicio → **Environment → Add Environment Variable**. Configura:

```text
KEY:   FRONTEND_URL
VALUE: https://TU_FRONTEND.vercel.app
```

**POR QUÉ:** el frontend está servido desde otro dominio. El backend solo acepta navegadores cuyo origen esté en su lista CORS. El valor debe ser **la URL exacta que aparece en la barra del navegador, sin barra final**. Guarda y usa la opción de aplicar los cambios y volver a desplegar/reiniciar si corresponde. Comprueba los logs.

### Paso 6.6 — Prueba final de extremo a extremo
**DÓNDE:** regresa a la pestaña de Vercel y actualiza con F5:

1. Escribe `Hola desde Vercel` en el campo.
2. Haz clic en **Guardar**.
3. Comprueba que aparezca en la lista.
4. Recarga la página; el mensaje debe seguir ahí.
5. En otra pestaña abre `https://TU_API.onrender.com/api/mensajes`; debe verse en JSON.
6. En Atlas → **Database → Browse Collections**, abre la base `s14_mensajes` y la colección `mensajes` para comprobar el documento almacenado.

**POR QUÉ ESA PRUEBA ES IMPORTANTE:** abrir solo la página web demuestra que Vercel publicó el frontend; guardar y recargar demuestra conjuntamente Vercel + Render + Atlas.

### Paso 6.7 — Verificar los cambios posteriores al despliegue
**CAMBIO DE CÓDIGO:** guardar, luego desde la raíz `git add .`, `git commit -m "Cambio de clase"`, `git push`; Vercel y Render pueden publicar automáticamente según la configuración.

**CAMBIO DE `VITE_API_URL`:** en **Vercel → Project Settings → Environment Variables**, corrige el valor y ejecuta **Redeploy**: no basta con cambiar la variable porque Vite la aplica en compilación.

**CAMBIO DE `FRONTEND_URL` o `MONGODB_URI`:** en **Render → Environment**, guarda/aplica cambios y verifica nuevo arranque y logs. No subas `.env` a GitHub.

**T06 — Entrega:** (1) URL de Vercel; (2) URL de GET en Render; (3) captura del mensaje ficticio persistiendo tras recarga; (4) captura de la colección Atlas sin credenciales; (5) explicación de `Root Directory` para cada servicio.


## Problemas frecuentes: qué revisar antes de pedir ayuda

| Qué observas | Dónde mirar | Qué corregir |
|---|---|---|
| `npm install` falla | Terminal y `package.json` de esa carpeta | Confirma ruta correcta y JSON válido |
| `npm run check` falla | `backend/server.js` | Copia íntegro el código y revisa llaves/comillas |
| `Falta MONGODB_URI` | `backend/.env` o Render Environment | Crear variable con nombre exacto y valor real privado |
| `MongoServerSelectionError` | Logs / Atlas Network Access | IP, DNS, conectividad y cadena URI |
| Backend abre `/` y muestra 404 | URL utilizada | Usa `/api/mensajes` (solo hay dos rutas) |
| Carga React pero no datos | F12 → Network y Render Logs | `VITE_API_URL` debe apuntar a Render |
| Error CORS | Consola F12 y Render Environment | `FRONTEND_URL` debe coincidir exactamente con origen Vercel |
| Error 400 en POST | F12 → Network → Response | Escribe texto real de 1–100 caracteres |
| No aparecen cambios de variable | Vercel / Render deployments | Recompilar frontend o aplicar cambios al backend |
| Se publicó `.env` por error | Historial Git y panel de Atlas | Revocar y rotar credenciales; limpiar el historial adecuadamente |

## Resumen de carpetas al terminar

```text
s14-mensajes-cloud/
├── .gitignore                     ← archivo de exclusiones para Git
├── backend/
│   ├── package.json               ← comandos y librerías Express
│   ├── package-lock.json          ← creado automáticamente con npm install
│   ├── server.js                  ← GET y POST
│   ├── .env.example               ← plantilla pública
│   ├── .env                       ← valores reales PRIVADOS, no se envía a GitHub
│   └── node_modules/              ← creado por npm, no se envía
└── frontend/
    ├── package.json               ← comandos y librerías React/Vite
    ├── package-lock.json          ← creado automáticamente
    ├── index.html                 ← punto de entrada HTML
    ├── .env.example               ← plantilla pública
    ├── .env                       ← URL local, no se envía
    ├── dist/                      ← generado por npm run build, no se envía
    ├── node_modules/              ← no se envía
    └── src/
        ├── main.jsx              ← monta React en HTML
        └── App.jsx               ← formulario, GET y POST
```

## Validación del aprendizaje: antes de entregar explica con tus palabras
- ¿Qué hace `npm install` y por qué **NO** se sube `node_modules/`?
- ¿Qué ejecuta `npm start` en backend y qué ejecuta `npm run build` en frontend?
- ¿Por qué `frontend/.env` contiene una URL, pero `backend/.env` contiene una conexión privada?
- ¿Por qué `VITE_API_URL` se define en Vercel, mientras `MONGODB_URI` se define en Render?
- ¿Por qué `Root Directory=frontend` en Vercel y `Root Directory=backend` en Render?
- ¿Por qué recargar la web comprueba persistencia y no solo publicación?

## Recursos de referencia
- Render — `https://render.com/docs/deploy-node-express-app`
- Vercel + Vite — `https://vercel.com/docs/frameworks/frontend/vite`
- Atlas Free — `https://www.mongodb.com/docs/atlas/tutorial/deploy-free-tier-cluster/`

**Nota sobre la PPT de sesión 14:** GitHub Actions se presenta allí como extensión opcional. En este laboratorio mínimo se reserva tiempo para comprobar correctamente Atlas, Render y Vercel, sin agregar un tercer endpoint ni otra funcionalidad.

