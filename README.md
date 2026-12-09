# Paróquia São Rafael – Mooca

Site da Paróquia São Rafael, na Mooca (São Paulo): [paroquiasaorafaelmooca.com.br](https://paroquiasaorafaelmooca.com.br)

## Sobre o projeto

Este é um **trabalho voluntário** que faço para a comunidade que frequento. O objetivo é apoiar a igreja na comunicação com os fiéis e na divulgação dos projetos sociais da comunidade.

Tudo começou com uma necessidade do **Arraiá de São Rafael**: ter um cardápio e uma calculadora de preços online para agilizar o atendimento e o fluxo da festa junina. A partir daí o projeto cresceu e virou o site da paróquia.

Foi também o meu **primeiro projeto de _vibe coding_**, desenvolvido com a ajuda do **Codex** e do **Claude Code**.

## O que tem aqui

- **Site da paróquia** (`index.html`, `historia.html`, `padroeiro.html`, `sacramentos.html`, `barnabitas.html`): informações, horários, avisos e a história da comunidade.
- **Arraiá de São Rafael** (`arraia/`): cardápio, calculadora de preços, mapa, patrocinadores e versões do cardápio com QR code para impressão.
- **Sorteio de Bingo** (`arraia/bingo.html`): sistema para sortear as pedras do bingo da festa. Acesse em [paroquiasaorafaelmooca.com.br/arraia/bingo.html](https://paroquiasaorafaelmooca.com.br/arraia/bingo.html).
- **Avisos** (`avisos.json`, `scripts/`, `.github/workflows/`): atualização automática dos avisos da paróquia. Veja [scripts/README-avisos.md](scripts/README-avisos.md).

## O que aprendi

Além de ajudar a comunidade, o projeto foi uma ótima escola. Com ele aprendi a:

- registrar um domínio próprio e hospedar o site no **GitHub Pages**;
- acompanhar as visitas com o **Google Analytics**;
- aplicar boas práticas de **SEO** para que o site seja encontrado nas buscas;
- **monetizar** o site com anúncios, ajudando a cobrir os custos do projeto.

## Como rodar

É um site estático (HTML, CSS e JavaScript), publicado pelo GitHub Pages. Para ver localmente, basta abrir o `index.html` no navegador ou servir a pasta:

```bash
npx serve .
```
