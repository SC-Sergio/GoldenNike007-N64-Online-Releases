# Problemas conocidos — v0.1.0-preview.3

## Pendiente de verificar con varios PCs

1. **Tirones intermitentes con la ventana a pantalla entera** (medido en un solo PC con dos
   jugadores). Con la ventana del juego en 1080p o mayor, o en modo sin bordes, la simulación cae a
   veces a 41–56 Hz durante una partida. Con ventana más pequeña (720p) o en pantalla completa
   **exclusiva** fue estable en todas las ejecuciones. Hipótesis: artefacto de correr los dos
   jugadores en la misma pantalla (lockstep espera al proceso tapado). Ver GRAPHICS_BENCHMARKS.md.
   Si se nota en el playtest, usar pantalla completa exclusiva (F10 → VIDEO).
2. Bajas, daño y marcador entre jugadores no se han ejercitado con personas (la entrada de las
   pruebas es guionizada). La coherencia del estado sí está cubierta (0 desync).

## Limitaciones de red

3. **RTT > 150 ms no es jugable** (pausas ~30 % del tiempo a 200 ms). Tope de retardo 12 frames.
4. Input-lag inherente a lockstep: 50 ms en LAN, 100–133 ms a 60 ms RTT.
5. Sin atravesamiento de NAT: el anfitrión debe ser alcanzable (Tailscale, LAN o UDP 27008 abierto).
6. Los códigos de sala son locales al servidor del anfitrión (no hay directorio global).
7. Sin reconexión a una partida en curso (el jugador caído vuelve en la siguiente).
8. Sin anti-trampas (lockstep confía en los clientes).
9. Windows pide permiso de firewall para `ge007-netserver.exe` la primera vez que se crea una sala
   (hay que pulsar **Permitir**; el instalador no lo configura porque requeriría administrador).

## Funciones no implementadas

10. **Bots multijugador** (diseño en MULTIPLAYER_BOTS.md).
11. **Selector de perfiles gráficos** Clásico / Enhanced / HD Remastered (los ajustes individuales
    existen en F10). Ultra Remastered no existe.
12. Texturas HD comunitarias: el pack GhostlyDark es formato GLideN64, incompatible y sin licencia.
13. Selección visual de escenarios con miniaturas, iconos dinámicos de mando, aim-assist.
14. La sala del juego es el overlay F9/F10 heredado del fork (funcional pero de estilo "herramienta");
    no hay todavía un menú principal rediseñado dentro del juego.
15. ~~Instalador `Setup.exe` sin motor~~ **Resuelto en preview.3**: el instalador público construye
    el motor en el PC del jugador (ENGINE_LOCAL_BUILD.md). Requisitos: Internet la primera vez
    (~220 MB), ~3 GB libres durante la instalación, 2–15 min.
15b. La preparación del motor construye la región USA y, si la ROM instalada es PAL/JP, también
    esa región. Si importas una ROM PAL/JP después, el launcher marca el motor como "antiguo" y
    Preparar/Reparar añade esa región (PAL/JP siguen siendo experimentales en el port).
15c. Si los servidores de MSYS2/GitHub/python.org no están disponibles o un paquete fijado
    desaparece del espejo, la preparación falla con un mensaje claro (hay 3 espejos para MSYS2);
    habrá que publicar una receta nueva.

## Distribución

16. Ejecutables sin firma Authenticode → aviso de SmartScreen.
16b. **Microsoft Defender marcó preview.1 y preview.2 como `Trojan:Win32/Bearfoos.A!ml`** (falso
    positivo de la heurística de *machine learning* en la nube; el escaneo bajo demanda siempre los
    daba por limpios). Historial en el PC del propietario: 12 detecciones el 2026-12-04 entre las
    03:04 y las 20:13, todas del launcher (por eso desapareció la carpeta de Descargas).
    **preview.3 (2026-12-06):** 0 detecciones en 24 h tras ejecutar launcher, instalador, shim y el
    motor compilado varias veces; escaneo bajo demanda de los artefactos y de una instalación limpia:
    "no threats". Cambios que pueden influir (sin garantía): CRT estático, binarios nuevos. Un
    veredicto ML puede llegar más tarde o en otros PCs: la reputación de un EXE nuevo y sin firma es
    baja por definición. No se ha desactivado ni excluido nada en Defender.
    **Solución definitiva (la decide el propietario):** (1) enviar `Setup.exe` y el launcher a
    https://www.microsoft.com/wdsi/filesubmission como "Software developer → falso positivo"
    (requiere iniciar sesión con su cuenta); (2) firma Authenticode (certificado de firma de código o
    Azure Trusted Signing). Si a un amigo le salta: Seguridad de Windows → Historial de protección →
    elemento → "Permitir en el dispositivo" solo si el SHA-256 coincide con el publicado.
17. El motor no se publica en el repo público (licencia del código de la descompilación no
    declarada): desde preview.3 se compila en cada PC durante la instalación.
18. La release pública v0.1.0-preview.1 sigue en **borrador** (se puede borrar).
18b. Los launchers preview.1/preview.2 ya instalados se actualizan solos a preview.3, pero después
    hay que pulsar **Preparar** (el motor no viene en la actualización). Lo más simple: ejecutar el
    `Setup.exe` de preview.3.

## Menores

19. El launcher no muestra todavía el ping de la sala (está en F9 dentro del juego).
20. En la captura `01_launcher_first_run.png` aparece el diálogo del firewall superpuesto (prueba
    de "Crear sala"); `02_launcher_rom_wizard.png` es la captura limpia.
