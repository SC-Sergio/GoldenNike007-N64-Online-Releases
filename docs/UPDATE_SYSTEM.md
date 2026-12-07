# Sistema de actualizaciones

## Canal

`https://raw.githubusercontent.com/SC-Sergio/GoldenNike007-N64-Online-Releases/main/channels/beta/latest.json`
y su firma `latest.json.sig` (Ed25519, base64, sobre los **bytes exactos** del JSON).

```json
{
  "schema": 1, "product": "ge007-online-hd", "channel": "beta",
  "version": "0.1.0-preview.1", "published": "2026-12-03T00:00:00Z",
  "protocol": 2, "min_compatible": "0.1.0-preview.0",
  "package": { "url": "https://…/GoldenEye007-Online-HD-…-update.zip", "size": 123, "sha256": "…" },
  "notes": ["…"]
}
```

## Flujo en el launcher

1. Al abrir y con "Buscar actualizaciones": descarga `latest.json` + `.sig` por HTTPS (rustls).
2. **Verifica la firma antes de parsear** (`ed25519-dalek`, `verify_strict`) con la clave pública
   embebida en el binario (`launcher/release_pubkey.txt`). Firma inválida → rechazo.
3. Valida campos: producto, canal, semver, sha256 hex de 64, URL `https://` (también `file://`, usado por las pruebas locales; como el manifiesto va firmado, solo el titular de la clave puede apuntar a un fichero local).
4. Decide: *Estás al día* (igual o más nuevo — nunca downgrade), *Nueva actualización*, o
   *Tu versión es demasiado antigua* (por debajo de `min_compatible`: reinstalar).
5. Descarga el paquete con progreso; comprueba tamaño y **SHA-256**.
6. Extrae a `.update\staging` rechazando rutas absolutas, `..`, letras de unidad, nombres reservados
   de Windows y archivos que excedan el límite anti-bomba (2 GiB).
7. **Swap con journal**: antes de tocar cada fichero escribe `.update\journal.json`; el original
   se mueve a `.update\backup`. Si algo falla → **rollback** automático.
8. Si el proceso muere a mitad, al siguiente arranque `recover_if_needed()` lee el journal y
   restaura la versión anterior.
9. Nunca toca rutas protegidas: `game\data\` (ROM y datos convertidos, partidas), `config\user\`,
   `logs\`, `assets\texpacks\`, `.update\`.
10. No se ejecuta si el juego está abierto.

### Actualización del launcher ≠ instalación completa (desde preview.3)

El paquete del canal contiene **solo el launcher** (y el shim del conversor, docs, licencias e
`install-manifest.json`). El motor nunca viaja en él: se construye en el PC del jugador
(`ENGINE_LOCAL_BUILD.md`) y se describe en `engine-manifest.json`. Por eso:

- "Estás al día" significa *versión del launcher = canal* **y** instalación completa. Si falta o
  está dañado algo, o el motor es de otra receta, la tarjeta dice **"Instalación incompleta"** y
  ofrece Preparar/Reparar. `--check-update` sale con código 4 en ese caso e imprime `COMPONENTS …`.
- Tras instalar una actualización, si la nueva versión trae otra receta de motor, el launcher
  ofrece "Actualizar el motor (una vez)".

### Reparar

Verifica a fondo `install-manifest.json` (launcher) y `engine-manifest.json` (motor). Ficheros del
launcher ausentes o dañados → reinstala el paquete firmado del canal con el mismo flujo seguro
(nunca si el canal publica una versión **anterior**: no degrada). Motor ausente, dañado o antiguo →
lo construye. Después verifica otra vez y muestra el resultado.

## Claves

- Privada: `%USERPROFILE%\.ge007-online-hd\signing\release_ed25519.key` (fuera de repos).
  **Haz una copia de seguridad offline.** Si se pierde, habrá que publicar un launcher nuevo con
  otra clave pública (los launchers antiguos no podrán actualizarse solos).
- Pública: `45CvalwcRkd8dqU95g1ZkUwWkB0n3huwUtmePZ89U8c=`.

## Publicar una versión

```powershell
powershell -File scripts\build-release.ps1          # pkg + update.zip + Setup.exe (+ .sha256), sin motor ni ROM
$T="C:\Dev\ge007online\launcher-target\release\ge-release-tool.exe"; $V="0.1.0-preview.3"
$Z="GoldenEye007-Online-HD-launcher-v$V-update.zip"; $OUTDIR="C:\Dev\ge007online\release-out\$V"
$env:GE_PUBLISHED=(Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")
cd ..\releases-repo
& $T manifest "$OUTDIR\$Z" $V "https://github.com/SC-Sergio/GoldenNike007-N64-Online-Releases/releases/download/v$V/$Z" channels\beta\latest.json --channel beta --min 0.1.0-preview.0 --protocol 2 --note "…"
& $T sign channels\beta\latest.json; & $T verify channels\beta\latest.json (Get-Content ..\repo\launcher\release_pubkey.txt)
gh release create "v$V" "$OUTDIR\$Z" "$OUTDIR\$Z.sha256" "$OUTDIR\GoldenEye007-Online-HD-v$V-Setup.exe" "$OUTDIR\GoldenEye007-Online-HD-v$V-Setup.exe.sha256" channels\beta\latest.json channels\beta\latest.json.sig --repo SC-Sergio/GoldenNike007-N64-Online-Releases --prerelease --title "v$V" --notes-file release-notes\v$V.md
# comprobar que los assets descargan (200) ANTES de hacer push de latest.json; git push sin --force
```

Antes de publicar: `tests\install\run_clean_install.ps1` (Windows Sandbox) con el `Setup.exe` exacto.
El paquete y el instalador solo contienen ficheros redistribuibles (ver THIRD_PARTY_LICENSES.md):
`build-release.ps1` se niega a empaquetar ROMs, datos convertidos, el motor o el conversor
congelado, y comprueba que los EXE solo importan DLLs de Windows (CRT estático).

## Pruebas

Ver QA_REPORT.md §Launcher y actualizador (actualización real preview.0 → preview.1, firma
inválida, checksum incorrecto, interrupción, rollback, conservación de datos de usuario).
