# 🌳 ARA 5384 · Curador · Resiliência Emocional

[![CI](https://github.com/allyxzs/ara5384/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5384/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5384/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5384/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5384/)

## Sobre
Agent local-first e trilíngue para **Resiliência Emocional** no papel de **Curador**. Explore tradições, etiqueta e ideias econômicas.

- 🌳 Fundamentos de resiliência emocional
- 🌳 Plano semanal de resiliência emocional
- 🌳 Checklist de resiliência emocional
- 🌳 Notas de resiliência emocional

## Print
![ARA 5384 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5384 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Conteúdo educativo de bem-estar: não faz diagnóstico e não substitui terapia nem acompanhamento profissional. Em crise, procure ajuda profissional ou de emergência.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5384.cr` with specs in `spec/ara5384_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
