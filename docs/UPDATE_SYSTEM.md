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

"Reparar" compara cada fichero con `install-manifest.json` (SHA-256) e informa de los alterados o
ausentes.

## Claves

- Privada: `%USERPROFILE%\.ge007-online-hd\signing\release_ed25519.key` (fuera de repos).
  **Haz una copia de seguridad offline.** Si se pierde, habrá que publicar un launcher nuevo con
  otra clave pública (los launchers antiguos no podrán actualizarse solos).
- Pública: `45CvalwcRkd8dqU95g1ZkUwWkB0n3huwUtmePZ89U8c=`.

## Publicar una versión

```powershell
$T="C:\Dev\ge007online\launcher-target\release\ge-release-tool.exe"
$env:GE_PUBLISHED=(Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")
& $T manifest <paquete.zip> 0.1.0-preview.2 https://github.com/SC-Sergio/GoldenNike007-N64-Online-Releases/releases/download/v0.1.0-preview.2/<paquete.zip> channels\beta\latest.json --channel beta --min 0.1.0-preview.0 --protocol 2 --note "Cambios…"
& $T sign channels\beta\latest.json
& $T verify channels\beta\latest.json (Get-Content launcher\release_pubkey.txt)
# subir el zip como asset de la release, y commit de latest.json + .sig en el repo público
```

El paquete de actualización solo debe contener ficheros redistribuibles (ver
THIRD_PARTY_LICENSES.md). Para preview.1 el canal publica el **launcher**; el motor se entrega
en el paquete local.

## Pruebas

Ver QA_REPORT.md §Launcher y actualizador (actualización real preview.0 → preview.1, firma
inválida, checksum incorrecto, interrupción, rollback, conservación de datos de usuario).
