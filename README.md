<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Status][status-shield]][repo-url]
[![Plataforma][platform-shield]][platform-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>Backend Node.js — OneBitCode</h1>

  <p>
    <strong>Repositório de estudos e aplicações práticas da trilha de Backend Node.js, Express e Prisma ORM da <a href="https://onebitcode.com/">OneBitCode</a>.</strong>
  </p>

  <p>
    <a href="#sobre-o-curso">Sobre o Curso</a>
    &middot;
    <a href="#construído-com">Tecnologias</a>
    &middot;
    <a href="#módulos-e-conteúdo">Módulos</a>
    &middot;
    <a href="#execução-local">Execução Local</a>
  </p>
</div>

<!-- ÍNDICE -->
<details>
  <summary><strong>Índice de Navegação</strong></summary>
  <ol>
    <li>
      <a href="#sobre-o-curso">Sobre o Curso</a>
      <ul>
        <li><a href="#construído-com">Construído Com</a></li>
      </ul>
    </li>
    <li>
      <a href="#módulos-e-conteúdo">Módulos e Conteúdo</a>
      <ul>
        <li><a href="#1-fundamentals-of-nodejs">1. Fundamentals of Node.js</a></li>
        <li><a href="#2-web-applications">2. Web Applications</a></li>
        <li><a href="#3-sql-in-nodejs-and-prisma-orm">3. SQL in Node.js and Prisma ORM</a></li>
      </ul>
    </li>
    <li>
      <a href="#execução-local">Execução Local</a>
      <ul>
        <li><a href="#pré-requisitos">Pré-requisitos</a></li>
        <li><a href="#instalação">Instalação</a></li>
      </ul>
    </li>
    <li><a href="#contato">Contato</a></li>
  </ol>
</details>

---

## Sobre o Curso

Este repositório concentra os exercícios, APIs e aplicações desenvolvidos na formação Backend Node.js da **[OneBitCode](https://onebitcode.com/)**. A trilha avança do funcionamento interno do runtime (Event Loop, CommonJS vs ES Modules e manipulação de arquivos) até servidores HTTP/Express em arquitetura MVC, middlewares, autenticação e persistência relacional com PostgreSQL e Prisma ORM.

### Construído Com

- [![Node.js][node-shield]][node-url]
- [![TypeScript][typescript-shield]][typescript-url]
- [![Express][express-shield]][express-url]
- [![PostgreSQL][postgres-shield]][postgres-url]
- [![Prisma][prisma-shield]][prisma-url]

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

## Módulos e Conteúdo

### 1. Fundamentals of Node.js

| Subpasta (`fundamentals_of_nodejs/`) | Conteúdo |
| :--- | :--- |
| `01_event_loop` | Fluxo assíncrono e Event Loop com leitura de arquivos |
| `02_modules_nodejs` | Comparativo entre CommonJS (`sum.cjs`) e ES Modules (`subtract.mjs`) |
| `03_file_manipulation` | Operações `read_file.js`, `write_file.js`, `rename.js` e `unlink.js` |
| `04_path` / `05_operating_systems` | Resolução de caminhos (`path`) e informações do sistema (`os`) |
| `06_terminal_interactions` / `07_command_line_arguments` | Entrada interativa no terminal e leitura de `process.argv` |
| `08_practical_project` | Projeto prático `html_escaper.js` para escapar tags HTML via CLI |
| `exercises/` (`01_exercise` a `03_exercise`) | Exercícios práticos de módulos, sistema e CLI |

### 2. Web Applications

| Subpasta (`web_applications/`) | Conteúdo |
| :--- | :--- |
| `01_http` / `02_express` | Servidor nativo `http` e introdução ao Express.js |
| `03_returning_static_files` / `04_returning_dynamic_files` | Entrega de assets estáticos e templates dinâmicos |
| `05_post_and_redirections` / `07_returning_json` | Recebimento de formulários POST, redirects e respostas JSON |
| `06_project_mvc` | Aplicação web completa estruturada no padrão Model-View-Controller |
| `08_middlewares` | Criação e encadeamento de middlewares no Express |

### 3. SQL in Node.js and Prisma ORM

| Subpasta (`sql_in_node.js_and_prisma__orm/`) | Conteúdo |
| :--- | :--- |
| `01_basic_driver` / `02_connection_pool` | Conexão direta ao PostgreSQL (`pg`), criação de tabelas e pool de conexões |
| `03_api` | API REST de produtos (`products_controller.js`, `sync_database.js`) |
| `04_relationship` | API com relacionamentos entre `customers`, `orders` e `products` |
| `05_prisma` | Schema Prisma, migrations SQL (`init`, `create_users_table`) e rotas para `users`, `post` e `tags` |
| `exercises/` (`01_exercise` a `03_exercise`) | Exercícios completos replicando driver puro, API relacional e Prisma |

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

## Execução Local

### Pré-requisitos

- Node.js 20+ e `npm`
- PostgreSQL (para os módulos de `sql_in_node.js_and_prisma__orm`)

### Instalação

```bash
git clone https://github.com/alissonpef/backend_onebitcode.git
cd backend_onebitcode

# Acesse o submódulo desejado (cada projeto possui seu próprio package.json)
cd sql_in_node.js_and_prisma__orm/05_prisma

# Instale as dependências e rode as migrations (quando houver Prisma)
npm install
npx prisma migrate dev

# Execute o servidor
node src/server.js
```

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

## Contato

**Álisson Pereira Ferreira**

- E-mail: [alissonpef@gmail.com](mailto:alissonpef@gmail.com)
- LinkedIn: [linkedin.com/in/alisson-pereira-ferreira](https://www.linkedin.com/in/alisson-pereira-ferreira/)
- GitHub: [@alissonpef](https://github.com/alissonpef)

Repositório: [https://github.com/alissonpef/backend_onebitcode](https://github.com/alissonpef/backend_onebitcode)

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

Made with ❤️ by **Alisson Pereira**.

<!-- MARKDOWN SHIELDS & URL REFERENCES -->

[status-shield]: https://img.shields.io/badge/Estudos-Concluído-2ea44f?style=for-the-badge
[platform-shield]: https://img.shields.io/badge/Plataforma-OneBitCode-1f6feb?style=for-the-badge
[platform-url]: https://onebitcode.com/
[repo-url]: https://github.com/alissonpef/backend_onebitcode
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/alisson-pereira-ferreira/
[node-shield]: https://img.shields.io/badge/Node.js-20+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white
[node-url]: https://nodejs.org/
[typescript-shield]: https://img.shields.io/badge/TypeScript-5+-3178C6?style=for-the-badge&logo=typescript&logoColor=white
[typescript-url]: https://www.typescriptlang.org/
[express-shield]: https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white
[express-url]: https://expressjs.com/
[postgres-shield]: https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white
[postgres-url]: https://www.postgresql.org/
[prisma-shield]: https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white
[prisma-url]: https://www.prisma.io/
