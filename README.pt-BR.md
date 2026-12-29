# Guia de Feiras e Venda da Produção · ARA 5933

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5933/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5933/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Feiras e Venda da Produção logo">

**Guia de embalagem e transporte da produção.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia de embalagem e transporte da produção. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ensine o primeiro passo seguro, não o manual inteiro: quem chega aprende fazendo uma rotina bem feita, com o guia aberto e ajuda profissional nomeada para as decisões que precisam dela.
- Vender bem a produção é aritmética mais confiança: conheça seus custos, embale e transporte com cuidado, registre cada dia de feira e nunca prometa preço que a estação ainda não deu.
- Progresso é informação, não pressão: uma semana de campo mais lenta é dado para o plano, e a estação dita o ritmo antes de qualquer prazo. Para decisões de animais, pragas, saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua propriedade, animais, clientes ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:59330> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Temas a aprender (tarefas de feira e venda)** = `24.0`
- **Temas já cobertos** = `6.0`
- **Temas por semana** = `1.0`
- **Semanas de estudo** = `7.0`

Saídas:

- **Temas restantes**: `18.0`
- **Necessário por semana**: `2.57`
- **Projeção de cobertos**: `13.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5933 demo
Fairs & Selling the Harvest Guide
{"agent": "ara5933", "name": "Fairs & Selling the Harvest Guide", "inputs": [24.0, 6.0, 1.0, 7.0], "result": [18.0, 2.57, 13.0, 25.0]}
$ ./bin/ara5933 calculate 24.0 6.0 1.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5933","port":59330}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua propriedade, culturas, animais e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e não substitui agrônomo, veterinário ou serviços de emergência, não dá recomendação agronômica ou veterinária personalizada e não promete produtividade nem preço. Manejo animal, pragas, saúde e emergência são só educativos. Vender bem a produção é aritmética mais confiança: conheça seus custos, embale e transporte com cuidado, registre cada dia de feira e nunca prometa preço que a estação ainda não deu.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (59xx · Campo, Agricultura & Vida Rural).
