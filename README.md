<p align="right"><b>English</b> · <a href="README.pt-BR.md">Português</a></p>

# Database System · Book Catalog and User Registration

Database course project · Data Science & AI · PUC-SP (Jan–Jun 2026).

A relational database system to organize, store and retrieve information for a **community of readers**. It keeps a user registry with full addresses and a book catalog with authors, genres, publishers, languages, ratings and each user's reading status.

## Live demo

👉 **[Open the catalog preview](https://joaocoelho77.github.io/sgbd-catalogo-livros/)**: browse books and register readers, running in the browser with a sample of the data.

## Entity-relationship model

![Entity-relationship diagram](imagens/sgbd-der.png)

| Group | Tables |
|---|---|
| Catalog | `livro`, `autor`, `livro_autor`, `genero`, `livro_genero`, `editora`, `idioma` |
| Users | `usuario`, `cidade`, `estado` |
| Interaction | `avaliacao`, `status_leitura` |
| View | `vw_livro_estatisticas` (average rating, total ratings and readers, number reading, read and want to read) |

## Structure

```
sql/       creation, seed and query scripts
docs/      full documentation (PDF)
imagens/   README images
index.html web preview published on GitHub Pages
```

## Tools

SQL · Data modeling · Data entry

## Team

João Pedro Coelho, Kaique Munhoz, Théo Seraphim and Yuri Nicolav · Professor: Renan Trevisoli Doria
