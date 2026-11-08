\# Requisitos · Rota B

Documento de requisitos do MVP. Para visão geral e como rodar, veja o [README](../README.md).

## Objetivo

Validar o fluxo de trabalho de um motorista de distribuição alimentícia durante as entregas do dia (supermercados, bares e restaurantes), com uma interface simples, pensada para uso na rua.

## Usuário

- Motorista / entregador

## Requisitos funcionais (RF)

Ações que o sistema permite ao usuário:

- **RF01 · Listagem de rotas:** listar as rotas disponíveis do dia, com cidade e data.
- **RF02 · Progresso da rota:** ao abrir uma rota, exibir o progresso (ex.: "7 de 12 entregas concluídas"), recalculado a cada entrega confirmada.
- **RF03 · Sequência de paradas:** listar as entregas da rota na ordem de parada configurada.
- **RF04 · Visualização do percurso:** exibir, na tela da rota, um mini mapa embutido (MapLibre) com o percurso.
- **RF05 · Detalhes da entrega:** exibir cliente, endereço completo e detalhes.
- **RF06 · Abrir no app de mapas:** abrir o endereço do cliente no app de mapas do aparelho (ex.: Google Maps, Waze).
- **RF07 · Confirmação de entrega:** marcar uma entrega pendente como concluída.

## Requisitos não funcionais (RNF)

Restrições técnicas, de usabilidade e de arquitetura:

- **RNF01 · Stack:** frontend em React e TypeScript, com Vite e Tailwind CSS.
- **RNF02 · Roteamento:** navegação com React Router, com URLs próprias para cada rota (`/rota/:routeId`) e para cada entrega (`/rota/:routeId/entrega/:deliveryId`).
- **RNF03 · Interface:** mobile-first, pensada para telas pequenas e uso com uma das mãos.
- **RNF04 · Autenticação:** o MVP não tem login nem controle de usuários.
- **RNF05 · API:** consumo de uma API REST mockada com json-server, com leitura de recursos aninhados e atualização de status via `PATCH`.
- **RNF06 · Mapas:** o mini mapa do percurso é embutido na tela da rota (MapLibre, com tiles do MapTiler). A navegação até o cliente não usa mapa embutido: o endereço é aberto no app de mapas nativo do aparelho (ex.: `geo:latitude,longitude`).
- **RNF07 · Feedback e erros:** telas de leitura (`GET`) exibem estado de carregamento. Ações de escrita (`PATCH`) travam o botão com um indicador de carregamento e, em caso de erro, exibem um Toast e mantêm o usuário na tela para tentar de novo.

## Fora do escopo do MVP

- Login e controle de usuários
- Emissão de nota fiscal (o app só mostra o resumo e os itens da NFe)
- Backend real (a API é mock)