# Problemas conocidos — v0.1.0-preview.1

## Bloqueos

1. **Sin ROM en la máquina de desarrollo** → no se ha visto el juego funcionando en esta build:
   gameplay, cámaras/HUD online, gráficos, controles en partida y FPS están **BLOCKED**. Es el
   primer riesgo de la versión: la integración del netcode con el port v0.7.0 compila y su núcleo
   de red está probado, pero el camino juego↔red (captura de entrada, carga de escenario,
   presentación de vista única) **no se ha ejecutado con el juego real**.

## Limitaciones de red

2. **RTT > 150 ms no es jugable** (pausas ~30 % del tiempo a 200 ms). Tope de retardo 12 frames.
3. Input-lag inherente a lockstep: 50 ms en LAN, 100–133 ms a 60 ms RTT.
4. Sin atravesamiento de NAT: el anfitrión debe ser alcanzable (Tailscale, LAN o UDP 27008 abierto).
5. Los códigos de sala son locales al servidor del anfitrión (no hay directorio global).
6. Sin reconexión a una partida en curso (el jugador caído vuelve en la siguiente).
7. Sin anti-trampas (lockstep confía en los clientes).
8. Windows pide permiso de firewall para `ge007-netserver.exe` la primera vez que se crea una sala.

## Funciones no implementadas

9. **Bots multijugador** (diseño en MULTIPLAYER_BOTS.md).
10. **Selector de perfiles gráficos** Clásico / Enhanced / HD Remastered (los ajustes individuales
    existen en F10). Ultra Remastered no existe.
11. Texturas HD comunitarias: el pack GhostlyDark es formato GLideN64, incompatible y sin licencia.
12. Selección visual de escenarios con miniaturas, iconos dinámicos de mando, aim-assist.
13. La sala del juego es el overlay F9/F10 heredado del fork (funcional pero de estilo "herramienta");
    no hay todavía un menú principal rediseñado dentro del juego.
14. Instalador `Setup.exe`: no se genera (el portable es suficiente).

## Distribución

15. Ejecutables sin firma Authenticode → aviso de SmartScreen.
16. El motor no se publica en el repo público (licencia del código de la descompilación no
    declarada); el paquete completo se comparte en privado a criterio del propietario.
17. La release pública v0.1.0-preview.1 queda en **borrador** hasta validar el juego real.

## Menores

18. El launcher no muestra todavía el ping de la sala (está en F9 dentro del juego).
19. En la primera captura del launcher aparece el diálogo del firewall superpuesto (prueba de
    "Crear sala").
