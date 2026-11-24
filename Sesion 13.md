# FASE 13 — Guía del estudiante · Sesión 13

**Curso:** Programación Web Avanzada · **Institución:** ISIL · **Lideratec Academy**  
**Tema de la PPT:** Preparación de aplicaciones para producción · **Duración:** 120 minutos.  
**Caso integrador:** Catálogo React que se construye para desarrollo y producción con Webpack y Babel; optimiza sus módulos, configura valores públicos por entorno y registra incidencias básicas.

> **Producto observable:** `npm run build` genera `dist/` con archivos JavaScript minificados y nombres con hash; al pulsar «Mostrar detalle» se carga un módulo adicional; el entorno y los registros cambian entre desarrollo y producción.

## 1. Propósito de la sesión (lectura inicial)

Hasta ahora hemos desarrollado interfaces React que funcionan en nuestro equipo. Sin embargo, entregar el código fuente de una aplicación no equivale a preparar una versión para los usuarios. En desarrollo necesitamos mensajes y herramientas de depuración; en producción necesitamos archivos procesados, una carga eficiente y una configuración coherente. Si enviamos todos los módulos de una vez, podríamos descargar funciones que aún nadie necesita. Si escribimos una URL de prueba de forma fija, podríamos publicar una aplicación apuntando al servicio equivocado. Y si no registramos errores, será más difícil explicar un problema real.

En esta sesión construiremos un catálogo pequeño para concentrarnos en el proceso de preparación, no en una interfaz compleja. Primero aprenderemos a usar **Webpack**, que reúne los módulos y genera los archivos que recibe el navegador, y **Babel**, que transforma JSX y sintaxis moderna durante la compilación. Después compararemos desarrollo y producción: **Terser** minificará los archivos, el **hash de contenido** ayudará a controlar la caché, y la **carga diferida** evitará que el detalle se descargue antes de solicitarlo. Finalmente, separaremos la configuración pública según el entorno y crearemos un logger que distinga mensajes informativos de errores.

No instalaremos un servicio externo de monitoreo ni construiremos una API: el objetivo es comprender y verificar cada mecanismo desde el navegador y la terminal.

## 2. ¿Qué aprenderás y cómo demostrarás el resultado?

Al terminar podrás explicar qué hace cada dependencia; construir una página React con Webpack y Babel; comparar un build de desarrollo con uno de producción; identificar un archivo cargado de forma diferida; distinguir configuración pública de secretos; y comprobar qué mensajes aparecen en la consola. Comprender el proceso significa poder predecir qué cambia al modificar `mode`, importar un módulo de manera dinámica o variar un archivo `.env`, y demostrarlo con una ejecución.

## 3. Antes de comenzar

Necesitas Node.js y npm instalados, Visual Studio Code y un navegador con herramientas de desarrollador. Comprueba el entorno escribiendo `node -v` y `npm -v` en una terminal. Usaremos **dos terminales** cuando se indique: una para el servidor y otra para construir el proyecto. Los comandos se ejecutan desde la carpeta raíz `s13-catalogo-produccion`, salvo que se indique lo contrario.

**Importante:** las variables inyectadas en un paquete frontend son visibles para cualquier usuario. `.env` no protege secretos incluidos en el bundle. Nunca coloques contraseñas, tokens privados ni llaves secretas en `PUBLIC_*`. En este ejemplo solo habrá etiquetas y URLs públicas. Para claves privadas se requiere un backend seguro.

**Mapa de tiempos:** bloque A (EJ01–EJ04), 65 minutos: compilación y optimización; bloque B (EJ05–EJ06), 45 minutos: configuración y registro; comprobación y cierre, 10 minutos. Los seis ejemplos son etapas de un **único proyecto**, no seis proyectos nuevos.

## 4. Iniciar el proyecto: escribe estos comandos en orden

Abre VS Code, abre una terminal integrada y ejecuta:


