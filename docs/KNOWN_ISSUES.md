# Problemas conocidos — v0.1.0-preview.2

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
9. Windows pide permiso de firewall para `ge007-netserver.exe` la primera vez que se crea una sala.

## Funciones no implementadas

10. **Bots multijugador** (diseño en MULTIPLAYER_BOTS.md).
11. **Selector de perfiles gráficos** Clásico / Enhanced / HD Remastered (los ajustes individuales
    existen en F10). Ultra Remastered no existe.
12. Texturas HD comunitarias: el pack GhostlyDark es formato GLideN64, incompatible y sin licencia.
13. Selección visual de escenarios con miniaturas, iconos dinámicos de mando, aim-assist.
14. La sala del juego es el overlay F9/F10 heredado del fork (funcional pero de estilo "herramienta");
    no hay todavía un menú principal rediseñado dentro del juego.
15. Instalador `Setup.exe`: no se genera (el portable es suficiente).

## Distribución

16. Ejecutables sin firma Authenticode → aviso de SmartScreen.
16b. **Microsoft Defender marca el launcher como `Trojan:Win32/Bearfoos.A!ml`** (falso positivo de
    la heurística de *machine learning*: el escaneo bajo demanda lo da por limpio, pero la
    protección en tiempo real lo pone en cuarentena 1–3 min después de ejecutarlo). Le ocurrió a
    preview.1 el 2026-12-04 03:04 (por eso desapareció la carpeta de Descargas) y a builds de
    **todos** los builds de preview.2 probados (18:57 sin detección en ~15 min; 19:13, 19:29 y
    19:35 en cuarentena 1–3 min después de ejecutarlos). Probado sin éxito: quitar los procesos
    PowerShell ocultos (portapapeles y accesos directos ahora con API nativa), metadatos de versión
    e icono, rutas de compilación eliminadas o con usuario genérico. El escaneo bajo demanda
    (`MpCmdRun -Scan -ScanType 3`) siempre da "no threats"; la detección llega de la protección en
    tiempo real tras la ejecución (veredicto ML/nube).
    **Consecuencia:** la release pública preview.2 NO se publicó (no supera la comprobación de
    seguridad, y el actualizador instalaría un EXE que Defender borraría después).
    **Solución:** (1) el propietario envía el EXE a Microsoft como falso positivo
    (https://www.microsoft.com/wdsi/filesubmission, "Software developer"), (2) firma Authenticode
    (certificado de firma de código / Azure Trusted Signing), (3) en su PC, el propietario puede
    restaurarlo desde Seguridad de Windows → Historial de protección → Permitir en el dispositivo.
    Ver CONTINUITY.md.
17. El motor no se publica en el repo público (licencia del código de la descompilación no
    declarada); el paquete completo se comparte en privado a criterio del propietario.
18. La release pública v0.1.0-preview.1 queda en **borrador** hasta el playtest con varios PCs.

## Menores

19. El launcher no muestra todavía el ping de la sala (está en F9 dentro del juego).
20. En la captura `01_launcher_first_run.png` aparece el diálogo del firewall superpuesto (prueba
    de "Crear sala"); `02_launcher_rom_wizard.png` es la captura limpia.
