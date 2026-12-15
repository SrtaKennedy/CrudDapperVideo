# CRUD com Dapper — Web API .NET 8 e SQL Server

API REST de cadastro de usuários construída para estudar acesso a dados com **Dapper** (micro-ORM), sem Entity Framework: as consultas SQL são escritas manualmente e mapeadas para objetos C#.

> 🚧 **Projeto em evolução** — os endpoints de consulta, criação e edição já funcionam; a exclusão/inativação de usuário é o próximo passo.

## 🛠️ Tecnologias

- **C# / .NET 8** — ASP.NET Core Web API
- **Dapper** — consultas SQL parametrizadas
- **SQL Server** — banco de dados
- **AutoMapper** — conversão entre entidades e DTOs
- **Swagger (Swashbuckle)** — documentação e teste dos endpoints

## ✨ O que já funciona

- Listar todos os usuários
- Buscar usuário por ID
- Criar novo usuário
- Editar usuário existente
- Respostas padronizadas com `ResponseModel` (status, mensagem e dados)
- DTOs separados para criar, editar e listar (a senha nunca é exposta nas consultas)

## 📡 Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/Usuario` | Lista todos os usuários |
| GET | `/api/Usuario/{id}` | Busca um usuário pelo ID |
| POST | `/api/Usuario` | Cria um novo usuário |
| PUT | `/api/Usuario` | Edita um usuário existente |

## 📂 Estrutura do projeto

```
CrudDapperVideo/
├── Controllers/   # UsuarioController — endpoints da API
├── Services/      # IUsuarioInterface + UsuarioService — regras e consultas Dapper
├── Dto/           # UsuarioCriarDto, UsuarioEditarDto, UsuarioListarDto
├── Models/        # Usuario e ResponseModel
└── Profiles/      # ProfileAutoMapper — mapeamentos do AutoMapper
```

## 🚀 Como executar

Pré-requisitos: [.NET 8 SDK](https://dotnet.microsoft.com/download) e SQL Server (local ou Express).

1. Clone o repositório:

```bash
git clone https://github.com/SrtaKennedy/CrudDapperVideo.git
```

2. Crie o banco e a tabela `Usuarios` no SQL Server.
3. Ajuste a connection string `DefaultConnection` no `appsettings.json` para o seu servidor.
4. Execute a API:

```bash
cd CrudDapperVideo
dotnet run
```

5. Abra o Swagger no navegador (endereço exibido no terminal, ex.: `https://localhost:xxxx/swagger`) para testar os endpoints.

## 🔜 Próximos passos

- [ ] Endpoint de exclusão/inativação de usuário
- [ ] Validações de entrada (e-mail, CPF)
- [ ] Script SQL de criação do banco incluído no repositório

## 👩‍💻 Autora

**Ruth Ellen** — [GitHub](https://github.com/SrtaKennedy) · [LinkedIn](https://www.linkedin.com/in/ruth-ellen-jesus/)