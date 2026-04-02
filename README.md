# 🛒 Minha Lojinha API - Minicurso C# (Aula 1)

![.NET Core](https://img.shields.io/badge/.NET%208-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=Swagger&logoColor=black)

> Repositório oficial do minicurso "Introdução ao Backend Profissional". Este projeto é o gabarito prático da nossa primeira aula prática, onde construímos o motor de um sistema de e-commerce do zero.

---

## Sobre o Projeto

A **Minha Lojinha API** é uma aplicação Back-end desenvolvida com o ecossistema .NET 8. O objetivo desta primeira versão é demonstrar os fundamentos da web: comunicação HTTP, estrutura de *Controllers* e persistência de dados em um banco de dados local.

Na versão atual (Aula 1), a API possui endpoints para o gerenciamento de catálogo, permitindo cadastrar e listar produtos através de uma interface visual interativa (Swagger).

## Funcionalidades (Aula 1)

- [x] Criação da infraestrutura da Web API.
- [x] Configuração do banco de dados relacional (SQLite) via Entity Framework Core.
- [x] Geração automática do banco de dados na inicialização (`EnsureCreated`).
- [x] Endpoint para **Cadastro de Produtos** (POST).
- [x] Endpoint para **Listagem de Produtos** (GET).

---

## Como rodar o projeto na sua máquina

Siga o passo a passo abaixo para clonar e testar a API no seu computador.

### Pré-requisitos
* [SDK do .NET 8.0](https://dotnet.microsoft.com/pt-br/download/dotnet/8.0) instalado.
* [Visual Studio Code](https://code.visualstudio.com/) com a extensão **C#** instalada.
* [Git](https://git-scm.com/) instalado.

### Passo a Passo

1. **Clone o repositório**
Abra o seu terminal e digite:
```bash
git clone https://github.com/joseHenrique346/MinhaLojinhaAPI-Primeira-Aula.git
