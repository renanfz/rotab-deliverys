# Rota B · Controle de entregas

App web mobile-first para motoristas de distribuição alimentícia acompanharem as entregas do dia.

🔗 Demo: https://renanfz.github.io/rotab-deliverys/ · Feito com React, TypeScript e Tailwind CSS

<p align="center">
  <img src="docs/img/screen1.png" width="250" alt="Lista de rotas do dia">
  <img src="docs/img/screen2.png" width="250" alt="Rota com progresso e mapa">
  <img src="docs/img/screen3.png" width="250" alt="Detalhe da entrega">
</p>

## O que o app faz
- Lista as rotas do dia, com cidade e data
- Mostra o progresso da rota (ex.: 7 de 12 entregas concluídas)
- Lista as paradas e exibe o percurso em um mini mapa (MapLibre)
- Mostra os dados da entrega: cliente, endereço e detalhes
- Abre o endereço no app de mapas do celular (Google Maps)
- Permite marcar a entrega como concluída

## Decisões técnicas
- **Estado armazenado x derivado:** a API guarda só os dados brutos (entregas e status). O progresso da rota é calculado no frontend a partir deles, então não existe um contador separado para ficar dessincronizado.
- **Rotas dinâmicas:** `/route?id=0&progress=0` e `delivery?id=0`, com React Router. Cada tela tem URL própria.
- **Escrita com feedback:** o PATCH de confirmação trava o botão durante a requisição e, se falhar, mostra um Toast e mantém o usuário na tela para tentar de novo.
- **Navegação externa:** o endereço na tela de detalhes abre o app de mapas do aparelho.

## Limitações (de propósito)
- API mockada com json-server, sem backend real
- Sem login nem controle de usuários
- A API da demo está no plano gratuito do Render: a primeira requisição pode levar cerca de 1 minuto
- Visualização da NFe ainda não disponível (em breve)

## Como rodar

Precisa de Node.js 22 e npm.

```bash
git clone https://github.com/renanfz/rotab-deliverys.git
cd rotab-deliverys
npm install
cp .env.example .env
```

O mini mapa usa o MapTiler. Crie uma chave gratuita em https://cloud.maptiler.com e cole em `VITE_MAPTILER_KEY` no arquivo `.env`. Sem a chave, o mapa não carrega.

Em um terminal, suba a API mock (json-server) em `http://localhost:3001`:

```bash
npm run api
```

Em outro, suba o frontend:

```bash
npm run dev
```

O app abre em `http://localhost:5173`.

## Requisitos
[Requisitos funcionais e não funcionais](./docs/requisitos.md)
