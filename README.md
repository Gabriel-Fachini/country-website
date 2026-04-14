# Countries Explorer

Aplicação Astro + React para navegar por países usando a REST Countries API. Inclui busca, filtro por região, rolagem infinita e páginas de detalhes com dados geográficos e culturais.

## Funcionalidades
- Grid com rolagem infinita, cards com bandeira, capital, região e população.
- Busca por nome e filtro por região com estados de carregamento/erro.
- Página de detalhes com abas (geral, geografia, cultura), países vizinhos e mapa incorporado.
- Tema claro/escuro preservado no `localStorage`.

## Tecnologias
- Astro 5, React 19 e Tailwind CSS 4.
- Radix UI + componentes utilitários (`class-variance-authority`, `tailwind-merge`).
- REST Countries API para dados e Google Maps Embed para localização.

## Como rodar
1) Requisitos: Node.js 18+ e npm.
2) Instale as dependências: `npm install`
3) Ambiente de desenvolvimento: `npm run dev`
4) Build estático: `npm run build`
5) Pré-visualizar o build: `npm run preview`

## Estrutura rápida
- `src/pages/index.astro`: landing com grid e filtros.
- `src/pages/country/[code].astro`: página de detalhes, mapa e países vizinhos.
- `src/components/*`: cards, filtros, grids e componentes de UI.
- `src/lib/api/countryService.ts`: integrações com a REST Countries API.
- `src/styles/global.css`: estilos globais e tokens de tema.

## Notas
- O build estático consulta a REST Countries API; é preciso ter acesso à rede para gerar as páginas.
- O enunciado anonimizado do desafio está em `CHALLENGE.md`.
