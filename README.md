# FatecEstagio-Front - Aplicativo Native Coffe

Aplicativo mobile em **React Native com Expo** do **Native Coffe**, uma aplicação para gerenciamento do cardápio de uma cafeteria, desenvolvida durante o estágio na FATEC. O aplicativo consome a API do repositório [FatecEstagio-Back](https://github.com/MyNameIsGustavo/FatecEstagio-Back).

Para quem ainda não conhece: o usuário cria uma conta ou faz login e passa a navegar pelo cardápio, separado em cafés e aperitivos. Ele pode ver os detalhes de cada produto e cadastrar, editar ou excluir produtos por meio de um formulário em duas etapas.

## Funcionalidades

- **Login** e **cadastro** de usuário.
- **Tela inicial** com visão geral dos produtos.
- **Cardápios** de cafés e de aperitivos, com listagem em cards.
- **Detalhes do produto**, com opção de edição e exclusão.
- **Cadastro de produto em duas etapas**, com seleção de tipo, tamanho e quantidade.
- **Menu inferior** com as abas Início, Cafés, Aperitivos e Cadastro.
- Saudação ao usuário logado no cabeçalho.

## Tecnologias

- React Native 0.74 e React 18
- Expo SDK 51
- JavaScript
- React Navigation (native stack e bottom tabs)
- React Hook Form
- Axios
- React Native Element Dropdown, Vector Icons e Responsive Fontsize

## Arquitetura

O código segue uma organização em camadas próxima do padrão MVVM:

- **Views** (\`src/views\`): telas da aplicação, cada uma com seu *view controller*, que concentra o estado e a lógica.
- **Componentes** (\`src/componentes\`): elementos reutilizáveis, como cards, listas, campos de texto, modal e cabeçalho.
- **Models** (\`src/models\`): comunicação com a API e regras de apresentação dos dados de cliente e produto.
- **Hooks** (\`src/hooks\`): contexto de autenticação e de design (paleta de cores).
- **Rotas** (\`src/rotas\`): navegação em pilha e menu inferior.
- **Services** (\`src/services\`): cliente Axios da API.

## Estrutura do projeto

\`\`\`text
.
├── assets/                         # Ícones e imagens
├── src/
│   ├── componentes/                # Componentes reutilizáveis
│   ├── hooks/                      # Autenticação e design
│   ├── models/
│   │   ├── cliente/
│   │   └── produto/
│   ├── rotas/                      # Navegação
│   ├── services/api.js             # Cliente Axios
│   └── views/
│       ├── cadastro/
│       ├── cardapioAperitivos/
│       ├── cardapioCafes/
│       ├── detalhaProduto/
│       ├── formularioProduto/      # Etapas 1 e 2
│       ├── home/
│       └── login/
├── App.js
├── app.json
├── babel.config.js
└── package.json
\`\`\`

## Como executar

### Pré-requisitos

- Node.js e npm
- Aplicativo **Expo Go** no celular, ou um emulador Android/iOS
- A API [FatecEstagio-Back](https://github.com/MyNameIsGustavo/FatecEstagio-Back) em execução

### Configurar o endereço da API

Em \`src/services/api.js\`, ajuste o \`baseURL\` para o endereço IPv4 da máquina onde a API está rodando, seguido da porta da API:

\`\`\`js
export const api = axios.create({
    baseURL: "http://SEU_IP:5000/"
})
\`\`\`

### Passos

\`\`\`bash
git clone https://github.com/MyNameIsGustavo/FatecEstagio-Front.git
cd FatecEstagio-Front
npm install
npm start
\`\`\`

Leia o QR Code com o Expo Go ou use \`npm run android\` / \`npm run ios\`.

## Projetos relacionados

- [FatecEstagio-Back](https://github.com/MyNameIsGustavo/FatecEstagio-Back): API do Native Coffe.
- [SemanaTecnologiaFrontEnd](https://github.com/MyNameIsGustavo/SemanaTecnologiaFrontEnd): versão web do Native Coffe.

## Autor

Gustavo Rocha.
