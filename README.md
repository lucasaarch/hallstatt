# Hallstatt · Europa de inverno

Site estático para planejar a viagem: três versões do roteiro, guia de cidades, orçamento e controle de reservas. Valores estimados, sem pagamentos confirmados.

## Executar

Abra `dist/index.html` ou execute `python -m http.server 8080 -d dist`.

## Estrutura

- `dist/index.html`: interface responsiva.
- `dist/trip-data.js`: roteiro e modelo de despesas.
- `dist/meme.jpg` e `dist/cover.jpg`: imagens.

As edições de reservas ficam apenas no navegador e podem ser exportadas/importadas como JSON. Este repositório é público: não versione comprovantes, documentos, códigos de reserva, dados de cartão ou pagamentos identificáveis.
