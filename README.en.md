# Movie catalog

[Português](README.md) · **English**

An interactive movie catalog with user accounts and an admin panel. JSON Server simulates the back end from a JSON file. The interface is in Portuguese.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap 5.3](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)

## Features

- User sign-up and login
- Search by title or category
- Pages by genre and by category
- Favorite movies and an editable profile
- Admin panel to create, edit and delete movies
- Chart showing the genre distribution

## Tech stack

| Layer | Choice |
|---|---|
| Interface | HTML, CSS and Bootstrap 5.3 |
| Logic | JavaScript, no framework |
| Chart | Chart.js |
| Simulated back end | JSON Server |

## Getting started

```bash
git clone https://github.com/maria-brito15/catalogo-filmes.git
cd catalogo-filmes
```

```bash
npm install
npm start
```

The site runs at `http://localhost:3000`. You need an account: create your own or use one of these, which exist only for local testing:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@abc.com` | `123` |
| Regular user | `user@abc.com` | `123` |

The panel at `/dashboard.html` only opens for the administrator.

## Project structure

```
db/db.json            # movies and users
public/
├── *.html            # site pages
└── assets/
    ├── css/
    ├── images/
    └── scripts/      # one file per page or function
```

## Screens

**Home page**

![Home page](public/assets/images/prints/inicial/entrada.png)

**Search results**

![Search results](public/assets/images/prints/exemplo_pesquisa.png)

**Movie details**

![Movie details](public/assets/images/prints/detalhes.png)

**Categories**

![Categories](public/assets/images/prints/categorias/populares.png)

**Genre filter**

![Genre filter](public/assets/images/prints/genero_pesquisa/depois.png)

**Favorites**

![Favorites](public/assets/images/prints/favoritos.png)

**Profile**

![Profile](public/assets/images/prints/perfil.png)

**Admin panel**

![Admin panel](public/assets/images/prints/dashboard.png)

---

Developed by [Maria Brito](https://mariabdev.netlify.app/)
