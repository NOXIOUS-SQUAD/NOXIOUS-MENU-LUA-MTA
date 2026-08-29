# NOXIOUS MENU LUA V1 👁️🔥

> Menu privado para MTA:SA | Diseño profesional, partículas, ESP, vuelo stealth y función exclusiva **DESTROYER TROLL**

![Version](https://img.shields.io/badge/version-3.0-green?style=for-the-badge)
![MTA](https://img.shields.io/badge/MTA:SA-1.5.9-blue?style=for-the-badge)
![Language](https://img.shields.io/badge/language-Lua-2C2D72?style=for-the-badge)
![Status](https://img.shields.io/badge/status-FIXED%20%26%20STEALTH-success?style=for-the-badge)

---

## 📸 Preview

| Menu Principal | Visual ESP | Extra - Destroyer |
|---|---|---|
| ![Menu 1](1.png) | ![Menu 2](2.png) | ![Menu 3](3.png) |

> **Key `P`** para abrir/cerrar | **F12 / DELETE** = PANIC instantáneo

---

## ✨ Presentación

**NOXIOUS MENU V3 Ultimate Edition** es un menu `client-side` para MTA:SA con interfaz profesional `dxDraw`, sistema de partículas, pestañas y funciones stealth pensadas para no ser detectadas por anti-cheats básicos. Incluye el modo exclusivo **DESTROYER TROLL**: vuelo sin volar + ametralladora de autos por la boca que explotan al impactar.

Esta versión **FIXED** corrige el error `setElementTurnVelocity (a nil value)` y optimiza todas las funciones para ser `100% pcall` y sin `triggerServerEvent` / `createVehicle` detectable.

---

## 🧩 Estructura del Proyecto

```
CHEAT MTA/
├── NOXIOUS MENU LUA.txt      # Código principal (1583 líneas) - Client-Side
├── 1.PNG                 # Screenshot Menu WEAPONS
├── 2.PNG                 # Screenshot Menu VISUAL / ESP
├── 3.PNG                 # Screenshot Menu EXTRA / Destroyer
└── README.md             # Este archivo
```

### Archivo Principal `NOXIOUS MENU LUA.txt`

| Bloque | Líneas | Descripción |
|---|---|---|
| **Config & Vars** | `1-65` | `showMenu`, `screenW/H`, flags `aimHit/antiStun`, `godMode`, `destroyerTroll`, timers stealth |
| **Compat Fix** | `66-96` | `safeSetTurnVelocity()` wrapper para `setElementAngularVelocity` / `setVehicleTurnVelocity` |
| **Destroyer Vars** | `98-106` | `destroyerShootTimer`, `destroyerLaunched`, `destroyerFlySpeed` |
| **Particles** | `108-165` | `initParticles()` 90 partículas `7-14px` + `drawParticleBackground()` con glow y líneas |
| **UI Engine** | `146-335` | `dxDrawRoundedRectangle`, `drawProfessionalButton`, `drawFeatureCard`, `drawProfessionalMenu` |
| **Tabs** | `249-324` | `WEAPONS (2)`, `VISUAL (10)`, `EXTRA (10)` |
| **Input** | `365-430` | `onClick` drag window, cambio de tabs, footer `DESACTIVAR TODO` + `PANIC` |
| **Extra - Nitro/TP** | `494-580` | `toggleNitro`, `teleportToAim` (fix `safeSetTurnVelocity`) |
| **TrolCar** | `585-638` | `toggleTrolCar` colisión con `safeSetTurnVelocity` |
| **Destroyer Troll** | `640-1089` | `getNearestVehicleForDestroyer`, `handleDestroyerFly` (SHIFT=avance horizontal), `destroyerShootOnce` (solo `mouse1`, spawn `5.8m`), `onDestroyerVehicleCollision` |
| **Weapons (2)** | `1091-1140` | Solo `AIM HIT` + `ANTI STUN` (resto eliminado) |
| **ESP** | `1300-1468` | `drawPlayerESP/drawVehicleESP/drawSkeleton` hasta `150m` |
| **Extra Toggles** | `1470-1623` | `toggleGodMode` stealth `cancelEvent`, `toggleInvisible`, `toggleInfiniteRun`, `repair/flip` |
| **Core** | `1624-1783` | `resetAllFeatures`, `panicHack`, `mainRender`, `onClientKeyHandler (P/F12)` |

---

## 🚀 Características

### ⚔️ WEAPONS (2/2)
- **AIM HIT** - Daño +25% extra al disparar (`onClientPlayerDamage`)
- **ANTI STUN** - No te tira de la moto/bici (`setPedCanBeKnockedOffBike`)

### 👁️ VISUAL (10)
- `PLAYER LINE/BOX/NAME/SKELETON/WEAPON/DISTANCE`
- `VEHICLE ESP/NAME/LINE/BOX` - BoundingBox 3D hasta 150m

### ✨ EXTRA (10)
- **GOD MODE** stealth (sin `setElementData`, solo `cancelEvent` + health 100)
- **INVISIBLE** `alpha 0`
- **INFINITE RUN** `sprint + oxygen` timer stealth
- **TELEPORT WAYPOINT** ray `processLineOfSight` + `safeSetTurnVelocity`
- **REPAIR / FLIP VEHICLE**
- **NITRO INFINITO** `addVehicleUpgrade 1010` con `nitroTimer` handle
- **FREEZE PLAYER** `toggleAllControls`
- **TROL CAR** explota vehículos/jugadores al chocar (fix `safeSetTurnVelocity`)
- **DESTROYER TROLL** `Vuelo stealth + dispara autos por la boca`
  - `W/A/S/D + SPACE/CTRL` + `SHIFT` turbo **horizontal** (no sube)
  - `CLICK IZQ` spamea autos del más cercano `5.8m` delante, `95` velocidad, explosión `7+3` y onda `45m`

### 🚨 PANIC
- Botón rojo **PANIC - ELIMINAR HACK** + `F12`/`DELETE`
- Mata todos los timers, remueve `onClientRender/Click/CursorMove/Key/PreRender`, `showCursor(false)`, `particles = {}`, deja jugador legit. `P` ya no abre nada.

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Uso |
|---|---|
| **Lua 5.1 (MTA)** | Lógica completa client-side |
| **MTA:SA API** | `getCameraMatrix`, `setElementPosition/Velocity`, `getPedBonePosition`, `processLineOfSight`, `createExplosion`, `blowVehicle`, `dxDraw*` |
| **dxLib** | `dxDrawRectangle/Circle/Line/Text`, `dxDrawRoundedRectangle` custom, `tocolor`, `guiGetScreenSize`, `getCursorPosition` |
| **Event System** | `onClientRender/PreRender`, `onClientClick`, `onClientKey`, `onClientVehicleCollision`, `onClientPlayerDamage`, `onClientResourceStart/Stop` |
| **Stealth** | `pcall()` 100%, sin `triggerServerEvent`/`createVehicle`/`setElementData`, timers con handle, `isElement` checks |

---

## 📥 Instalación (Usa executor de lua)

1. Usar ejecutor de lua, copiar todo el codigo y pegar en el executor
5. Ejecutalo y el menu abre a la tecla `P`

---

## 🎮 Uso

| Tecla | Acción |
|---|---|
| `P` | Abrir/Cerrar menu (arrastrable) |
| `W/A/S/D` | Vuelo Destroyer (dirección de cámara) |
| `SPACE` | Subir |
| `CTRL / C` | Bajar |
| `SHIFT` | Avanzar rápido horizontal (no sube) |
| `ALT` | Vuelo lento |
| `CLICK IZQ` | Destroyer: dispara autos (mantener para spam) |
| `F12` o `DELETE` | **PANIC** - Elimina hack instantáneo |
| Botón `PANIC` | Igual que F12 |

> **Tip Destroyer:** Mantén `CLICK IZQ` y mira con la cámara, los autos salen `5.8m` de tu boca y explotan al chocar. Si sueltas `CLICK` sigue volando sin disparar.

---

## 🛡️ Anti-Cheat

- `safeSetTurnVelocity` para `setElementTurnVelocity(nil)`
- Sin `setElementData("godmode")`, sin `health 1000`, sin `9999 ammo` spam
- Timers con handle y `killTimer` en `reset/panic/resourceStop`
- Solo `mouse1` dispara (CTRL ya no dispara)
- Vehículos reutilizados, no `createVehicle`

---

## ⚠️ Disclaimer

Solo para fines educativos y pruebas en servidores propios. El uso en servidores públicos puede violar sus normas y causar baneo. Úsa bajo tu responsabilidad.

---

**NOXIOUS MENU © 2026 | VERSION 1 | DISCORD: discord.gg/uPESr5v7yQ**