```bash
mkdir s13-catalogo-produccion
cd s13-catalogo-produccion
npm init -y
npm install react@19 react-dom@19
npm install -D webpack@5 webpack-cli@6 webpack-dev-server@5 @babel/core@7 @babel/preset-env@7 @babel/preset-react@7 babel-loader@10 html-webpack-plugin@5 terser-webpack-plugin@5 dotenv@16
npm pkg set scripts.dev="webpack serve --mode development"
npm pkg set scripts.build="webpack --mode production"
npm pkg set scripts.build:dev="webpack --mode development"
npm pkg set scripts.preview="npx serve dist -l 4173"
```


`mkdir` crea el directorio y `cd` entra en él. `npm init -y` crea `package.json`, archivo que identifica el proyecto, dependencias y scripts; **no instala paquetes**. `npm install react react-dom` instala React y el renderizador del navegador. `-D` marca herramientas necesarias para desarrollar o compilar, no librerías que debamos importar desde el navegador en tiempo de ejecución.

**¿Para qué sirve cada instalación?** `webpack` empaqueta dependencias; `webpack-cli` permite ejecutar la orden `webpack`; `webpack-dev-server` publica la versión de desarrollo; `@babel/core` ejecuta transformaciones; `@babel/preset-env` interpreta JavaScript moderno según objetivos de compatibilidad; `@babel/preset-react` entiende JSX; `babel-loader` conecta Babel con Webpack; `html-webpack-plugin` crea el HTML final con referencias a los bundles; `terser-webpack-plugin` minifica JavaScript; `dotenv` lee archivos `.env` **dentro de Node durante la compilación**, no en el navegador.

Las cuatro órdenes `npm pkg set` añaden scripts a `package.json` sin editar manualmente JSON: `dev` inicia el servidor local; `build` produce la versión optimizada; `build:dev` genera una compilación comparativa; `preview` sirve el directorio `dist` con `serve` mediante `npx` (puede pedir confirmar la descarga de la herramienta; alternativamente usa `npx --yes serve dist -l 4173`). Esto no implementa un backend.

Crea manualmente `public`, `src` y `src/utils` con el explorador de VS Code. Crea los archivos exactamente con las rutas que aparecen a continuación. `node_modules/` y `dist/` se generan: **no se escriben manualmente ni se entregan**.

## EJ01 ↔ T01 · Primera compilación de React con Babel y Webpack (20 min)

**Situación.** El navegador no interpreta directamente nuestro archivo JSX como una página lista para entregar. Babel debe transformar JSX y Webpack debe encontrar el punto de entrada, recorrer los imports y crear un bundle.

**Paso 1.** En la raíz crea `.babelrc` y escribe exactamente:


```json
{
  "presets": ["@babel/preset-env", "@babel/preset-react"]
}
```


Las `presets` agrupan transformaciones: `preset-env` para sintaxis JavaScript y `preset-react` para JSX. No agregamos polyfills automáticos ni prometemos compatibilidad universal: dependerá de los navegadores objetivos.

**Paso 2.** En `public/index.html` escribe:


```html
<!doctype html>
<html lang="es">
  <head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Catálogo optimizado</title></head>
  <body><div id="root"></div></body>
</html>
```


`<div id="root">` es el contenedor donde React montará la interfaz; el plugin HTML construirá la página final con la referencia al JavaScript generado.

**Paso 3.** Crea `src/index.jsx`:


```jsx
import React from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';

createRoot(document.getElementById('root')).render(<App />);
```


`createRoot` conecta React con `#root`; `render(<App />)` pinta el componente, y el `import` obliga al empaquetador a incluir las dependencias necesarias.

**Paso 4.** Crea `src/App.jsx`:


```jsx
import React from 'react';

export default function App() {
  return <main><h1>Catálogo preparado para producción</h1><p>Proyecto React funcionando.</p></main>;
}
```


Una función componente devuelve JSX; Babel transformará esa sintaxis para que el navegador reciba JavaScript ejecutable.

**Paso 5.** Crea `webpack.config.js`:


