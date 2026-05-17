# Testes de API - Trello

## Descrição
Projeto de automação de testes da API REST do Trello utilizando:
- Postman + Newman para execução CLI
- Vitest + Axios para testes em código

## Pré-requisitos
- Node.js 18+
- npm
- Newman global: `npm install -g newman`

## Como executar

### Com Newman (Postman)

newman run trello-collection.json --reporters cli,json,html