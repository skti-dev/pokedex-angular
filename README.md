# Pokédex Angular

Pokédex da primeira geração: os 151 Pokémon com busca por nome ou tipo e página de estatísticas, consumindo a [PokéAPI](https://pokeapi.co/).

[![Demo](https://img.shields.io/badge/demo-online-2ea44f)](https://skti-dev.github.io/pokedex-angular/)
![Angular 16](https://img.shields.io/badge/Angular-16-dd0031?logo=angular)
![TypeScript](https://img.shields.io/badge/TypeScript-5.1-3178c6?logo=typescript&logoColor=white)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](LICENSE)

![Lista dos Pokémon da primeira geração](docs/images/lista.png)

**[Abrir a demo](https://skti-dev.github.io/pokedex-angular/)** · [Ver outros projetos no hub](https://skti-dev.github.io/portfolio-vue-3/)

## Sobre

Projeto de estudo de Angular: lista, busca e rotas com dados reais de uma API pública. Não precisa de conta, chave nem backend; abre direto no navegador.

| Facilidade de uso | Status |
|---|---|
| Abre e usa | Funcional |

## Funcionalidades

- Lista dos 151 primeiros Pokémon com número, nome, tipos e imagem.
- Busca enquanto você digita: por nome e, se nenhum nome bater, por tipo (ex.: `fire`).
- Página de detalhes com nome japonês, imagem e estatísticas base.
- Carregamento e imagem de erro quando a API não responde.

## Imagens

| Busca por tipo | Detalhes |
|---|---|
| ![Busca por "fire" mostrando só Pokémon de fogo](docs/images/busca.jpg) | ![Página de detalhes do Pikachu com estatísticas](docs/images/detalhes.png) |

## Como usar

### Online

Abra **https://skti-dev.github.io/pokedex-angular/**. Digite um nome ou tipo na busca e clique num Pokémon para ver os detalhes.

### Rodar localmente

Requisitos: [Node.js](https://nodejs.org/) 18 ou mais novo e npm.

```bash
git clone https://github.com/skti-dev/pokedex-angular.git
cd pokedex-angular
npm install
npm start
```

Abra http://localhost:4200.

| Comando | O que faz |
|---|---|
| `npm start` | Servidor de desenvolvimento (`ng serve`) |
| `npm run build` | Build de produção em `dist/pokedex` |
| `npm test` | Testes unitários (Jasmine + Karma) |

## Configuração

Não há variáveis de ambiente: os dados vêm direto da PokéAPI pública.

## Stack

- [Angular](https://angular.dev/) 16 (módulos, Router, HttpClient)
- TypeScript e RxJS
- SCSS
- Jasmine + Karma

## Estrutura

```
src/app/
├── pages/
│   ├── home/        # lista com busca
│   └── details/     # estatísticas de um Pokémon
├── service/         # chamadas à PokéAPI
└── shared/          # cabeçalho, lista e campo de busca
```

## Créditos e avisos

- Dados e imagens: [PokéAPI](https://pokeapi.co/).
- Pokémon e os nomes relacionados são marcas registradas da Nintendo, Game Freak e The Pokémon Company. Projeto de estudo, sem fins lucrativos e sem vínculo com essas empresas.

## Licença

Código sob a licença MIT. Veja [`LICENSE`](LICENSE).

---

Feito por [Augusto Seabra](https://github.com/skti-dev) · parte do [hub de projetos](https://skti-dev.github.io/portfolio-vue-3/)