```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  mode: 'development',
  entry: './src/index.jsx',
  output: { path: path.resolve(__dirname, 'dist'), filename: 'bundle.js', clean: true },
  resolve: { extensions: ['.js', '.jsx'] },
  module: {
    rules: [{ test: /\.jsx?$/, exclude: /node_modules/, use: 'babel-loader' }],
  },
  plugins: [new HtmlWebpackPlugin({ template: './public/index.html' })],
  devServer: { port: 3000, open: false },
};
```


**Lectura de configuración:** `entry` es el punto inicial; `output.path` identifica la carpeta destino; `filename` nombra el bundle; `clean` borra archivos anteriores de esa carpeta; `resolve.extensions` permite importar sin escribir `.jsx`; `module.rules` aplica `babel-loader` a `.js` y `.jsx`, excluyendo dependencias; `HtmlWebpackPlugin` enlaza el HTML con el bundle; `devServer.port` define el puerto local. La expresión regular `/\.jsx?$/` significa extensión `.js` o `.jsx`.

**Prueba EJ01.** En la terminal ejecuta `npm run dev`; abre `http://localhost:3000` y verifica el título «Catálogo preparado para producción». Para detener el servidor, presiona **Ctrl+C**. Si la terminal informa que ya se usa el puerto 3000, detén el proceso anterior. La URL solo existe mientras el servidor está ejecutándose.

**T01 (espejo):** cambia el texto del párrafo del componente a «Mi primera compilación con Babel». Predice qué se actualizará y compruébalo en el navegador; después restaura el texto del EJ01 antes de continuar.

## EJ02 ↔ T02 · Compilar para producción, minificar y controlar caché (15 min)

**Situación.** El servidor de desarrollo favorece la depuración, no el tamaño de la entrega. Ahora distinguiremos el build final y usaremos `contenthash` para que el nombre de un archivo cambie cuando cambie su contenido.

Detén `npm run dev`. **Reemplaza por completo** `webpack.config.js` con:


```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const TerserPlugin = require('terser-webpack-plugin');

module.exports = (_env, argv) => {
  const produccion = argv.mode === 'production';
  return {
    mode: produccion ? 'production' : 'development',
    entry: './src/index.jsx',
    output: {
      path: path.resolve(__dirname, 'dist'),
      filename: 'js/[name].[contenthash:8].js',
      chunkFilename: 'js/[name].[contenthash:8].chunk.js',
      clean: true,
    },
    resolve: { extensions: ['.js', '.jsx'] },
    module: { rules: [{ test: /\.jsx?$/, exclude: /node_modules/, use: 'babel-loader' }] },
    plugins: [new HtmlWebpackPlugin({ template: './public/index.html' })],
    optimization: {
      minimize: produccion,
      minimizer: [new TerserPlugin({ extractComments: false })],
      splitChunks: { chunks: 'all' },
    },
    devtool: produccion ? false : 'eval-source-map',
    devServer: { port: 3000, open: false, hot: true },
  };
};
```


El parámetro `argv.mode` identifica qué comando usamos. Con `npm run build`, `produccion` vale `true`: Webpack minifica con Terser y desactiva el source map de esta demostración. `optimization.splitChunks` permite separar módulos compartidos; `chunkFilename` nombra los fragmentos adicionales; `contenthash:8` inserta los primeros ocho caracteres del hash. **Un hash no cifra ni protege los archivos**: ayuda a invalidar caché cuando el contenido cambia. `extractComments: false` evita un archivo separado de comentarios de licencia generado por este minificador; respeta siempre las obligaciones de licencia al publicar.

**Prueba EJ02.** Ejecuta `npm run build` y abre la carpeta `dist/`: deben aparecer `index.html` y archivos JS dentro de `dist/js/`. Después ejecuta `npm run build:dev` y compara el número y aspecto de archivos; por último repite `npm run build`, porque necesitaremos la versión de producción para las siguientes verificaciones. El tamaño concreto puede variar según versiones instaladas.

**T02 (espejo):** identifica el cambio en `dist/js` al editar el título de `App.jsx` y recompilar con `npm run build`. Explica por qué el hash del archivo afectado cambia. Restaura el título original al terminar.

