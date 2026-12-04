# Licencias de terceros y política de distribución

> No es asesoramiento jurídico. Es el inventario técnico que guía qué se publica y qué no.

## Componentes

| Componente | Origen | Licencia | ¿Redistribuible por nosotros? |
|---|---|---|---|
| Launcher, actualizador, `ge-release-tool`, scripts, tests, docs de este repo | Propio | MIT | Sí |
| UI del launcher (HTML/CSS procedurales, sin imágenes externas) | Propio | MIT | Sí |
| Port: `port/`, `tools_pc/`, CMake, docs | jkdansereau/goldeneye-pc-port | MIT | Sí (con aviso MIT) |
| Netcode lockstep (`port/net/`, `tools_pc/netplay/`, netui, netgame) | leighrobertabbott fork | MIT | Sí (con aviso MIT) |
| `port/fast3d/` | Lineage sm64-port / libultraship / Perfect Dark port | Ver `port/fast3d/LICENSE.txt` | Sí según esa licencia |
| Capa XBLA, rompatch, modarchive | perfect-dark-dabs-mod (Ryan Dwyer) | MIT | Sí |
| LZMA SDK 9.20 | Igor Pavlov | Dominio público | Sí |
| ENet 1.3.17 | Lee Salzman | MIT-style | Sí |
| glad | generado | Dominio público / MIT | Sí |
| SDL2 2.32.10 | libsdl.org (paquete MSYS2) | zlib | Sí |
| zlib, libgcc/libstdc++/winpthread (MinGW) | — | zlib / GPL con excepción de runtime | Sí |
| **Código del juego `src/`, `include/`** (descompilación) | n64decomp/007 | **Sin licencia declarada** | **No confirmado** |
| ROM, modelos, texturas, música, textos del juego | Nintendo/Rare/MGM… | Copyright | **Nunca** (cada usuario aporta su ROM) |
| Pack HD GhostlyDark | intermissionfb | Sin licencia | **No** |
| Crates Rust del launcher (tao, wry, ed25519-dalek, sha2, ureq, rustls, zip, serde, semver, rfd…) | crates.io | MIT/Apache-2.0 | Sí |
| WebView2 Runtime | Microsoft (incluido en Windows 11) | Licencia de Microsoft | No se incluye; ya está en el sistema |

## Consecuencia para la distribución

El ejecutable del motor `game/ge007.x86_64.exe` compila el código del juego derivado de la
descompilación. Aunque no contiene datos de la ROM (se extraen en el PC del usuario), **no existe
un permiso explícito de redistribución de ese código**. Por prudencia:

- **Repositorio público de releases**: solo launcher, actualizador, manifiestos firmados, clave
  pública, documentación y licencias. **Sin `ge007.x86_64.exe` ni `ge007-convert.exe`.**
- **Paquete completo** (`Descargas\GoldenEye007-Online-HD` y su `.zip`): se genera localmente y el
  propietario decide si lo comparte de forma privada con amigos, igual que hacen los upstream con
  sus propios binarios (que sí publican). La decisión y el riesgo son del propietario.
- Alternativa limpia para terceros: compilar desde fuentes con `scripts/fetch-engine.ps1` +
  `docs/BUILD_WINDOWS.md`.

Los textos completos de las licencias de terceros viajan en `game/licenses/` del paquete (los
copia `bundle-win.sh` del upstream).
