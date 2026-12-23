# Clean Architecture em .NET

**Cadastro de produtos em ASP.NET Core MVC, usado para estudar a separação de camadas da Clean Architecture.**

![.NET 5](https://img.shields.io/badge/.NET-5.0-512BD4?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-5.0-512BD4)
![SQL Server](https://img.shields.io/badge/SQL%20Server-LocalDB-CC2927)

```mermaid
flowchart LR
    MVC[MVC] --> IoC[Infra.IoC]
    MVC --> App[Application]
    IoC --> App
    IoC --> Data[Infra.Data]
    App --> Domain[Domain]
    App -.->|a remover| Data
    Data --> Domain
```

| Projeto | Responsabilidade |
|---|---|
| `CleanArch.Domain` | Entidades e contratos dos repositórios |
| `CleanArch.Application` | Serviços, view models e mapeamentos com AutoMapper |
| `CleanArch.Infra.Data` | EF Core, migrations e repositórios |
| `CleanArch.Infra.IoC` | Registro das dependências |
| `CleanArch.MVC` | Controllers, views e login com ASP.NET Core Identity |

## Rodar

Você precisa do SDK do .NET 5, da ferramenta `dotnet-ef` e do SQL Server LocalDB (Windows).

```bash
dotnet ef database update --project CleanArch.Infra.Data --startup-project CleanArch.MVC
dotnet run --project CleanArch.MVC
```

> [!NOTE]
> `Application` ainda referencia `Infra.Data`, o que quebra a regra de dependência da Clean Architecture. Essa referência deve sair.
>
> É um projeto de estudo de 2021. O .NET 5 já saiu de suporte, então use o código como referência de organização. CQRS com MediatR ficou como próximo passo.