## EJ03 ↔ T03 · Code splitting y lazy loading (15 min)

**Situación.** El catálogo puede presentar información básica sin descargar desde el inicio el módulo de detalle. `import('./Detalle')` indica una importación dinámica; `React.lazy` prepara el componente y `Suspense` presenta una espera temporal.

**Paso 1.** Crea `src/Detalle.jsx`:


```jsx
import React from 'react';

export default function Detalle() {
  return <section><h2>Detalle diferido</h2><p>Este componente se carga al pulsar «Mostrar detalle».</p></section>;
}
```


**Paso 2.** Reemplaza por completo `src/App.jsx`:


```jsx
import React, { lazy, Suspense } from 'react';

const Detalle = lazy(() => import('./Detalle'));

export default function App() {
  const [mostrar, setMostrar] = React.useState(false);
  return (
    <main>
      <h1>Catálogo preparado para producción</h1>
      <button onClick={() => setMostrar((anterior) => !anterior)}>
        {mostrar ? 'Ocultar' : 'Mostrar'} detalle
      </button>
      {mostrar && (
        <Suspense fallback={<p>Cargando módulo de detalle...</p>}>
          <Detalle />
        </Suspense>
      )}
    </main>
  );
}
```


`useState(false)` comienza con el detalle oculto; el botón invierte el estado; `mostrar &&` renderiza el módulo solo cuando se requiere. `Suspense` debe envolver el componente que se cargará dinámicamente.

**Prueba EJ03.** Ejecuta `npm run build`; verifica que se genera al menos un `.chunk.js` adicional. Luego ejecuta `npm run preview` y abre `http://localhost:4173`. En DevTools → **Network**, filtra por JS, recarga la página y pulsa «Mostrar detalle». Debe solicitarse un fragmento adicional al primer acceso. Detén el servidor con Ctrl+C.

**T03 (espejo):** modifica el fallback de Suspense por «Preparando ficha del producto…»; explica cuándo podría observarse. Restaura el texto original tras la prueba.

## EJ04 ↔ T04 · Módulos ES y tree shaking (15 min)

**Situación.** No basta con dividir archivos: también conviene no conservar funciones exportadas que nadie utiliza. Los imports y exports de módulos ES permiten que el optimizador determine qué código es prescindible.

**Paso 1.** Crea `src/utils/formato.js`:


```js
export function formatearPrecio(valor) {
  return new Intl.NumberFormat('es-PE', { style: 'currency', currency: 'PEN' }).format(valor);
}

export function funcionDeDemostracionNoUsada() {
  return 'Esta exportación no se importa en la aplicación';
}
```


La primera función presenta un precio peruano en soles. La segunda se exporta deliberadamente para estudiar un caso de código no utilizado; la aplicación **no la importa**.

**Paso 2.** Reemplaza `src/App.jsx` por esta versión, que conserva la carga diferida y añade el precio:


```jsx
import React, { lazy, Suspense } from 'react';
import { formatearPrecio } from './utils/formato';

const Detalle = lazy(() => import('./Detalle'));

export default function App() {
  const [mostrar, setMostrar] = React.useState(false);
  return (
    <main>
      <h1>Catálogo preparado para producción</h1>
      <p>Producto: teclado ergonómico — {formatearPrecio(149.9)}</p>
      <button onClick={() => setMostrar((anterior) => !anterior)}>
        {mostrar ? 'Ocultar' : 'Mostrar'} detalle
      </button>
      {mostrar && (
        <Suspense fallback={<p>Cargando módulo de detalle...</p>}>
          <Detalle />
        </Suspense>
      )}
    </main>
  );
}
```


**Prueba EJ04.** Ejecuta `npm run build`. Debe mostrarse el precio con formato monetario al ejecutar `npm run preview`. Webpack puede eliminar exportaciones no utilizadas en producción, aunque la confirmación rigurosa se hace analizando el bundle y sus módulos; **no uses una búsqueda de texto minificado como prueba concluyente**. El resultado concreto depende de las optimizaciones y efectos laterales.

