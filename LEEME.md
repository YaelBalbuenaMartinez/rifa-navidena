# Rifa de Regalos Sorpresa — versión pública

Página estática: no necesita servidor propio ni que nadie tenga cuenta.
Guarda las sugerencias en Firebase Realtime Database usando su API REST,
sin SDK ni librerías externas.

## Archivos

- `index.html` — la página completa.
- `config.js` — aquí va la URL de tu base de datos (lo único que hay que editar).
- `reglas-firebase.json` — las reglas de seguridad que hay que pegar en Firebase.

## Paso 1 — Crear la base de datos (una sola vez, gratis, sin tarjeta)

1. Entra a <https://console.firebase.google.com> con tu cuenta de Google.
2. **Crear un proyecto** → ponle `rifa-navidena` → puedes desactivar Google Analytics.
3. En el menú de la izquierda: **Compilación → Realtime Database** → **Crear base de datos**.
4. Ubicación: la más cercana (Estados Unidos sirve). Empieza en **modo bloqueado**.
5. Pestaña **Reglas** → borra lo que haya → pega el contenido de `reglas-firebase.json` → **Publicar**.
6. Arriba de la tabla de datos aparece la URL de la base. Cópiala. Se ve así:
   `https://rifa-navidena-default-rtdb.firebaseio.com`

## Paso 2 — Conectar la página

Abre `config.js` y pega la URL entre las comillas:

```js
window.RIFA_DB = "https://rifa-navidena-default-rtdb.firebaseio.com";
```

## Paso 3 — Publicar

Sube los tres archivos (`index.html`, `config.js`, `reglas-firebase.json`) a un
repositorio público de GitHub y activa **Settings → Pages → Deploy from a branch
→ main / (root)**. En un par de minutos queda en
`https://<tu-usuario>.github.io/<repo>/`.

Cualquier persona abre ese enlace desde cualquier celular, sin cuenta de nada.

## Probar sin ensuciar los datos

Agrega `#demo` al final del enlace: la página se llena con participantes de
prueba y no guarda nada.

## Notas

- Las reglas dejan que cualquiera con el enlace lea y escriba en la lista.
  Es lo que permite que nadie tenga que crear cuenta. Para una rifa familiar
  está bien; no pongas ahí datos que no quieras que vea quien tenga el enlace.
- Para borrar todo y volver a empezar: en la consola de Firebase, Realtime
  Database, borra el nodo `wishlists`.
- El límite gratuito (1 GB guardado, ~10 GB de descarga al mes) le queda enorme
  a un intercambio de cualquier tamaño.
