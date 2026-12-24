# Hallstatt · Europa de inverno

Site estático para planejar a viagem: três versões do roteiro, guia de cidades, orçamento e controle de reservas. Valores estimados, sem pagamentos confirmados.

## Executar

Abra `dist/index.html` ou execute `python -m http.server 8080 -d dist`.

## Estrutura

- `dist/index.html`: interface responsiva.
- `dist/trip-data.js`: roteiro e modelo de despesas.
- `dist/meme.jpg` e `dist/cover.jpg`: imagens.

As edições de reservas ficam apenas no navegador e podem ser exportadas/importadas como JSON. Este repositório é público: não versione comprovantes, documentos, códigos de reserva, dados de cartão ou pagamentos identificáveis.

## Guia de viagem

`dist/city-guide.js` reúne mercados, comida econômica, cafés, custos de acesso, alertas de feriados e paradas sugeridas. Horários e tarifas de dezembro de 2027 ainda precisam ser verificados. As rotas de carro estão em rascunho.

## Publicação (GitHub Pages)

No repositório, abra **Settings → Pages**. Em **Build and deployment**, selecione **Deploy from a branch**, `main` e `/(root)`, e salve. O `index.html` da raiz redireciona para a aplicação em `dist/`. Após o primeiro deploy, cada push na main atualiza o site. URL esperada: https://lucasaarch.github.io/hallstatt/ — confirme a publicação no painel antes de compartilhar.

Não há backend nem banco compartilhado; a exportação JSON mantém os dados sob controle do grupo.