**T04 (espejo):** crea temporalmente una segunda importación que utilice `funcionDeDemostracionNoUsada` y explica por qué deja de ser candidata obvia a eliminación. Devuelve el archivo a su estado EJ04 antes de proseguir.

## EJ05 ↔ T05 · Variables de entorno públicas sin revelar secretos (20 min)

**Situación.** Queremos una URL de referencia diferente para pruebas y producción, sin modificar manualmente el componente cada vez que compilamos. En este proyecto Webpack leerá archivos `.env` desde Node y expondrá **solo dos claves permitidas** mediante DefinePlugin.

**Paso 1.** En la raíz crea `.env.development`:


```dotenv
PUBLIC_APP_ENV=desarrollo
PUBLIC_API_BASE_URL=http://localhost:4000
```


**Paso 2.** Crea `.env.production`:


```dotenv
PUBLIC_APP_ENV=produccion
PUBLIC_API_BASE_URL=https://api.ejemplo.invalid
```


El dominio `.invalid` es deliberadamente un ejemplo no operativo: el catálogo no realiza peticiones HTTP. Las variables son **públicas** y la compilación las sustituye por literales; cambiar `.env.production` después de compilar **no** modifica `dist/` hasta volver a ejecutar `npm run build`.

**Paso 3.** Reemplaza completamente `webpack.config.js` por esta versión definitiva:


```js
const path = require('path');
const webpack = require('webpack');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const TerserPlugin = require('terser-webpack-plugin');
const dotenv = require('dotenv');

module.exports = (_env, argv) => {
  const produccion = argv.mode === 'production';
  const nombreArchivo = produccion ? '.env.production' : '.env.development';
  const variables = dotenv.config({ path: path.resolve(__dirname, nombreArchivo) }).parsed || {};

  return {
    mode: produccion ? 'production' : 'development',
    entry: './src/index.jsx',
    output: {
      path: path.resolve(__dirname, 'dist'),
      filename: 'js/[name].[contenthash:8].js',
      chunkFilename: 'js/[name].[contenthash:8].chunk.js',
      clean: true,
    },
    resolve: { extensions: ['.js', '.jsx'] },
    module: {
      rules: [{ test: /\.jsx?$/, exclude: /node_modules/, use: 'babel-loader' }],
    },
    plugins: [
      new HtmlWebpackPlugin({ template: './public/index.html' }),
      new webpack.DefinePlugin({
        'process.env.PUBLIC_APP_ENV': JSON.stringify(variables.PUBLIC_APP_ENV || 'desconocido'),
        'process.env.PUBLIC_API_BASE_URL': JSON.stringify(variables.PUBLIC_API_BASE_URL || ''),
      }),
    ],
    optimization: {
      minimize: produccion,
      minimizer: [new TerserPlugin({ extractComments: false })],
      splitChunks: { chunks: 'all' },
    },
    devtool: produccion ? false : 'eval-source-map',
    devServer: { port: 3000, open: false, hot: true },
  };
};
```


**Lee los cambios:** `require('dotenv')` lee pares clave-valor **desde el proceso Node que ejecuta Webpack**. La función selecciona `.env.production` o `.env.development`; `DefinePlugin` sustituye únicamente las expresiones `process.env.PUBLIC_APP_ENV` y `process.env.PUBLIC_API_BASE_URL` del código cliente. No expone `process.env` entero. La convención `PUBLIC_` es didáctica: **no es una función automática de Webpack**, y ningún prefijo vuelve secreta una variable.

**Paso 4.** Reemplaza `src/App.jsx` con:


