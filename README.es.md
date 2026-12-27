# Guía de Lectura Dramática · ARA 4793

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4793/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4793/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Lectura Dramática logo">

**Guía interactiva de lectura dramática con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de lectura dramática con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer paso jugable, no toda la obra: quien llega aprende haciendo una escena bien hecha, con la guía abierta junto al escenario.
- La lectura dramática confía en la voz: marca respiraciones y giros en el texto, comparte entradas con generosidad y mantén fragmentos cortos con crédito.
- El progreso es información, no presión: una semana de ensayo más lenta es un dato para el plan, y el descanso y el calentamiento van antes que la prisa por el estreno.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus producciones o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:47930> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (lecturas)** = `48.0`
- **Temas ya cubiertos** = `12.0`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `9.0`

Salidas:

- **Temas restantes**: `36.0`
- **Necesario por semana**: `4.0`
- **Proyección de cubiertos**: `21.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4793 demo
Dramatic Reading Guide
{"agent": "ara4793", "name": "Dramatic Reading Guide", "inputs": [48.0, 12.0, 1.0, 9.0], "result": [36.0, 4.0, 21.0, 25.0]}
$ ./bin/ara4793 calculate 48.0 12.0 1.0 9.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4793","port":47930}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos de escenario nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Las obras y textos protegidos aparecen solo en fragmentos cortos con crédito; verifica los derechos de representación antes de montar cualquier obra que no sea tuya. La lectura dramática confía en la voz: marca respiraciones y giros en el texto, comparte entradas con generosidad y mantén fragmentos cortos con crédito.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (47xx · Teatro, Escenario y Performance).
