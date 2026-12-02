# Sistema PDV, Comandas & Gestão para Food Service (Vitrine)

> **Repositório de Vitrine (Showcase)** — O código-fonte completo desta aplicação permanece em repositório privado para proteção de propriedade intelectual. Você pode testar o sistema funcionando ao vivo na demonstração interativa abaixo.

- **Demo Interativa ao Vivo:** [https://prototipos.giongo.dev.br/restaurante/](https://prototipos.giongo.dev.br/restaurante/)
- **Hub do Ecossistema:** [https://giongo.dev.br](https://giongo.dev.br)

---

## Visão Geral

Sistema completo de **Ponto de Venda (PDV)**, **gestão de mesas e comandas**, **cardápio dinâmico** e **relatórios gerenciais** desenvolvido para operação ágil em estabelecimentos de food service (restaurantes, lanchonetes, hamburguerias e cafeterias), com suporte a modo **White-Label** para vitrine e execução **Full-Stack local (LAN/Wi-Fi)** sem dependência de internet.

## Principais Funcionalidades

- **Simulador White-Label ao Vivo (Modo Demonstração):**
  - Roda 100% no navegador com persistência em `localStorage` quando exibido sem API ativa.
  - Troca instantânea do nome do estabelecimento e de **6 paletas de cores** para personalização visual em tempo real.
- **PDV Ágil com 3 Modalidades (`Mesa`, `Retirada`, `Entrega`):**
  - Busca instantânea (atalho `/`), filtros por categoria e badges de quantidade por item.
  - Personalização em 1 toque (preferências gratuitas + adicionais pagos) com desmembramento automático de unidades.
  - Soma automática de itens em comandas já abertas e calculadora de troco para pagamento direto no balcão.
- **Gestão de Comandas, Cozinha & Caixa:**
  - Controle de etapa na cozinha em 1 clique (**Pendente → Preparando → Pronto**).
  - Adição/estorno de itens, desconto percentual (fidelidade) e desconto manual em `R$`.
  - Calculadora de divisão de conta por pessoa e impressão de pré-conta térmica `80mm`.
- **Cardápio Dinâmico & Relatórios:**
  - Edição rápida de preço, cadastro completo de produtos e pausa de itens sincronizada em tempo real com o PDV.
  - Relatórios com KPIs financeiros, ranking de produtos, faturamento por forma de pagamento (`PIX`, `Crédito`, `Débito`, `Dinheiro`), resumo para WhatsApp e exportação CSV.

## Arquitetura Técnica (Versão Full-Stack Privada)

O backend completo foi projetado com **Clean Architecture** e **Domain-Driven Design (DDD)** em **.NET 10 + SQLite**:

```mermaid
flowchart LR
    UI["Frontend Web (PDV / Comandas / Cardápio / Relatórios)"] -->|"REST API / JSON"| API["Restaurante.Api (Controllers, ProblemDetails, LocalNetworkOnlyMiddleware)"]
    API --> APP["Restaurante.Application (AppServices, DTOs, Mappers)"]
    APP --> DOM["Restaurante.Domain (Entidades Ricas, Regras & Invariantes)"]
    APP --> INFRA["Restaurante.Infrastructure (Repositórios, Unit of Work, SQLite)"]
    TESTS["Restaurante.UnitTests (xUnit)"] -.-> DOM
```

### Destaques de Engenharia

- **Cálculo blindado no Domínio (`Pedido` Aggregate Root):** preços oficiais, adicionais, descontos com trava anti-negativo e taxa de entrega são validados no servidor.
- **Segurança em Rede Local (`LocalNetworkOnlyMiddleware`):** restrição de acesso à rede privada (LAN/Wi-Fi) na operação presencial.
- **Tratamento Global de Erros (`GlobalExceptionHandler`):** conversão padronizada de `DomainException` em `ProblemDetails` (RFC 7807).
- **Testes Automatizados:** suíte unitária com **xUnit** validando regras e invariantes do domínio.

## Stack Utilizada

- **Backend:** C# / .NET 10, ASP.NET Core Web API, SQLite, xUnit
- **Frontend:** HTML5, CSS3, JavaScript Vanilla (ES Modules), PWA / Service Worker
- **Hospedagem da Demo:** Cloudflare (`prototipos.giongo.dev.br/restaurante/`)

## Direitos Autorais

Copyright © 2026 José Paulo Giongo — **All Rights Reserved** ([LICENSE](./LICENSE)).
