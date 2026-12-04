# Instalación (jugadores)

1. Descomprime `GoldenEye007-Online-HD-v0.1.0-preview.1-Windows-x64.zip` en una carpeta tuya
   (p. ej. `Descargas\GoldenEye007-Online-HD`). No hace falta instalar nada. Windows 11 trae
   WebView2; en Windows 10 puede pedir instalar "Microsoft Edge WebView2 Runtime".
2. Abre **`GoldenEye007-Online-HD.exe`**.
3. Primera vez: el asistente pide **tu ROM** (`.z64`, `.n64` o `.v64`, volcada de un cartucho que
   poseas). Se recomienda la versión USA (NTSC). El launcher la valida por SHA-1:

   | Región | SHA-1 |
   |---|---|
   | USA | `abe01e4aeb033b6c0836819f549c791b26cfde83` |
   | PAL | `167c3c433dec1f1eb921736f7d53fac8cb45ee31` |
   | Japón | `2a5dade32f7fad6c73c659d2026994632c1b3174` |

   Se copia como `game\data\ge007.ntsc-final.z64`. Nunca sale de tu PC.
4. Pulsa **JUGAR**. El primer arranque tarda un poco más: convierte los datos de tu ROM.
5. Si Windows Defender SmartScreen avisa (los ejecutables no están firmados con certificado de
   código), "Más información → Ejecutar de todas formas" solo si el paquete viene de alguien de
   confianza y su SHA-256 coincide con el `.sha256` publicado.
6. Firewall: al crear una sala, Windows pregunta por `ge007-netserver.exe`. Permite **Redes
   privadas** (y públicas solo si sabes por qué). Sin permiso, nadie podrá unirse a tu sala.

## Desinstalar

Borra la carpeta. No toca el registro ni otras carpetas (salvo `%APPDATA%` del juego si el port
guarda ahí sus ajustes).

## Actualizar

El launcher avisa cuando hay versión nueva en el canal beta. Tus ROM, partidas, ajustes y logs se
conservan. Si una actualización falla, el launcher restaura la versión anterior.
