# Guia de Mobilidade a Pé e de Bicicleta · ARA 6094

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6094/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6094/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Mobilidade a Pé e de Bicicleta logo">

**Guia de segurança para pedestre e ciclista.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia de segurança para pedestre e ciclista. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Seja previsível antes de ser corajoso: sinalize curvas, mantenha sua linha e presuma que motoristas não viram você até o contato visual dizer o contrário.
- Luzes e refletores são seguro barato: luz branca na frente, vermelha atrás e faixas refletivas nos tornozelos em movimento.
- A zona da porta é real: pedale a uma largura de porta dos carros estacionados, mesmo quando a faixa pintada convida a chegar perto.
- Guia apenas educativo: não substitui a lei de trânsito, instrutor habilitado nem serviços de emergência. Em emergência, ligue para os serviços de emergência.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60940> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Temas de segurança a revisar** = `40.0`
- **Temas já revisados** = `14.0`
- **Temas revisados por semana** = `2.0`
- **Semanas de revisão** = `10.0`

Saídas:

- **Falta revisar**: `26.0`
- **Necessário por semana**: `2.6`
- **Projeção de revisados**: `34.0`
- **Progresso até aqui (%)**: `35.0`

```console
$ ./bin/ara6094 demo
Walking & Cycling Mobility Guide
{"agent":"ara6094","name":"Walking & Cycling Mobility Guide","inputs":[40.0,14.0,2.0,10.0],"result":[26.0,2.6,34.0,35.0]}
$ ./bin/ara6094 calculate 40.0 14.0 2.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | UI web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6094","port":60940}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → JSON de resultado |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Luzes e refletores são seguro barato: luz branca na frente, vermelha atrás e faixas refletivas nos tornozelos em movimento.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
