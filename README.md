<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Status][status-shield]][repo-url]
[![Plataforma][platform-shield]][repo-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>Backend Node.js — OneBitCode</h1>

  <p>
    <strong>Repositório de estudos e aplicações práticas da trilha de Backend com Node.js, Express, TypeScript e Prisma ORM da OneBitCode.</strong>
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
    <li><a href="#módulos-e-conteúdo">Módulos e Conteúdo</a></li>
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

Este repositório concentra os exercícios, APIs e projetos práticos desenvolvidos na formação Backend Node.js da **OneBitCode**. A trilha avança do funcionamento interno do runtime (Event Loop, streams e manipulação de arquivos) até aplicações web MVC, middlewares, autenticação JWT e persistência com PostgreSQL e Prisma ORM.

### Construído Com

- [![Node.js][node-shield]][node-url]
- [![TypeScript][typescript-shield]][typescript-url]
- [![Express][express-shield]][express-url]
- [![PostgreSQL][postgres-shield]][postgres-url]
- [![Prisma][prisma-shield]][prisma-url]

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

## Módulos e Conteúdo

Mapeamento das pastas do repositório para consulta rápida:

| Pasta / Módulo | Conteúdo / Projeto Prático | Conceitos Abordados |
| :--- | :--- | :--- |
| `fundamentals_of_nodejs` | Base do runtime e ferramentas CLI | Event Loop, módulos, `fs`, `path`, `os`, interação via terminal |
| `web_applications` | Servidores HTTP e APIs com Express | Rotas estáticas/dinâmicas, POST/redirects, padrão MVC, JSON, middlewares |
| `sql_in_node.js_and_prisma__orm` | Persistência relacional no Node.js | Driver PostgreSQL, connection pool, relacionamentos, APIs com Prisma ORM |

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

## Execução Local

### Pré-requisitos

- Node.js 20+ e `npm`
- PostgreSQL (para os exercícios de banco de dados e Prisma)

### Instalação

```bash
git clone https://github.com/alissonpef/backend_onebitcode.git
cd backend_onebitcode

# Acesse a pasta da aula ou projeto desejado
cd web_applications/02_express

# Instale as dependências (quando houver package.json)
npm install

# Execute o script da aula
node index.js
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
