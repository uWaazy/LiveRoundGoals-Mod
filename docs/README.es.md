<div align="center">

# ⚽ LiveRoundGoals v1.6

**Notificaciones de Gol en la Jornada estilo TV con 7 Presets Broadcast, Transición 3D del Balón, Temas Personalizables y Resultados en Tiempo Real para eFootball PES 2021 (Sider)**

[![Versión](https://img.shields.io/badge/versi%C3%B3n-1.6-00e676?style=for-the-badge)](https://github.com/uWaazy/LiveRoundGoals-Mod/releases)
[![PES 2021](https://img.shields.io/badge/eFootball-PES%202021%20%2F%20FL-132544?style=for-the-badge)](#compatibilidad)
[![Sider](https://img.shields.io/badge/Sider-LuaJIT%20%2B%20D3D11-f7c600?style=for-the-badge)](#instalación)
[![Temas](https://img.shields.io/badge/Temas%20y%20Fuentes-Gu%C3%ADa-ff9f1c?style=for-the-badge)](THEMES_GUIDE.md)

**Idiomas:** 🇺🇸 [English](README.md) | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇪🇸 **Español**

<br/>

<img src="../Previews/preview_3d_transition.gif" alt="LiveRoundGoals v1.6 — Vista Previa Transición 3D del Balón" width="82%"/>

</div>

---

## ✨ Características

- **📺 7 Presets Visuales de Transmisión Listos (`F4` — Cambio + Vista Previa Instantánea en 1 Tecla):**
  - Pulsa **`F4`** para alternar entre la tarjeta estándar y **7 estilos auténticos de TV**: **Globo / SporTV Clean** *(sin fondo + Fade Suave)*, **ESPN / Libertadores**, **Premier League Flash**, **Globo / Premiere Píldora**, **Prime Video / CazéTV Glass**, **UEFA / TNT Sports Oficial** *(con Balón 3D Starball)* y **DAZN / Serie A Minimal** — cada uno con su propio **estilo procedural de Balón 3D**.
- **⚽ Transición 3D Suave del Balón (Estilo TV "Gol da Rodada"):**
  - Shader 3D en GPU con **6 estilos procedurales de balón** a tasa de cuadros completa sin tirones.
  - En la tarjeta estándar (`auto` / temas custom), cambia el estilo en vivo con **`End`** (`Balón 3D Globo`, `Rebote`, `Deslize TV`, `Zoom Suave`, `Fade Suave`).
- **🎨 Temas, Fuentes y Audio Personalizables ([Ver Guía de Temas](THEMES_GUIDE.md)):**
  - Personaliza colores, opacidad, bordes, transición 3D, **cualquier fuente de Windows o archivo `.ttf`/`.otf`** en `modules\LiveRoundGoals\themes\<tema>\theme.ini`, y **cambia el audio/sonido de notificación de gol** por cualquier `.wav` en `content\LiveRoundGoals\gol.wav` *(o reemplazando `modules\LiveRoundGoals\gol.wav`)*.
- **🌟 Soporte Oficial para Liga Máster y Ser una Leyenda (BAL):**
  - Funciona oficialmente en **Liga Máster** y **Ser una Leyenda (BAL)**, incluyendo entrada desde el banquillo en la 2ª parte sin spam de tarjetas antiguas.
- **📅 Filtro de Jornada Alternable (`F5`):**
  - **Mismo Día y Hora (Por defecto):** Muestra solo los partidos del mismo día y horario que tu encuentro.
  - **Jornada Completa:** Pulsa **`F5`** (o `[2]` en Sider) para alternar y ver todos los partidos de la jornada.
- **🫥 Transparencia Inteligente (Auto-Fade con el Balón):**
  - Se vuelve transparente (`25%`) solo cuando el balón pasa por la esquina ocupada por la tarjeta.
- **📊 Panel de Resultados de la Jornada (Pausa / Descanso / Final):**
  - Navega con **`R3` / `L3`** en mando **o** **`]` / `[`** (`RePág` / `AvPág`, `Numpad 7/9`) en teclado para abrir la **Cuadrícula Doble Broadcast (2 Columnas)**.

---

## 🖼️ Vistas Previas

### 📊 Panel de Resultados de la Jornada (`L3` / `R3`)
<p align="center">
  <img src="../Previews/preview_08_painel_resultados_rodada.png" alt="Panel de Resultados de la Jornada (Cuadrícula 2 Columnas)" width="96%"/>
</p>

### 📺 Presets Visuales de Transmisión Listos (Animados — Alternables con `F4`)
<p align="center">
  <img src="../Previews/preview_preset_sportv_clean.gif" alt="Globo / SporTV Clean (Sin Fondo + Fade Suave)" width="48%"/>
  <img src="../Previews/preview_preset_espn_broadcast.gif" alt="ESPN / Libertadores (Balón 3D ESPN)" width="48%"/>
</p>
<p align="center">
  <img src="../Previews/preview_preset_pl_goal_flash.gif" alt="Premier League Flash (Balón 3D Flight)" width="48%"/>
  <img src="../Previews/preview_preset_premiere_pill.gif" alt="Globo / Premiere Píldora (Balón 3D Premiere)" width="48%"/>
</p>
<p align="center">
  <img src="../Previews/preview_preset_prime_glass.gif" alt="Prime Video / CazéTV Glass (Balón 3D Cyber)" width="48%"/>
  <img src="../Previews/preview_preset_ucl_broadcast.gif" alt="UEFA / TNT Sports Oficial (Balón 3D UCL Starball)" width="48%"/>
</p>
<p align="center">
  <img src="../Previews/preview_preset_dazn_minimal.gif" alt="DAZN / Serie A Minimal (Balón 3D DAZN)" width="48%"/>
</p>

---

## 📦 Instalación

> ⚠️ **Aviso de Compatibilidad de Parches:** Este mod fue **creado y desarrollado sobre BMPES**, y recibió **algunas correcciones para SP Football Life 2027 (FL27)** *(puede funcionar o no según tu instalación)*. Sobre **otros parches**, no garantizamos que funcione correctamente.

1. Descarga **`LiveRoundGoals_v1.6.zip`** desde la pestaña [Releases](https://github.com/uWaazy/LiveRoundGoals-Mod/releases/tag/v1.6) (o copia la carpeta `modules` de este paquete).
2. Extrae/copia la carpeta **`modules`** dentro de tu carpeta principal de PES 2021 / Sider (donde está `sider.ini`).
3. Abre **`sider.ini`** con el Bloc de notas y verifica que estas opciones estén activadas:
   ```ini
   luajit.ext.enabled = 1
   match-stats.enabled = 1
   ```
4. Añade esta línea a la lista de módulos Lua en **`sider.ini`**:
   ```ini
   lua.module = "LiveRoundGoals.lua"
   ```
5. Guarda `sider.ini` e inicia el juego normalmente desde **Sider**.

Traducción al francés revisada por [ITRecords38](https://github.com/ITRecords38). Selecciona francés con F3 o usa lang=fr en config.ini. Si el calendario no está disponible, el mod vuelve a intentarlo al comenzar el partido y omite los encuentros sin confirmar. Para informar de un problema, usa debug_log=1, reinicia el juego y comparte las líneas de layout y [SCAN] de modules/LiveRoundGoals/live_debug.log tras eliminar las rutas personales.

---

## 🎮 Controles (Mando y Teclado Sin Conflictos)

### Dentro del Menú de Pausa / Descanso / Final del Partido
| Mando | Teclado *(teclas libres, sin conflicto)* | Acción |
| :--- | :--- | :--- |
| **`R3`** *(Clic Stick Derecho)* | **`]`** o **`AvPág`** o **`Numpad 9`** | Abrir Resultados de la Jornada / Página Siguiente |
| **`L3`** *(Clic Stick Izquierdo)* | **`[`** o **`RePág`** o **`Numpad 7`** | Página Anterior / Volver a Estadísticas |
| **`Y` / Triángulo** o **`SELECT`** | **`DEL`** o **`Numpad 0`** | Ocultar / Mostrar Overlay |
| **`A` / `X`** | **`Backspace`** | Cerrar Panel y Volver a Estadísticas |

### Atajos Globales de Teclado *(funcionan en cualquier momento sin abrir Sider — sin conflicto con LiveStatsHub)*
| Tecla | Acción |
| :--- | :--- |
| **`F4`** | Cambiar Estilo / Preset Broadcast + **Vista Previa Instantánea** (`auto` / 7 presets TV / temas custom) |
| **`F5`** | Alternar Filtro de Jornada *(Mismo Día/Hora [Defecto] / Jornada Completa)* |
| **`F3`** | Cambiar Idioma (`PT-BR` / `EN` / `ES` / `FR`) |
| **`F9`** | Repetir Tarjeta de Prueba del Preset Actual |
| **`DEL`** / **`SELECT + L3`** | Ocultar / Mostrar Overlay en Partido o Menús |
| **`End`** | Cambiar Transición 3D en Tarjeta Estándar *(Balón 3D Globo / Rebote / Deslize / Zoom / Fade)* |

### Panel de Sider (`Barra Espaciadora`)
| Tecla *(con el panel de Sider abierto)* | Acción |
| :--- | :--- |
| **`[1]`** / **`[2]`** | Cambiar Tema / Alternar Filtro de Jornada |
| **`[3]`** | Cambiar Idioma (`PT-BR` / `EN` / `ES` / `FR`) |
| **`[4]` / `[5]`** | Bajar / Subir Volumen del Sonido de Gol (`-10%` / `+10%`) |
| **`[6]`** | Cambiar Filtro de Grupos *(Solo Mi Grupo [Defecto] / Overlay + Menú / Toda la Jornada)* |
| **`[7]`** | Cambiar Esquina de Pantalla |
| **`[8]` / `[9]`** | Reducir / Aumentar Escala (`-5%` / `+5%`) |
| **`[-]` / `[=]`** y **`RePág` / `AvPág`** | Ajuste Fino de Posición X / Y |
| **`[0]`** | Activar / Desactivar Auto-Fade con el Balón |
| **`[B]`** / **`[T]`** | Cambiar Estilo del Balón 3D *(en cualquier overlay)* / Activar-Desactivar Sync Automático de Emisora TV *(opcional)* |
| **`[U]`** | Instalar Actualización Automática de GitHub *(cuando esté disponible — preserva `config.ini` y temas)* |
| **`[BACKSPACE]`** | Restaurar Valores por Defecto |

---

## 🛡️ Compatibilidad e Integridad

- **Base de Desarrollo:**
  - ✅ **BMPES** *(parche principal donde se creó y probó el mod)*
  - ⚠️ **SP Football Life 2027 (`FL27`)** *(incluye correcciones de compatibilidad; puede funcionar o no según la compilación)*
  - ❓ **Otros Parches (VirtuaRED, Dream Patch, SmokePatch, Gogosz, MARFUT, etc.):** *No garantizamos su funcionamiento, aunque incluye lectura dinámica de RAM y `.cpk`.*
- Compatible con ejecutables **Steam v1.07.02** y **CPY v1.1.0**, cualquier versión de Sider 7.x, teclado y mandos XInput / DirectInput (DualSense/DualShock/USB).
- Renderizado nativo en C++ / Direct2D / D3D11 con indexación asíncrona de `.cpk` (cero tirones) y sello de integridad entre `LiveRoundGoals.lua` y `LiveRoundGoals.dll`. No modifiques ni renombres `LiveRoundGoals.lua`.

---

## 📜 Licencia y Términos de Uso

**Copyright © 2026 uWaazy — Todos los Derechos Reservados.** Consulta el archivo completo en [LICENSE](../LICENSE).

> 🆓 **MOD 100% GRATUITO:** LiveRoundGoals es totalmente gratis. **Si pagaste a alguien por este mod, fuiste estafado.**

- ✅ **Permitido:** Descarga gratuita y uso personal, no comercial y offline en PES 2021 / SP Football Life.
- ❌ **Prohibido sin autorización del autor (uWaazy):** Resubir o duplicar los archivos, incluirlos en parches o modpacks de terceros *(los creadores de parches interesados en integrarlo de forma nativa deben contactar con uWaazy)*, uso comercial o reventa, o ingeniería inversa/modificación de `LiveRoundGoals.dll` y `LiveRoundGoals.lua`.
- ⚠️ **Descargo de Responsabilidad:** Se entrega **"TAL CUAL" ("AS IS")**, sin garantías. Destinado exclusivamente a modos offline (Liga Máster, Liga, Copa).
