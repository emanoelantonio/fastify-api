# Fastify API

Este é um template de API utilizando o framework [Fastify](https://www.fastify.io/), com suporte a CORS, Swagger para documentação e validação de esquemas com Zod.

## Tecnologias Utilizadas

- **Fastify**: Framework web rápido e eficiente.
- **@fastify/cors**: Suporte a CORS.
- **@fastify/swagger**: Geração de documentação OpenAPI.
- **fastify-type-provider-zod**: Integração com Zod para validação e serialização.
- **Zod**: Biblioteca para validação de esquemas.

## Pré-requisitos

- Node.js (versão 18 ou superior)
- Gerenciador de pacotes npm ou yarn

## Instalação

1. Clone o repositório:

   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd fastify-api
   ```

2. Instale as dependências:

   ```bash
   npm install
   ```

3. Crie um arquivo .env na raiz do projeto, se necessário.

## Scripts Disponíveis

. **npm run dev**: Inicia o servidor em modo de desenvolvimento com hot-reload. <br>
. **npm run start:** Inicia o servidor em produção. <br>
. **npm run format:** Formata o código utilizando o Biome.

## Uso

1. Inicie o servidor em modo de desenvolvimento:
   ```bash
   npm run dev
   ```
2. Acesse a API em http://localhost:3333.<br>
3. Acesse a documentação Swagger em http://localhost:3333/docs.
