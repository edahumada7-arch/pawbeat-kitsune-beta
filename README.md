# 🦊 PawBeat: Kitsune Survivors — Beta Cerrada (`v0.9.17`)

Versión web + PWA móvil de prueba privada para **PawBeat: Kitsune Survivors**.

## 🔗 Enlace mágico de invitación
Comparte el enlace con el parámetro `?beta=KITSUNE26` para que tus testers entren directo desde el celular sin escribir ningún código:

`https://edahumada7-arch.github.io/pawbeat-kitsune-beta/?beta=KITSUNE26`

Si alguien entra a la URL sin el parámetro, verá la pantalla de **Beta Privada** solicitando el código (`KITSUNE26`).

## ⚙️ Cómo actualizar versión o rotar el código Beta
En [index.html](./index.html), busca y edita estas dos líneas:

```js
const GAME_VERSION = 'v0.9.17';
const BETA_INVITE_CODE = 'KITSUNE26';
```

Cambiar `BETA_INVITE_CODE` invalida automáticamente los pases guardados en navegadores anteriores hasta que reciban el nuevo enlace mágico.
