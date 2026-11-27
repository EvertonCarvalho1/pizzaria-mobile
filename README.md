# Pizzaria Mobile

Aplicativo mobile para atendimento e gestão de pedidos de mesa em pizzaria, desenvolvido com **React Native**, **Expo** e **TypeScript**, integrado à API REST do repositório [pizzaria-backend](https://github.com/EvertonCarvalho1/pizzaria-backend).

## Funcionalidades

- **Autenticação persistida:** login com e-mail e senha (`POST /session`), armazenamento da sessão no `AsyncStorage` e envio automático do token `Bearer` nas requisições via Axios
- **Abertura de mesa:** criação de novos pedidos informando o número da mesa (`POST /order`)
- **Montagem do pedido:** seleção de categoria (`GET /category`) e produto (`GET /category/product`) por meio de modal customizado (`ModalPicker`), definição de quantidade, adição (`POST /order/add`) e remoção de itens (`DELETE /order/remove`)
- **Cancelamento e envio:** encerramento de mesa vazia (`DELETE /order`) e finalização do pedido para a cozinha (`PUT /order/send`)
- **Navegação protegida:** separação automática entre rotas públicas (`AuthRoutes`) e autenticadas (`AppRoutes`) com React Navigation

## Tecnologias

- [React Native](https://reactnative.dev/) & [Expo](https://expo.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [React Navigation (Native Stack)](https://reactnavigation.org/)
- [Axios](https://axios-http.com/)
- [AsyncStorage](https://react-native-async-storage.github.io/async-storage/)
- Context API (`AuthProvider`, `OrderProvider`, `CategoryProvider`, `ProductsProvider`)

## Estrutura do projeto

```text
src/
├── assets/       # Logo e recursos visuais
├── components/   # ListItem e ModalPicker
├── hooks/        # Contextos globais (auth, order, category, products)
├── pages/        # Telas: SignIn, Dashboard, Order e FinishOrder
├── routes/       # Controle de rotas públicas e autenticadas
└── services/     # Configuração do cliente Axios (api.ts)
```

## Como executar localmente

### Pré-requisitos

- Node.js instalado
- Backend [pizzaria-backend](https://github.com/EvertonCarvalho1/pizzaria-backend) em execução (porta `3333`)
- Aplicativo **Expo Go** no celular ou emulador Android/iOS configurado

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/EvertonCarvalho1/pizzaria-mobile.git
cd pizzaria-mobile

# 2. Instale as dependências
npm install
```

Antes de iniciar, ajuste a `baseURL` em `src/services/api.ts` para o endereço IP local da máquina onde a API `pizzaria-backend` está rodando:

```ts
const api = axios.create({
  baseURL: 'http://SEU_IP_LOCAL:3333',
})
```

Inicie o aplicativo com Expo:

```bash
npm start
# ou diretamente:
npm run android
npm run ios
```

## Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.
