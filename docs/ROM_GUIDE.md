# Guía: incorporar tu ROM legítima

1. Necesitas un cartucho original de GoldenEye 007 (N64) **que poseas** y volcarlo tú mismo con un
   dispositivo de volcado para cartuchos de N64. No descargues ROMs de internet: este proyecto no
   las proporciona ni enlaza a ellas.
2. Abre el launcher → aviso "ROM: falta tu copia" → **Seleccionar archivo…** y elige tu `.z64`,
   `.n64` o `.v64`.
3. El launcher calcula el SHA-1 y lo compara con los valores documentados:

   | Región | SHA-1 (formato .z64) |
   |---|---|
   | USA (recomendada) | `abe01e4aeb033b6c0836819f549c791b26cfde83` |
   | PAL | `167c3c433dec1f1eb921736f7d53fac8cb45ee31` |
   | Japón | `2a5dade32f7fad6c73c659d2026994632c1b3174` |

4. Si el volcado está en otro orden de bytes (`.v64`/`.n64`), se convierte a `.z64` en tu PC.
5. Se guarda en `game\data\` y el primer arranque convierte los datos del juego **en tu PC**.
   Nada se envía a ningún servidor.
6. **Nunca compartas tu ROM** ni la carpeta `game\data` (tampoco para pedir ayuda: envía solo logs).

Para jugar online todos los jugadores deben usar la **misma región** de ROM y la misma versión del
paquete.
