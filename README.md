# PortfolioHub

Projeto em .NET para gerenciar suas diversas carteiras de investimento, suportando Criptomoedas, Ações e Fundos Imobiliários.

Minha motivação surgiu, primeiramente, por já gostar dessa área de investimento, mas também para praticar alguns conceitos novos para mim, como:

- Domínio rico
- Value Objects
- Domain Driven Design
- CQRS
- Testes

[![CI](https://github.com/CostaDenis/portfolio-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/CostaDenis/portfolio-hub/actions/workflows/ci.yml)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![Blazor WebAssembly](https://img.shields.io/badge/Blazor-WebAssembly-512BD4?logo=blazor&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?logo=microsoftsqlserver&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

![Demonstração do PortfolioHub](docs/media/portfolio-hub.gif)

## Funcionalidades

- **Carteiras**: crie quantas quiser e acompanhe cada uma separadamente.
- **Compra e venda de ativos**, com validação de saldo (não dá para vender o que não tem).
- **Preço médio ponderado** e **resultado** por ativo, atualizados a cada operação.
- **Dividendos**: registro e total recebido por ativo e por carteira.
- **Estorno** de transações e dividendos: nada é apagado, o histórico financeiro fica completo.
- **Sincronização automática de preços**:
  - Criptomoedas pela [Binance](https://www.binance.com/) e ações/FIIs pela [brapi](https://brapi.dev/).
  - Um serviço em segundo plano atualiza os preços a cada 30 minutos.
  - Botão **"Atualizar preços"** na tela, com limite de uma sincronização manual por minuto.
  - Ações e FIIs só são buscados no horário de pregão da B3, e ativos atualizados há menos de 15 minutos são pulados, respeitando a cota gratuita da brapi.

> [!IMPORTANT]
> Para que o preço seja sincronizado, o ticker cadastrado precisa ser o **código oficial do ativo**:
>
> - **Ações e FIIs**: o código da B3, como `PETR4`, `ITUB4` ou `MXRF11`.
> - **Criptomoedas**: o símbolo usado na Binance, como `BTC`, `ETH` ou `SOL` (e não `BITCOIN`). A cotação é buscada no par em reais (`BTCBRL`), então só funcionam moedas que têm esse par na Binance.
>
> Se o ticker não for encontrado, o ativo aparece como "não encontrado" no resultado da sincronização. Nesse caso, ainda é possível atualizar o preço manualmente pelo botão **"Atualizar preço"** do ativo.

## Telas

![Tela de Ativos](docs/media/assetPage.png)

![Tela de Carteiras](docs/media/walletPage.png)

![Movimentações da Carteira](docs/media/walletTransactions.png)

## Stack

| Camada | Stack |
|---|---|
| Backend | .NET 10, ASP.NET Minimal API, Entity Framework, SQL Server |
| Frontend | Blazor WebAssembly, Tailwind CSS |
| Testes | MSTest, Testcontainers |
| Integrações | Binance API, brapi |
| Infraestrutura | Docker, Docker Compose, nginx |

## Arquitetura

O projeto segue uma arquitetura em camadas, em que as dependências apontam sempre para o domínio:

```mermaid
flowchart LR
    Web["Web<br/>(Blazor WASM)"] -->|HTTP| Api
    Api --> Application
    Api --> Infrastructure
    Application --> Domain
    Infrastructure --> Application
    Infrastructure --> DB[("SQL Server")]
    Infrastructure --> Ext["Binance / brapi"]
```

| Projeto | Responsabilidade |
|---|---|
| `PortfolioHub.Domain` | Entidades e regras de negócio (`Wallet`, `Asset`, `Transaction`, `Dividend`) e Value Objects. Não depende de nenhuma outra camada. |
| `PortfolioHub.Application` | Casos de uso em formato de comandos, queries e handlers. Define as interfaces de repositório e de provedores de preço. |
| `PortfolioHub.Infrastructure` | Implementações: Entity Framework, repositórios, migrations e os clientes HTTP da Binance e da brapi. |
| `PortfolioHub.Api` | Endpoints, tratamento global de erros, rate limit e o serviço de sincronização em segundo plano. |
| `PortfolioHub.Web` | Interface em Blazor WebAssembly que consome a API. |

## Decisões técnicas

- **Domínio rico + Value Objects**: as regras ficam dentro das entidades. Por exemplo, é a própria `Wallet` que impede vender mais do que possui e que calcula o preço médio. Tipos como `Money`, `Ticker` e `Quantity` se validam na criação, então um valor inválido nunca chega a existir.
- **CQRS com handlers explícitos, sem MediatR**: cada caso de uso é uma classe simples, fácil de ler e de testar, sem depender de uma biblioteca externa.
- **Estorno em vez de exclusão**: em dados financeiros o histórico importa. Uma operação estornada continua registrada, só deixa de contar nos cálculos.
- **Provedores de preço plugáveis**: cada provedor implementa `IMarketPriceProvider` e diz quais tipos de ativo suporta (`Supports`). Para adicionar uma nova fonte de preços, basta criar outra implementação.
- **Respeito à cota gratuita da brapi**: requisições sequenciais, busca apenas no horário de pregão, janela de 15 minutos entre atualizações e rate limit no endpoint de sincronização manual.
- **Erros no padrão ProblemDetails**: as exceções de domínio são convertidas em respostas HTTP padronizadas (400, 404, 409) em um único `IExceptionHandler`.

## Uso de IA

Usei o [Claude Code](https://claude.com/claude-code) como ferramenta de apoio durante o desenvolvimento, com papéis bem definidos:

- **Backend** (Domínio, Application, Infrastructure, API e testes): implementado por mim. A IA atuou como revisora, apontando bugs, sugerindo alternativas e explicando conceitos que eu ainda não dominava.
- **Frontend (Blazor)**: o código foi gerado pela IA a partir das minhas decisões de telas, fluxos e comportamento. Como o foco do projeto era praticar arquitetura e regras de negócio no backend, preferi delegar essa parte.
- **Docker**: montei o docker-compose e os Dockerfiles passo a passo, com a IA explicando cada conceito que eu ainda não conhecia.
- **Documentação**: a IA ajudou a escrever este README a partir de um texto base meu.

As decisões de arquitetura e de regras de negócio, e a revisão final de tudo que entrou no repositório, foram minhas.

## Testes

São mais de 260 testes, divididos por camada:

| Projeto | O que cobre |
|---|---|
| `PortfolioHub.Domain.Tests` | Entidades e Value Objects: regras de negócio e validações. |
| `PortfolioHub.Application.Tests` | Handlers, usando repositórios e provedores falsos (fakes). |
| `PortfolioHub.Infrastructure.Tests` | Repositórios contra um SQL Server real e os provedores de preço com respostas HTTP simuladas. |
| `PortfolioHub.Api.Tests` | Endpoints de ponta a ponta, com `WebApplicationFactory` e banco real. |

Os testes de integração sobem um **SQL Server real em um container** com [Testcontainers](https://testcontainers.com/), então o Docker precisa estar rodando:

```bash
dotnet test
```

## Como rodar

### Com Docker (recomendado)

Só é preciso ter o [Docker](https://www.docker.com/) instalado.

1. Clone o repositório:

   ```bash
   git clone https://github.com/CostaDenis/portfolio-hub.git
   cd portfolio-hub
   ```

2. Copie o arquivo de exemplo de variáveis de ambiente e preencha a senha do banco:

   ```bash
   cp .env.example .env
   ```

   O token da brapi é opcional. Sem ele, só PETR4 e VALE3 têm o preço sincronizado. Você pode criar um token gratuito em [brapi.dev](https://brapi.dev/).

3. Suba tudo:

   ```bash
   docker compose up --build
   ```

4. Acesse:

   | Serviço | Endereço |
   |---|---|
   | Web | http://localhost:5287 |
   | API (Swagger) | http://localhost:5146/swagger |

As migrations são aplicadas automaticamente quando a API inicia. Os dados ficam salvos em um volume do Docker; para apagar tudo e começar do zero, use `docker compose down -v`.

### Sem Docker

Pré-requisitos: [.NET 10 SDK](https://dotnet.microsoft.com/download) e um SQL Server.

1. Configure a connection string e, se quiser, o token da brapi com User Secrets:

   ```bash
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=PortfolioHub;Trusted_Connection=True;TrustServerCertificate=True" --project src/PortfolioHub.Api
   dotnet user-secrets set "Brapi:Token" "seu_token" --project src/PortfolioHub.Api
   ```

2. Crie o banco:

   ```bash
   dotnet ef database update --project src/PortfolioHub.Infrastructure --startup-project src/PortfolioHub.Api
   ```

3. Rode a API e a Web, cada uma em um terminal:

   ```bash
   dotnet run --project src/PortfolioHub.Api
   dotnet run --project src/PortfolioHub.Web
   ```