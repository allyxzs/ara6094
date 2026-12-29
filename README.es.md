# Guía de Movilidad a Pie y en Bicicleta · ARA 6094

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6094/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6094/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Movilidad a Pie y en Bicicleta logo">

**Guía de seguridad para peatones y ciclistas.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía de seguridad para peatones y ciclistas. La demo es offline y determinística: misma entrada, misma salida, siempre.

- Sé predecible antes que valiente: señaliza los giros, mantén tu línea y supón que los conductores no te han visto hasta que el contacto visual diga lo contrario.
- Luces y reflectores son un seguro barato: luz blanca adelante, roja atrás y bandas reflectivas en los tobillos en movimiento.
- La zona de la puerta es real: pedalea a un ancho de puerta de los coches estacionados, aunque el carril pintado invite a acercarse.
- Guía solo educativa: no reemplaza la ley de tránsito, un instructor calificado ni los servicios de emergencia. En una emergencia, llama a los servicios de emergencia.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60940> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinística)

Entradas (ver `exemplo/entrada.json`):

- **Temas de seguridad por revisar** = `40.0`
- **Temas ya revisados** = `14.0`
- **Temas revisados por semana** = `2.0`
- **Semanas de revisión** = `10.0`

Salidas:

- **Falta revisar**: `26.0`
- **Necesario por semana**: `2.6`
- **Proyección de revisados**: `34.0`
- **Progreso hasta aquí (%)**: `35.0`

```console
$ ./bin/ara6094 demo
Walking & Cycling Mobility Guide
{"agent":"ara6094","name":"Walking & Cycling Mobility Guide","inputs":[40.0,14.0,2.0,10.0],"result":[26.0,2.6,34.0,35.0]}
$ ./bin/ara6094 calculate 40.0 14.0 2.0 10.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | UI web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara6094","port":60940}` |
| `GET /api/demo` | Demo determinística en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → JSON de resultado |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus vecinos, tu casa y tus notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y ningún dato de vecinos o de tu casa se envía a ningún lugar. No reemplaza a un profesional calificado ni a los servicios de emergencia y no da recomendación personalizada de salud o seguridad. Salud y emergencia son solo educativos: en una emergencia, llama a los servicios de emergencia. Luces y reflectores son un seguro barato: luz blanca adelante, roja atrás y bandas reflectivas en los tobillos en movimiento.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinístico), la demo, diff del gráfico y compilación limpia.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