```jsx
import React, { lazy, Suspense } from 'react';
import { formatearPrecio } from './utils/formato';

const Detalle = lazy(() => import('./Detalle'));

export default function App() {
  const [mostrar, setMostrar] = React.useState(false);
  const entorno = process.env.PUBLIC_APP_ENV;
  const api = process.env.PUBLIC_API_BASE_URL;
  return (
    <main>
      <h1>Catálogo preparado para producción</h1>
      <p>Producto: teclado ergonómico — {formatearPrecio(149.9)}</p>
      <p>Entorno público: <strong>{entorno}</strong></p>
      <p>URL de referencia de API: <code>{api}</code></p>
      <button onClick={() => setMostrar((anterior) => !anterior)}>
        {mostrar ? 'Ocultar' : 'Mostrar'} detalle
      </button>
      {mostrar && (
        <Suspense fallback={<p>Cargando módulo de detalle...</p>}>
          <Detalle />
        </Suspense>
      )}
    </main>
  );
}
```


**Prueba EJ05.** Ejecuta `npm run dev` y verifica «desarrollo» y `http://localhost:4000`. Detén con Ctrl+C. Ejecuta `npm run build`, luego `npm run preview`: ahora debe verse «produccion» y la URL del dominio `.invalid`. El cambio se comprueba reconstruyendo el bundle, no refrescando una página con el `.env` editado.

**T05 (espejo):** cambia temporalmente `PUBLIC_APP_ENV` en `.env.development` a `laboratorio`; reinicia `npm run dev` y verifica el texto. Luego restáuralo. Explica por qué nunca se usaría esta técnica para una contraseña.

## EJ06 ↔ T06 · Logs y captura básica de errores (15 min)

**Situación.** En desarrollo es útil observar eventos frecuentes; en producción debemos evitar ruido innecesario sin perder advertencias y errores. Implementaremos un logger pequeño y escucharemos errores globales del navegador. **Esto no constituye un sistema remoto de monitoreo**.

**Paso 1.** Crea `src/utils/logger.js`:


```js
const esDesarrollo = process.env.PUBLIC_APP_ENV === 'desarrollo';

export const logger = {
  debug: (...datos) => { if (esDesarrollo) console.debug('[DEBUG]', ...datos); },
  info: (...datos) => { if (esDesarrollo) console.info('[INFO]', ...datos); },
  warn: (...datos) => console.warn('[WARN]', ...datos),
  error: (...datos) => console.error('[ERROR]', ...datos),
};
```


`esDesarrollo` se calcula a partir de la variable pública inyectada. `debug` e `info` muestran mensajes solo en desarrollo; `warn` y `error` los muestran en ambos entornos. `...datos` acepta varios argumentos, igual que `console.log`. Nunca registres contraseñas, JWT, cookies ni datos personales sensibles.

**Paso 2.** Reemplaza `src/index.jsx` por la versión final:


```jsx
import React from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';
import { logger } from './utils/logger';

window.addEventListener('error', (event) => {
  logger.error('Error global:', event.message);
});
window.addEventListener('unhandledrejection', (event) => {
  logger.error('Promesa rechazada:', String(event.reason));
});

createRoot(document.getElementById('root')).render(<App />);
```


`addEventListener('error', ...)` atiende errores no manejados del navegador y `unhandledrejection` rechazos de promesas no gestionados. Son una observación básica en el cliente; no garantizan capturar todas las fallas ni envían eventos a un servidor.

**Paso 3.** Reemplaza `src/App.jsx` por la versión final:


```jsx
import React, { lazy, Suspense } from 'react';
import { formatearPrecio } from './utils/formato';
import { logger } from './utils/logger';

const Detalle = lazy(() => import('./Detalle'));

export default function App() {
  const [mostrar, setMostrar] = React.useState(false);
  const entorno = process.env.PUBLIC_APP_ENV;
  const api = process.env.PUBLIC_API_BASE_URL;

  function alternarDetalle() {
    logger.info('El usuario cambió la vista del detalle');
    setMostrar((anterior) => !anterior);
  }

  function revisarConfiguracion() {
    logger.warn('La URL pública de la API es configuración, no una credencial');
  }

  return (
    <main style={{ fontFamily: 'Arial, sans-serif', maxWidth: 700, margin: '48px auto', padding: 16 }}>
      <h1>Catálogo preparado para producción</h1>
      <p>Producto: teclado ergonómico — {formatearPrecio(149.9)}</p>
      <p>Entorno público: <strong>{entorno}</strong></p>
      <p>URL de referencia de API: <code>{api}</code></p>
      <button onClick={alternarDetalle}>{mostrar ? 'Ocultar' : 'Mostrar'} detalle</button>{' '}
      <button onClick={revisarConfiguracion}>Registrar advertencia</button>
      {mostrar && (
        <Suspense fallback={<p>Cargando módulo de detalle...</p>}>
          <Detalle />
        </Suspense>
      )}
    </main>
  );
}
```


