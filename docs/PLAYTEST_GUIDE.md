# Guía de playtest con amigos (4 PCs)

Objetivo: la primera prueba real de 2–4 personas, cada una en su PC. Hasta ahora solo se ha
probado la red con procesos en un mismo PC (ver NETWORK_TEST_RESULTS.md).

## Qué necesita cada persona

- La carpeta `GoldenEye007-Online-HD` (o el `.zip`) — **la misma versión todos** (mira
  `version.txt`).
- **Su propia ROM legítima.** No se comparte la ROM.
- Windows 10/11 x64, GPU con OpenGL 3.x.

## Conectividad (elige una)

1. **Tailscale (recomendado, gratis)**: todos instaláis Tailscale y entráis en la misma tailnet
   (el anfitrión invita a los demás). El launcher muestra la IP `100.x.y.z` del anfitrión.
2. **Misma red local**: usad la IP LAN que muestra el launcher.
3. **Internet sin Tailscale**: el anfitrión redirige **UDP 27008** en su router a su PC y comparte su
   IP pública. (No hay atravesamiento de NAT automático en esta versión.)

## Pasos

1. Anfitrión: abre el launcher → **Crear sala**. Acepta el firewall (redes privadas). Se abre el
   juego en la sala; el **código de 6 letras** aparece en el menú online (F9) y en el launcher.
2. Comparte por chat: **código + IP** (Tailscale o LAN).
3. Invitados: launcher → **Unirse con código** → IP del anfitrión + código → se abre el juego en
   la sala.
4. En la sala (F9): cada uno elige personaje y marca **Listo**. El anfitrión elige mapa y modo e
   inicia.
5. Jugad al menos **dos partidas seguidas** y cambiad de mapa entre ellas.

## Qué observar y anotar

- Ping y retardo de entrada que muestra F9; sensación de lag al mover el ratón.
- Pausas ("esperando a jugador"), y si alguien ve un aviso de **desync**.
- Que cada uno vea **solo su vista** a pantalla completa con **su** HUD y munición.
- Disparos, impactos, muertes, reapariciones y marcador iguales en todos los PCs.
- Que al terminar volváis a la sala y la segunda partida arranque.
- Qué pasa si alguien cierra el juego a mitad (los demás deben seguir).

## Si algo falla: logs

- Launcher → **Abrir registros** (`logs\launcher.log`, `logs\server.log` del anfitrión).
- Juego: `game\data\ge007.crash.log` si se cierra de golpe; la consola de red en F9.
- Enviad los logs y la hora aproximada. **Nunca** envíes tu ROM ni la carpeta `game\data` entera.

Registrad el resultado en `docs/QA_REPORT.md` (sección "Playtest real") con fecha, nº de jugadores,
tipo de conexión, pings y problemas.
