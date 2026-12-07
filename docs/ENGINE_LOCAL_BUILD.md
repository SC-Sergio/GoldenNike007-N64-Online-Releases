# Preparación local del motor (instalador y Reparar)

Desde `v0.1.0-preview.3` el instalador público **construye el motor en el PC del jugador**, sin
que este instale compiladores ni escriba comandos. Motivo: el ejecutable del motor compila código
derivado de la descompilación, que no declara licencia, y por prudencia no se redistribuye ya
compilado (ver `THIRD_PARTY_LICENSES.md`).

## Qué pasa al instalar

| Paso | Qué hace | Verificación |
|---|---|---|
| 1. Copiar | Launcher, `tools/ge007-convert.exe` (shim MIT), docs, licencias, `install-manifest.json` | SHA-256 de cada fichero en `install-manifest.json` |
| 2. Descargar (solo la 1ª vez) | ~234 MB desde orígenes oficiales: 21 paquetes MSYS2 (GCC 16.2, binutils, CRT, SDL2 2.32.10 real, zlib…), CMake 4.5.1 (Kitware), Ninja 1.13.2, Python 3.12.10 embeddable (python.org), código fuente fijado (GitHub) | SHA-256 fijado en `engine/build-recipe.json`; el código fuente por **hash de árbol** (3032 ficheros) porque GitHub no garantiza bytes estables en sus zip |
| 3. Parche | Aplica `engine/patches/*.patch` con un aplicador estricto en Rust (`launcher/src/patch.rs`; sin Git) | Contexto exacto, todo o nada |
| 4. Compilar | CMake + Ninja + GCC, PATH mínimo (solo el toolchain y `System32`), región USA (+ la de la ROM si es PAL/JP) | `netplay_selftest.exe` debe dar PASS |
| 5. Empaquetar | `game/` (motor, DLLs según la tabla de importación PE, licencias, conversor con Python embebido) y `server/` | El motor se arranca con `--version` y el conversor con `--check-imports`, **con un PATH sin toolchain** |
| 6. Registrar | `engine-manifest.json`: id de receta + tamaño + SHA-256 de cada fichero | Reparar lo compara a fondo |

Nada se instala en Windows (sin permisos de administrador, sin tocar PATH ni el registro). La ROM
no interviene: los datos del juego se siguen convirtiendo después, desde la ROM del jugador.

Carpeta de trabajo: `%LOCALAPPDATA%\GE007OnlineHD\engine-build` (o `C:\GE007HD-build` si la ruta
del usuario tiene espacios o caracteres no ASCII, que GCC/Ninja no toleran bien). Al terminar se
borran fuentes, objetos y descargas; se conserva el toolchain extraído (~0,8 GB) para que futuras
actualizaciones del motor no vuelvan a descargarlo. Se puede borrar a mano sin riesgo.

## Estados del motor (`gecore::engine::engine_state`)

| Estado | Significado | Qué ofrece el launcher |
|---|---|---|
| `ready` | Todo presente e íntegro, receta actual | JUGAR |
| `missing` | Nunca preparado (o sin `engine-manifest.json`) | "Preparar el juego (una vez)" |
| `outdated` | Preparado con otra receta/parche (p. ej. tras actualizar el launcher) | "Actualizar el motor (una vez)" |
| `damaged` | Falta o cambió algún fichero listado | Reparar |

"Estás al día" ya **solo** aparece si la versión del launcher es la última **y** la instalación está
completa; si no, se muestra "Instalación incompleta" con el botón Preparar/Reparar.

## Reparar

1. Verifica `install-manifest.json` (ficheros del launcher) y `engine-manifest.json` (motor) a fondo.
2. Si faltan o están dañados ficheros del launcher (o falta `install-manifest.json`, caso de la
   instalación de preview.2 desde el zip de actualización): descarga el **paquete firmado** del
   canal y lo reinstala con staging/rollback.
3. Si el motor no está `ready`: lo prepara (pasos 2–6).
4. Verifica de nuevo y lo muestra.

## Línea de comandos (QA / soporte)

```powershell
GoldenEye007-Online-HD.exe --verify           # exit 0 = instalación completa
GoldenEye007-Online-HD.exe --prepare-engine   # construir el motor
GoldenEye007-Online-HD.exe --repair           # igual que el botón
GoldenEye007-Online-HD-v<V>-Setup.exe --silent --dest DIR [--no-engine] [--no-shortcuts] [--rom ROM]
```

El launcher es una aplicación gráfica: para ver su salida usa
`Start-Process -Wait -RedirectStandardOutput out.txt …`. Variables para pruebas:
`GE_ENGINE_WORK` (carpeta de trabajo aislada), `GE_KEEP_ENGINE_CACHE=1` (conservar descargas),
`GE_LAUNCHER_ROOT`.

## Cambiar la receta

1. Edita `engine/build-recipe.json` (sube `id`). Para paquetes MSYS2 usa el fichero exacto y su
   SHA-256 (`sha256sum` del `.pkg.tar.zst`), comprobando que existe en `repo.msys2.org`.
2. Si cambia el commit upstream, recalcula `tree_sha256` (ver `engine.rs::tree_hash`: SHA-256 de
   las líneas `ruta\0sha256\n` ordenadas, rutas sin la carpeta raíz del zip).
3. `cargo test`, `launcher --prepare-engine` en una carpeta limpia y la prueba de instalación
   limpia (`tests/install/run_clean_install.ps1`).
