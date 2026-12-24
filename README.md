# Catálogo de filmes

**Português** · [English](README.en.md)

Catálogo de filmes interativo, com contas de usuário e painel de administração. O JSON Server simula o back-end a partir de um arquivo JSON.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap 5.3](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)

## Funcionalidades

- Cadastro e login de usuários
- Pesquisa por título ou categoria
- Páginas por gênero e por categoria
- Filmes favoritos e perfil editável
- Painel de administração para criar, editar e excluir filmes
- Gráfico com a distribuição dos gêneros

## Tecnologias

| Camada | Escolha |
|---|---|
| Interface | HTML, CSS e Bootstrap 5.3 |
| Lógica | JavaScript, sem framework |
| Gráfico | Chart.js |
| Back-end simulado | JSON Server |

## Como executar

```bash
git clone https://github.com/maria-brito15/catalogo-filmes.git
cd catalogo-filmes
```

```bash
npm install
npm start
```

O site fica em `http://localhost:3000`. É preciso entrar com uma conta: crie a sua ou use uma destas, que existem só para teste local:

| Perfil | E-mail | Senha |
|---|---|---|
| Administrador | `admin@abc.com` | `123` |
| Usuário comum | `user@abc.com` | `123` |

O painel em `/dashboard.html` só abre para o administrador.

## Estrutura do projeto

```
db/db.json            # filmes e usuários
public/
├── *.html            # páginas do site
└── assets/
    ├── css/
    ├── images/
    └── scripts/      # um arquivo por página ou função
```

## Telas

**Página inicial**

![Página inicial](public/assets/images/prints/inicial/entrada.png)

**Resultados da pesquisa**

![Resultados da pesquisa](public/assets/images/prints/exemplo_pesquisa.png)

**Detalhes do filme**

![Detalhes do filme](public/assets/images/prints/detalhes.png)

**Categorias**

![Categorias](public/assets/images/prints/categorias/populares.png)

**Filtro por gênero**

![Filtro por gênero](public/assets/images/prints/genero_pesquisa/depois.png)

**Favoritos**

![Favoritos](public/assets/images/prints/favoritos.png)

**Perfil**

![Perfil](public/assets/images/prints/perfil.png)

**Painel de administração**

![Painel de administração](public/assets/images/prints/dashboard.png)

---

Desenvolvido por [Maria Brito](https://dudabrito.netlify.app/)
