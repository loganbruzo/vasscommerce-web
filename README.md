# VassCommerce

Sistema web de gerenciamento e visualização de produtos, desenvolvido com React e Vite, integrado a uma API REST com Spring Boot.

## Funcionalidades

- Listagem de produtos.
- Filtro por categoria.
- Busca de produtos pelo nome.
- Cadastro de produtos.
- Edição de produtos.
- Exclusão de produtos com confirmação.
- Validação de campos e tratamento de erros da API.
- Exibição de preços promocionais e disponibilidade em estoque.

## Tecnologias utilizadas

- React
- Vite
- JavaScript
- CSS
- API REST com Spring Boot

## Como executar

### 1. Iniciar a API

A API precisa estar rodando na porta `8080`.

Na pasta do projeto da API, execute:

```bash
java -jar target/vasscommerce-api.jar
```

### 2. Iniciar o frontend

Abra o terminal na pasta `vasscommerce-web` e instale as dependências:

```bash
npm install
```

Depois, inicie o projeto:

```bash
npm run dev
```

Acesse:

http://localhost:5173/

### 3. Executar a versão de produção

Para verificar o código e gerar a versão de produção:

```bash
npm run lint
npm run build
npm run preview
```

O preview ficará disponível em:

http://localhost:4173/

## Organização do projeto

```text
src/
├── features/
│   └── catalogo/
│       ├── components/
│       ├── hooks/
│       ├── pages/
│       ├── services/
│       └── utils/
│
├── shared/
│   ├── api/
│   ├── components/
│   └── utils/
│
├── App.jsx
└── index.css
```

## Integração com a API

O frontend utiliza os seguintes métodos HTTP:

- GET: listar e buscar produtos e categorias.
- POST: cadastrar produtos.
- PUT: atualizar produtos.
- DELETE: excluir produtos.

O Vite utiliza um proxy para encaminhar as requisições iniciadas com `/api` para a API Spring Boot na porta `8080`.

## Uso de Inteligência Artificial

Foi utilizada uma ferramenta de Inteligência Artificial (ChatGPT) como auxílio na elaboração e organização deste README.