# Instalación (jugadores)

Desde `v0.1.0-preview.3` hay **un único instalador** que deja el juego listo desde cero:
`GoldenEye007-Online-HD-v0.1.0-preview.3-Setup.exe` (≈6 MB) en las
[releases públicas](https://github.com/SC-Sergio/GoldenNike007-N64-Online-Releases/releases).
No hace falta instalar compiladores, ejecutar comandos ni tocar ficheros.

1. Descarga y abre el `Setup.exe`. Si SmartScreen avisa (ejecutables sin firma de código):
   "Más información → Ejecutar de todas formas", solo si el SHA-256 coincide con el `.sha256`
   publicado.
2. Pulsa **INSTALAR**. El instalador:
   - copia el launcher (carpeta por defecto `%LOCALAPPDATA%\Programs\GoldenEye007-Online-HD`);
   - descarga unos **220 MB** de herramientas oficiales verificadas por SHA-256 (solo la primera
     vez) y **compila el motor del juego en tu PC** (entre 2 y 15 minutos según el PC y la conexión).
     El motor no se distribuye ya compilado por motivos de licencia (`ENGINE_LOCAL_BUILD.md`);
   - verifica todos los componentes y crea accesos directos en el escritorio y el menú Inicio.
   Necesitas ~3 GB libres durante la instalación (después se liberan; quedan ~0,8 GB de
   herramientas para futuras actualizaciones del motor).
3. Pulsa **ABRIR**. El launcher pide **tu ROM** (`.z64`, `.n64` o `.v64`, volcada de un cartucho
   que poseas; USA recomendada) y la valida por SHA-1:

   | Región | SHA-1 |
   |---|---|
   | USA | `abe01e4aeb033b6c0836819f549c791b26cfde83` |
   | PAL | `167c3c433dec1f1eb921736f7d53fac8cb45ee31` |
   | Japón | `2a5dade32f7fad6c73c659d2026994632c1b3174` |

   Se copia como `game\data\ge007.<región>.z64`. Nunca sale de tu PC.
4. Pulsa **JUGAR**. El primer arranque tarda unos segundos más: convierte los datos de tu ROM.
5. Firewall: al **crear una sala**, Windows pregunta por `ge007-netserver.exe`. Pulsa **Permitir**
   (redes privadas). Sin ese permiso nadie podrá unirse a tu sala.

## Si ya tenías preview.1 / preview.2

- **Lo más sencillo:** ejecuta el `Setup.exe` de preview.3 y elige la misma carpeta. Tu ROM,
  partidas y ajustes se conservan.
- O deja que el launcher se actualice: tras reiniciarlo mostrará **"Instalación incompleta ·
  Preparar"**. Pulsa *Preparar* (o *Reparar*) y el motor se construirá en tu PC.

El launcher ya no dice "Estás al día" si falta el motor o algún fichero: muestra "Instalación
incompleta" con el botón para arreglarlo.

## Reparar

Comprueba todos los ficheros (launcher y motor). Si falta o está dañado algo del launcher, vuelve a
instalar el paquete firmado de tu versión; si el problema es el motor, lo vuelve a construir.
Detalles en `logs\engine-build.log`.

## Desinstalar

Borra la carpeta de instalación, los accesos directos y, si quieres liberar espacio,
`%LOCALAPPDATA%\GE007OnlineHD` (herramientas de compilación). No toca el registro.

## Actualizar

El launcher avisa cuando hay versión nueva en el canal beta (firmada). Tus ROM, partidas, ajustes y
logs se conservan. Si una actualización falla, el launcher restaura la versión anterior. Si la nueva
versión trae otro motor, el launcher pedirá "Actualizar el motor (una vez)".
