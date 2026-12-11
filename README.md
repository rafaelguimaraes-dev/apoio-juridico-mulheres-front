# JurisApoio — Front-end

Interface web da **JurisApoio**, plataforma que conecta mulheres vítimas de violência a advogados voluntários, com orientação jurídica gratuita, confidencial e segura.

> 🔗 Back-end (API em Java/Spring Boot): [apoio-juridico-mulheres](https://github.com/rafaelguimaraes-dev/apoio-juridico-mulheres)

## Funcionalidades

- Página inicial com acesso rápido à ajuda e botão de **saída de emergência**, que troca a página por um site neutro
- Conteúdo de orientação sobre direitos
- Login com autenticação por token e rotas protegidas
- Painéis separados por perfil: **vítima**, **advogado voluntário** e **administrador**
- **Chat seguro** entre vítima e advogado

## Tecnologias

React 19 · TypeScript · Vite · React Router · Axios · React Hook Form + Zod · Tailwind CSS · Cloudflare (deploy)

## Estrutura

```
jurisapoio-frontend/src
├── components/   # layout da aplicação
├── contexts/     # contexto de autenticação
├── pages/        # páginas públicas e painéis (vítima, advogado, admin)
├── routes/       # rotas e rota protegida
├── services/     # chamadas à API com Axios
├── types/        # tipos TypeScript
└── utils/        # armazenamento do token
```

## Como rodar

```bash
cd jurisapoio-frontend
npm install
npm run dev
```

A URL da API fica na variável `VITE_API_URL`, no arquivo `.env`. Por padrão ela aponta para `http://localhost:8080`, onde roda o back-end.

## Equipe

Projeto desenvolvido em equipe na UFVJM:

- [@rafaelguimaraes-dev](https://github.com/rafaelguimaraes-dev)
- [@alexherivelton](https://github.com/alexherivelton)
- [@marcioajribeiro](https://github.com/marcioajribeiro)
- [@ChristianNetto](https://github.com/ChristianNetto)
- [@monteiroraquel](https://github.com/monteiroraquel)