`alternarDetalle` registra un evento informativo e invierte el estado; `revisarConfiguracion` genera una advertencia de ejemplo. El diseño usa estilos en línea solo para visualizar el resultado sin introducir otro pipeline de CSS.

**Paso 4.** Crea `.gitignore`:


```gitignore
node_modules/
dist/
.env.local
.env.*.local
```


Evita subir `node_modules` y `dist`. Los archivos `.env.development` y `.env.production` **solo contienen información pública en este ejercicio** y pueden versionarse según la política del equipo; `.env.local` y variantes locales sí se excluyen. Incluso si un `.env` se ignora, un secreto inyectado en el frontend seguiría expuesto.

**Prueba EJ06.** Ejecuta `npm run dev`, abre DevTools → **Console** y pulsa «Mostrar detalle»: verás `[INFO]`. Pulsa «Registrar advertencia»: verás `[WARN]`. Después detén el servidor, ejecuta `npm run build` y `npm run preview`. El botón «Mostrar detalle» seguirá funcionando, pero `[INFO]` ya no aparecerá; `[WARN]` sí. No es necesario provocar una falla real para validar los listeners.

**T06 (espejo):** añade temporalmente en `alternarDetalle` `logger.debug('Depuración de alternancia')` antes de `setMostrar`. Verifica que solo aparece en desarrollo; después restaura el archivo a la versión canónica.

## 5. Secuencia de validación final

Abre una terminal dentro de `s13-catalogo-produccion`. Ejecuta `npm run build` y confirma un mensaje de compilación exitosa. Abre `dist/index.html` en el editor y comprueba que contiene referencias a paquetes generados. Ejecuta `npm run preview`; visita `http://localhost:4173`. Debes observar el precio, la etiqueta «produccion», una URL de ejemplo y los dos botones. Abre DevTools → Network y pulsa «Mostrar detalle» para observar el fragmento adicional; abre Console para comprobar la advertencia. **No abras el archivo `dist/index.html` con doble clic**: sirve el directorio desde HTTP para que la carga de módulos funcione correctamente.

El resultado esperado es un laboratorio funcional que diferencia los objetivos de desarrollo y producción. No hemos implementado compresión HTTP, optimización de imágenes, un servicio externo tipo Sentry ni un despliegue real; la PPT los menciona como ampliaciones y aquí quedan para una sesión posterior.

## 6. Evidencia y entrega del estudiante

Entrega un ZIP con `src/`, `public/`, `webpack.config.js`, `.babelrc`, `.env.development`, `.env.production`, `.gitignore`, `package.json` y `package-lock.json` si existe. Adjunta capturas de (a) pantalla funcional; (b) terminal con build correcto; (c) archivos `dist/js`; (d) Network al cargar el detalle; (e) diferencias de Console entre desarrollo y producción. **No incluyas `node_modules/` ni `dist/` en el ZIP.** Indica en el README qué comprobaste y qué diferencia observaste.

## 7. Glosario rápido

**Bundle:** archivo JS producido al reunir módulos. **Transpilación:** transformación de sintaxis mediante Babel. **Minificación:** reducción del código eliminando elementos innecesarios. **Tree shaking:** eliminación de exports no usados cuando el empaquetador puede demostrarlo. **Code splitting:** creación de varios fragmentos. **Lazy loading:** descarga diferida al necesitar un componente. **Content hash:** parte del nombre de archivo derivada del contenido. **Build:** compilación para un entorno. **Log:** registro de un evento. **Monitoreo:** observación continuada del estado de una aplicación; nuestro ejercicio solo añade captura local básica.
