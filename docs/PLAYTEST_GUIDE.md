# Guía de playtest con amigos (2–4 PCs) — preview.4

Objetivo: comprobar con personas reales, cada una en su PC, que **los disparos matan**, que no hay
desincronización y que el teclado, el ratón y los mandos controlan a su jugador. La versión
anterior falló justo en eso: ver `PLAYTEST_LOG_ANALYSIS_001.md` en el repositorio.

## Antes (una vez)

1. Todos instaláis **la misma versión**: `GoldenEye007-Online-HD-v0.1.0-preview.4-Setup.exe`. Si
   ya teníais preview.3, el launcher se actualiza solo y vuelve a preparar el motor (unos minutos).
2. Cada uno usa **su propia ROM**. No se comparte.
3. Todos instaláis **Tailscale** (gratis) y entráis en la misma red:
   - el anfitrión invita a los demás desde su panel de Tailscale;
   - o comparte su PC con ellos ("Share").

## Jugar: tres botones

| Quién | Qué pulsa |
|---|---|
| **Anfitrión** | **CREAR PARTIDA** → aparece la invitación (`K7M2QX@100.x.y.z`) → **COPIAR** y mándala por chat. Si Windows pregunta por el Firewall: **Permitir** (redes privadas) |
| **Invitados** | **UNIRSE A PARTIDA** → pega la invitación → **COMPROBAR**. Si sale algo en rojo, haz lo que dice. Si todo está en verde → **UNIRSE** |
| **Todos (en el juego)** | Si no ves la sala, pulsa **F9**. Elige personaje y marca **LISTO**. El anfitrión elige mapa y modo y pulsa **EMPEZAR PARTIDA** |

Haced **al menos dos partidas** y cambiad de mapa. En la segunda, que alguien juegue con **mando**
si tiene.

## Qué mirar

- **¿Los disparos hacen daño y matan?** ¿El marcador es igual en todas las pantallas?
- ¿Aparece el aviso **DESINCRONIZADA** en F9?
- ¿Cada uno controla **a su** personaje con teclado y ratón, y con mando?
- Sensación de retardo al mover el ratón; el ping se ve en F9. Si hay retardo, prueba
  **Configuración → Perfil baja latencia**.
- Pausas de "esperando a un jugador".

## Al terminar (importante)

**Cada jugador**: launcher → **EXPORTAR DIAGNÓSTICO ZIP**. Se guarda en Descargas
(`GE007-Diagnostico-<Nombre>-Session<ID>.zip`). Mandadlo al organizador junto con una frase de qué
pasó y a qué hora.
- El ZIP no lleva la ROM, ni partidas guardadas, ni contraseñas.
- Las rutas con vuestro nombre, las IPs y los códigos se tapan.
- No se sube solo.

El organizador lo analiza con `python tools/analyze_playtest.py *.zip --md informe.md`.
