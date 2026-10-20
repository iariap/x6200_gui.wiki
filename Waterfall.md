# Waterfall y filtros DFL

Cinco capturas de la pantalla principal del X6200 con **configuraciones de filtro DFL bien distintas**,
tomadas del equipo real (framebuffer 480x800 rotado → 800x480, colores reales). Se pidieron para
**rediseñar la UX** del waterfall: muestran cómo comunica hoy el filtro de recepción en cada caso.

La página **DFL** (tecla DFL) trae los botones `Filter low`, `Filter high`, `Filter BW` y `Eq`
(`page_dfl_1`, `src/buttons.cpp`). En las capturas está cargada abajo, así se ven los valores del filtro
junto al espectro y el waterfall.

## Las cinco configuraciones

| # | Modo | Frecuencia | Filter BW | Filter low / high | Detalle |
|---|---|---|---|---|---|
| 1 | CW | 14.030 MHz (20 m) | **50 Hz** (mínimo) | 1575 / 1625 Hz | El filtro más angosto que acepta el control remoto |
| 2 | CW | 7.030 MHz (40 m) | **500 Hz** | 500 / 1000 Hz | CW típico |
| 3 | LSB | 7.120 MHz (40 m) | **1950 Hz** | 625 / 2575 Hz | SSB angosto (el que usa el dueño) |
| 4 | USB | 14.200 MHz (20 m) | **3300 Hz** | 400 / 3700 Hz | SSB ancho |
| 5 | AM | 7.200 MHz (40 m) | **6000 Hz** (máximo) | −1825 / 4175 Hz | AM: el más ancho y **asimétrico** (low negativo) |

## 1 — CW 50 Hz (el más angosto)

![CW 50 Hz](images/dfl/01-cw-50.png)

## 2 — CW 500 Hz

![CW 500 Hz](images/dfl/02-cw-500.png)

## 3 — SSB 1950 Hz (LSB)

![SSB 1950 Hz](images/dfl/03-ssb-1950.png)

## 4 — SSB 3300 Hz (USB)

![SSB 3300 Hz](images/dfl/04-ssb-3300.png)

## 5 — AM 6000 Hz (el más ancho)

![AM 6000 Hz](images/dfl/05-am-6000.png)

## Observaciones para el rediseño

- **El filtro casi no se ve en el waterfall.** Entre 50 Hz y 6 kHz el dibujo cambia muy poco: no hay una
  banda sombreada clara que muestre qué parte del espectro se escucha. Lo único que comunica el filtro
  son los **tres botones de abajo**.
- **`Filter low` / `Filter high` son frecuencias de audio**, no del dial: en CW 50 Hz dan 1575 / 1625 Hz
  y en AM dan **−1825 / 4175 Hz**. Para quien opera, "low/high" sugiere el dial: confunde.
- **`Filter BW` es el único número directo** (50 a 6000 Hz), el que el dueño mira.
- Los tres botones **no dan referencia de modo**: 1950 Hz es "ancho" en CW y "angosto" en AM, y el botón
  no lo contextuá.
- La **barra superior** mezcla S-meter, banda ("ALL MODES / SSB") y modo; el filtro no aparece ahí.

## Cómo se generaron (reproducible)

```sh
# page dfl + modo + frecuencia + ancho de filtro (50..6000 Hz, src/remote_server.cpp)
echo '[{"cmd":"page","text":"dfl"},{"cmd":"mode","val":"CW"},
       {"cmd":"freq","val":14030000},{"cmd":"filter","val":50}]' > cmds.json
./.dfl_run.sh cmds.json
sleep 4
tools/captura-radio.sh salida.png
```

- `filter low/high` **no** se fijan por socket: los recalcula la GUI según modo y BW.
- La radio quedó como estaba (7.119.914 kHz, LSB, BW 1950, ATT on, página GEN), en RX y **sin transmitir**.
- Evidencia cruda y README con el detalle: `docs/evidencia/2026-10-20-waterfall-dfl/` del repo.
