# Paróquia São Rafael – Mooca

Site da Paróquia São Rafael, na Mooca (São Paulo): [paroquiasaorafaelmooca.com.br](https://paroquiasaorafaelmooca.com.br)

## Sobre o projeto

Este é um **trabalho voluntário** que faço para a comunidade que frequento. O objetivo é ajudar a igreja na comunicação com os fiéis e na divulgação dos projetos sociais da comunidade.

O projeto nasceu de uma necessidade do **Arraiá de São Rafael**: criar um cardápio e uma calculadora de preços online para facilitar o fluxo da festa junina. A partir daí, cresceu e virou o site da paróquia.

## O que tem aqui

- **Site da paróquia** (`index.html`, `historia.html`, `padroeiro.html`, `sacramentos.html`, `barnabitas.html`): informações, horários, avisos e história da comunidade.
- **Arraiá de São Rafael** (`arraia/`): cardápio, calculadora de preços, bingo, mapa, patrocinadores e versões para impressão do cardápio com QR code.
- **Avisos** (`avisos.json`, `scripts/`, `.github/workflows/`): atualização automática dos avisos da paróquia. Veja [scripts/README-avisos.md](scripts/README-avisos.md).

## Como rodar

É um site estático (HTML, CSS e JavaScript), publicado pelo GitHub Pages. Para ver localmente, basta abrir o `index.html` no navegador ou servir a pasta:

```bash
npx serve .
```
