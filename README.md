# Planos de cuartos

Planificador de cuartos en un solo archivo HTML: plano 2D a escala, vista 3D, especificaciones, revisión de espacios, cotas y presupuesto por fases. Funciona sin internet y se instala como app en Android.

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa |
| `manifest.webmanifest` | Nombre, colores e íconos para instalarla como app |
| `sw.js` | Guarda la app en el teléfono para que abra sin internet |
| `icons/` | Íconos de la app (192 y 512 px, y uno «maskable» para Android) |
| `.nojekyll` | Le dice a GitHub que publique los archivos tal cual |

## 1. Publicarla en GitHub Pages (una sola vez, mejor desde la computadora)

1. Crea una cuenta gratis en https://github.com/signup
2. Arriba a la derecha toca **+ › New repository**.
   - Nombre: `planos-cuartos`
   - Selecciona **Public** (GitHub Pages gratis requiere repositorio público).
   - No marques ninguna otra opción. Toca **Create repository**.
3. En la página del repositorio toca **uploading an existing file** (o **Add file › Upload files**).
4. Descomprime el ZIP en la computadora y **arrastra el contenido de la carpeta** (no el ZIP): `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll` y la carpeta `icons`.
   - El archivo `.nojekyll` está oculto en algunas computadoras. En Mac: Cmd+Shift+. para verlo. Si no lo ves, no pasa nada: la app funciona igual.
5. Abajo toca **Commit changes**.
6. Ve a **Settings › Pages**. En **Build and deployment › Source** escoge **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y toca **Save**.
7. Espera 1 o 2 minutos y recarga esa página. Arriba saldrá el enlace:
   `https://TU-USUARIO.github.io/planos-cuartos/`

## 2. Instalarla en Android

1. Abre ese enlace en **Chrome** en el teléfono.
2. Toca el menú **⋮ › Instalar app** (en algunos teléfonos dice **Agregar a la pantalla principal**).
3. Se crea el ícono naranja **Planos**. Abre a pantalla completa y funciona sin internet después de abrirla una vez con conexión.

## 3. Pasar tus hojas a la app

La app guarda los datos en el teléfono, separados de la versión de Claude.

1. En la versión donde tienes tus hojas: **Más… › Exportar todas las hojas (.json)**.
2. Pasa el archivo al teléfono (Drive, correo o cable).
3. En la app: **Más… › Importar hojas desde archivo**. Se añaden, no reemplazan.

## 4. Actualizar la app cuando haya una versión nueva

1. En GitHub, abre el repositorio, toca **Add file › Upload files** y sube el `index.html` nuevo. **Commit changes**.
2. Abre `sw.js` en GitHub (ícono del lápiz), cambia `planos-v4` por `planos-v5` (o el siguiente número) y **Commit changes**.
3. En el teléfono, abre la app con internet. Saldrá el aviso de versión nueva; ciérrala y ábrela otra vez.

Si no cambias el número en `sw.js`, los teléfonos pueden seguir mostrando la versión vieja.

## 5. Respaldo y privacidad

- **Respaldo:** exporta tus hojas (.json) cada vez que hagas cambios importantes y guárdalas en Drive. Si Android se queda sin espacio puede borrar datos de apps web; la app pide almacenamiento persistente para evitarlo, pero el respaldo es tu seguro.
- **Privacidad:** el repositorio es público. Cualquiera con el enlace puede ver la app vacía, pero **no** tus datos, que se quedan en tu teléfono.
- **No subas a GitHub un HTML creado con «Guardar HTML con todas las hojas»**: ese archivo lleva tus planos adentro y quedarían públicos. Sube siempre el `index.html` limpio.

## 6. Opcional: publicarla en Google Play

1. Con la app ya publicada en GitHub Pages, entra a https://www.pwabuilder.com y pega tu enlace.
2. Escoge **Android** y descarga el paquete que genera.
3. Para subirlo a Google Play necesitas una cuenta de desarrollador de Google Play (tiene un pago único de registro) y seguir los pasos de la consola de Play.

Para uso personal no hace falta: instalarla desde Chrome (paso 2) es suficiente.

## Problemas comunes

| Problema | Solución |
|---|---|
| El enlace da error 404 | Espera 2–3 minutos después del paso 6 y confirma que `index.html` está en la raíz, no dentro de otra carpeta. |
| No sale «Instalar app» | Ábrela en Chrome (no en el navegador de Facebook o WhatsApp) y confirma que el enlace empieza con `https://`. |
| Sigue saliendo la versión vieja | Cambia el número en `sw.js` (paso 4.2) y abre la app con internet dos veces. |
| Los íconos no salen | Confirma que subiste la carpeta `icons` completa con los 3 PNG. |
