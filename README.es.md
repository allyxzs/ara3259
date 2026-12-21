# Sastrería · Armador de presupuesto · ARA 3259

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Arma un presupuesto honesto de sastrería desde materiales, tiempo de taller y margen.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Arma un presupuesto honesto de sastrería desde materiales, tiempo de taller y margen. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Un presupuesto que esconde la mano de obra enseña que tu tiempo es gratis.
- El margen no es codicia: paga desgaste, alquiler y semanas flojas.
- Cobra el anticipo antes de comprar material a medida.
- Escribe qué excluye el presupuesto; la sorpresa es lo que se recuerda.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:32590> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Costo del material** = `168.0`
- **Horas de taller** = `5.33`
- **Tarifa por hora** = `35.0`
- **Margen (%)** = `30.0`

Salidas:

- **Total del presupuesto**: `460.92`
- **Mano de obra**: `186.55`
- **Subtotal antes del margen**: `354.55`
- **Anticipo del 50%**: `230.46`

```console
$ ./bin/ara3259 demo
Tailoring Quote Builder
{"agent": "ara3259", "name": "Tailoring Quote Builder", "inputs": [168.0, 5.33, 35.0, 30.0], "result": [460.92, 186.55, 354.55, 230.46]}
$ ./bin/ara3259 calculate 168.0 5.33 35.0 30.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3259","port":32590}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda de planificación, no sustituye la experiencia de taller: rendimientos, pérdidas y precios son tus entradas, y el material real varía. Verifica las cifras críticas con una pieza de prueba antes de comprometer material caro. La moneda no tiene unidad: usa la tuya.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
