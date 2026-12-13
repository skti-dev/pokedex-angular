# Pokedex

Pokédex da primeira geração (151 Pokémons) feita em Angular, consumindo a [PokéAPI](https://pokeapi.co/).

[Visitar](https://skti-dev.github.io/pokedex-angular/)

![image](https://github.com/skti-dev/pokedex-angular/assets/38216218/be1ff7a3-a115-419d-b2a6-2d2d9c6b90a7)

![image](https://github.com/skti-dev/pokedex-angular/assets/38216218/b25877c2-9345-4db7-a2f5-1d7083ef9a3b)

![image](https://github.com/skti-dev/pokedex-angular/assets/38216218/fd4fc47c-1d96-4701-b39c-d2c8a6dcde8c)

![image](https://github.com/skti-dev/pokedex-angular/assets/38216218/7631323e-48b0-4e11-aa30-c0b3259c6b47)

## Funcionalidades

- Lista dos 151 primeiros Pokémons com número, nome, tipos e imagem.
- Busca em tempo real por nome ou, se nenhum nome corresponder, por tipo.
- Página de detalhes (`/details/:id`) com imagem, nome da espécie e estatísticas base.
- Estados de carregamento e imagem de erro quando a API não responde.

## Stack

- [Angular](https://angular.dev/) 16 (módulos, Router, HttpClient)
- TypeScript, RxJS
- SCSS
- Jasmine + Karma para testes
- `angular-cli-ghpages` para publicação no GitHub Pages

## Como rodar

Pré-requisitos: Node.js e npm.

```bash
npm install
npm start
```

Abra http://localhost:4200. O `npm start` executa `ng serve`.

Outros scripts:

```bash
npm run build   # build de produção em dist/pokedex
npm test        # testes unitários (Karma)
```

Não há variáveis de ambiente: os dados vêm direto da PokéAPI pública.

## Aviso de marca

Pokémon e os nomes relacionados são marcas registradas da Nintendo, Game Freak e The Pokémon Company. Este é um projeto de estudo, sem fins lucrativos e sem vínculo com essas empresas. Os dados e imagens são obtidos da [PokéAPI](https://pokeapi.co/).

## Licença

O código deste projeto é distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE).
