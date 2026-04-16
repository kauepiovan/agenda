<h1 align="center">
  <br>
  Agenda App 📒
  <br>
</h1>

<h4 align="center">Um sistema completo de agenda de contatos com Autenticação, Proteção CSRF, e renderização via EJS. Desenvolvido em Node.js.</h4>

<p align="center">
  <a href="#-sobre-o-projeto">Sobre</a> •
  <a href="#%EF%B8%8F-funcionalidades">Funcionalidades</a> •
  <a href="#-tecnologias-utilizadas">Tecnologias</a> •
  <a href="#-como-executar">Como Executar</a> •
  <a href="#-estrutura-do-projeto">Estrutura</a>
</p>

---

## 🎯 Sobre o Projeto

O **Agenda App** é uma aplicação web Fullstack focada no gerenciamento de contatos pessoais. A aplicação fornece um ambiente seguro onde cada usuário tem sua própria lista de contatos e requer criação de conta/login para o acesso.

Este projeto não foi criado apenas para fins funcionais, mas também como exemplo prático da aplicação de um modelo de arquitetura **MVC (Model-View-Controller)** com **Express.js**, garantindo um código manutenível e escalável. A segurança da aplicação é priorizada com a utilização de proteções avançadas, como mitigação de ataques CSRF e gerenciamento seguro de sessão.

---

## ⚙️ Funcionalidades

- **Autenticação e Autorização**:
  - Criação de usuários com senha protegida via *bcryptjs*.
  - Login e controle de sessão gerenciados e salvos diretamente no MongoDB (*connect-mongo*).
  - Rotas protegidas (apenas usuários logados acessam ou editam contatos).
- **Gerenciamento de Contatos (CRUD)**:
  - Criação de novos contatos com informações (Nome, Sobrenome, E-mail, Telefone).
  - Listagem da agenda na dashboard exclusiva do usuário.
  - Edição de contatos existentes.
  - Associação de contatos diretamente à conta do usuário logado.
- **Segurança Avançada e Feedback**:
  - Utilização do `helmet` para o setting de headers seguros no Express.
  - Implementação de Tokens CSRF com `csurf` para previnir submissões maliciosas de formulários.
  - Sistema de mensagens Flash (`connect-flash`) orientando o usuário sobre sucessos, falhas ou avisos (alertas de validação/login).
  
---

## 🚀 Tecnologias Utilizadas

A aplicação adota um stack majoritariamente focado no ecossistema ECMAScript / Node.js.

### Backend Integrado
* **[Node.js](https://nodejs.org/) & [Express.js](https://expressjs.com/)**: Construção de todo o núcleo e roteamento da Web API.
* **[MongoDB](https://www.mongodb.com/) & [Mongoose](https://mongoosejs.com/)**: Banco de Dados NoSQL e seu correspondente ODM para modelagem de entidades (Users / Contatos).
* **[EJS](https://ejs.co/)**: Motor de Views (Template Engine) engatado ao Express para renderização no lado servidor com dados dinâmicos.

### Segurança & Middlewares
* **[Helmet](https://helmetjs.github.io/)**: Proteção de headers HTTP.
* **[Bcryptjs](https://www.npmjs.com/package/bcryptjs)**: Criptografia de mãos invisíveis nas senhas (hash and salt).
* **[Csurf](https://github.com/expressjs/csurf) / [Connect-Flash](https://www.npmjs.com/package/connect-flash)**: Defesa contra Cross-Site Request Forgery e feedback transitório nas requisições da Sessão.

### Frontend Asset Bundling
* **[Webpack 5](https://webpack.js.org/) & [Babel v7](https://babeljs.io/)**: Compilação de código JavaScript moderno compatível com navegadores antigos, agrupamento de CSS/Assets.

---

## 💻 Como Executar

Seja você um recrutador analisando o código, ou um desenvolvedor testando para contribuir; executar o Node na sua máquina é simples:

### Pré-requisitos
- **Node.js**: Instalado na máquina (v16 ou superior é recomendado).
- **MongoDB**: Uma conta e cluster via [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) ou instância local.

### Passos

1. **Clone este repositório**
   ```bash
   git clone <link-do-repositorio>
   cd Agenda
   ```

2. **Instale as dependências**
   ```bash
   npm install
   ```

3. **Configure as Variáveis de Ambiente**
   Na raiz do projeto, crie um arquivo chamado `.env` contendo a seguinte configuração:
   ```env
   CONNECTIONSTRING=mongodb+srv://<usuario>:<senha>@<cluster>.mongodb.net/<nome_do_bd>?retryWrites=true&w=majority
   ```

4. **Compile o Frontend (Opcional, caso não via npm install)**
   ```bash
   npm run dev
   ```

5. **Inicie a Aplicação**
   ```bash
   npm start
   ```

6. Acesse via Navegador: `http://localhost:3000`

---

## 📁 Estrutura do Projeto

Navegar pela arquitetura do projeto ajuda muito a entender como as coisas funcionam. Aqui está um resumo da organização padrão **MVC**:

```text
Agenda/
├── frontend/             # Root para assets não-compilados (SCSS/JS) antes de passar pelo Webpack
├── public/               # Assets compilados em bundle e imagens disponíveis externamente
├── src/                  # Código fonte central MVC
│   ├── controllers/      # Controladores base que lidam com Requisições X Respostas
│   │   ├── contatoController.js
│   │   ├── homeController.js
│   │   └── loginController.js
│   ├── middlewares/      # Interceptadores (Segurança CSURF, Tratamento de Globais, Login Required)
│   ├── models/           # Schemas Mongoose para Usuários e Contatos     
│   └── views/            # Todos os arquivos .ejs (includes de header/footer, páginas de erro, index, etc)
├── .env                  # Variáveis de armazenamento sensível
├── package.json          # Dependências do Node.js
├── routes.js             # Gestor concentrado das rotas do Express (Controllers Mapping)
├── server.js             # Entrada do aplicativo - Bootstrapping, conexão à base, ativação dos middlewares
└── webpack.config.js     # Configuração de bundling dos assets
```

---

<p align="center">
  <i>Construído com muito empenho ☕ para demonstrar bases sólidas em Node.js e Server-Side Rendering (SSR).</i>
</p>
