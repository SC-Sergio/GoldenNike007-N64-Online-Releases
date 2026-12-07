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
un permiso explícito de redistribución de ese código**. Por prudencia, desde preview.3:

- **Repositorio público de releases**: launcher, actualizador, instalador (`Setup.exe`), manifiestos
  firmados, clave pública, documentación y licencias. **Sin `ge007.x86_64.exe`, sin
  `ge007-netserver.exe` y sin el conversor congelado (`ge007-convert.exe` de PyInstaller).**
- **El motor se construye en el PC de cada jugador** (`ENGINE_LOCAL_BUILD.md`): el instalador
  descarga el código fuente público fijado (GitHub, hash de árbol), aplica nuestro parche (MIT) y
  compila con un toolchain portátil oficial. Cada descarga se verifica por SHA-256.
- El conversor de ROM se ejecuta con el script original `prepare-assets.py` (stdlib) y el runtime
  embebible oficial de Python (licencia PSF, `game/licenses/CPython-LICENSE.txt`) mediante un
  shim propio (`tools/ge007-convert.exe`, MIT).
- El parche `engine/patches/*.patch` viaja dentro del launcher (es texto de diff del port MIT y del
  fork de netcode MIT, con líneas de contexto del árbol upstream público).

| Componente descargado en el PC del jugador | Origen | Licencia |
|---|---|---|
| GCC 16.2, binutils, mingw-w64 CRT/headers, winpthreads, gmp/mpfr/mpc/isl, zlib, zstd, libiconv, gettext-runtime | repo.msys2.org (MSYS2) | GPL-3.0+ (con excepción de runtime para libgcc/libstdc++), LGPL, ZPL, zlib… |
| SDL2 2.32.10 | repo.msys2.org | zlib |
| CMake 4.5.1 | github.com/Kitware | BSD-3-Clause |
| Ninja 1.13.2 | github.com/ninja-build | Apache-2.0 |
| Python 3.12.10 embeddable | python.org | PSF |
| goldeneye-pc-port v0.7.0 @ 10862b4 | github.com/jkdansereau | MIT (port) + código derivado de la descompilación |

Las herramientas se usan en el PC del jugador y no se redistribuyen desde nuestros repositorios. En
`game/licenses/` se copian los textos de las DLL que acompañan al motor (SDL2, zlib, libgcc,
winpthreads, CPython).
