# GoldenEye 007 — Online HD Edition · Releases

Repositorio **público de distribución** del launcher y del canal de actualizaciones de
*GoldenEye 007 — Online HD Edition*, un proyecto de fans sin ánimo de lucro.

> **Aviso legal.** No afiliado a Nintendo, Rare, Microsoft, MGM, Danjaq, EON ni a ningún titular de
> GoldenEye / James Bond. Este repositorio **no contiene ROMs, ni recursos del juego, ni el motor
> del juego**. Cada jugador necesita su propia copia legítima (ver [docs/ROM_GUIDE.md](docs/ROM_GUIDE.md)).

## Qué hay aquí

| Ruta | Contenido |
|---|---|
| `channels/beta/latest.json` (+ `.sig`) | Manifiesto del canal beta que consulta el launcher, firmado con Ed25519 |
| `keys/release_ed25519.pub.txt` | Clave pública para verificar las firmas |
| Releases de GitHub | **Instalador completo** (`…-Setup.exe`) y paquete de actualización del launcher, con sus SHA-256. Ninguno contiene el motor: el instalador lo **compila en tu PC** desde código público fijado ([docs/ENGINE_LOCAL_BUILD.md](docs/ENGINE_LOCAL_BUILD.md)) |
| `docs/` | Instalación, guía de partida con amigos, problemas conocidos, licencias, sistema de actualización |
| `release-notes/` | Notas de cada versión |

## Estado

`v0.1.0-preview.4` — **Beta experimental** (prerelease): **multijugador estabilizado** (combate y desincronización corregidos, invitación única con comprobación previa, launcher de tres botones, ZIP de diagnóstico). Descarga [`GoldenEye007-Online-HD-v0.1.0-preview.4-Setup.exe`](https://github.com/SC-Sergio/GoldenNike007-N64-Online-Releases/releases/download/v0.1.0-preview.4/GoldenEye007-Online-HD-v0.1.0-preview.4-Setup.exe) y pulsa INSTALAR; espera a que prepare el motor (2–15 min, ~220 MB la primera vez). Si tienes preview.3, el launcher se actualiza solo. **Todos los jugadores deben tener la misma versión.** Guías: [docs/INSTALLATION.md](docs/INSTALLATION.md), [docs/PLAYTEST_GUIDE.md](docs/PLAYTEST_GUIDE.md).

Ejecutables sin firma Authenticode: SmartScreen puede avisar. Microsoft Defender marcó preview.1/preview.2 como falso positivo; ver [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md).

## Verificar un manifiesto

La firma cubre los bytes exactos de `latest.json`. Clave pública (base64, Ed25519):

```
45CvalwcRkd8dqU95g1ZkUwWkB0n3huwUtmePZ89U8c=
```

El launcher verifica la firma **antes** de leer el manifiesto, después comprueba el SHA-256 del
paquete, instala en staging con rollback y nunca toca tu ROM, partidas, ajustes ni logs.

## Licencias

Launcher y documentación: MIT (ver [LICENSE](LICENSE)). Dependencias Rust: textos completos en
`licenses/THIRD_PARTY_RUST_LICENSES.txt` dentro del paquete. Resto: [docs/THIRD_PARTY_LICENSES.md](docs/THIRD_PARTY_LICENSES.md).
