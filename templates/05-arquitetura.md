# 05 | Arquitetura proposta

Modele a arquitetura do sistema futuro. Não confunda com a implementação temporária do Canva Code, que será uma simulação de interface.

```mermaid
flowchart LR
    Usuario["Usuário (Cliente / Atendente 01)"]
    Frontend["Front-end Web (React / Tailwind CSS)"]
    Backend["Back-end / API REST (Node.js / Express)"]
    Banco[("Banco de Dados (PostgreSQL)")]

    Usuario --> Frontend
    Frontend -->|HTTPS / JSON| Backend
    Backend -->|Consultas SQL| Banco
```

| Camada | Tecnologia proposta | Justificativa | RNF ou RF relacionados |
|---|---|---|---|
| Front-end | [React + Tailwind CSS (SPA responsiva)] | [Permite construir interfaces rápidas e adaptáveis a telas a partir de 360 px, atualizando o estado da agenda sem recarregar a página.] | [RF01, RF02, RF03, RNF01, RNF02] |
| Back-end e servidor | [Node.js com Express (API REST)] | [Centraliza as regras de negócio no servidor, validando conflitos de horário e permissões por perfil antes de gravar qualquer alteração.] | [RF02, RF04, RN01, RN02, RNF02] |
| Banco de dados | [PostgreSQL] | [Garante integridade relacional entre pets, serviços e agendamentos, com suporte a transações e restrições únicas para impedir agendamentos duplicados no mesmo horário.] | [RF01, RF02, RF03, RF04, RN01] |

- **Segurança futura:** [Comunicação obrigatória via HTTPS (SSL/TLS) em produção (RNF02), autenticação baseada em tokens (JWT) para diferenciar os perfis Cliente e Atendente 01, e autorização no back-end para impedir que clientes alterem agendamentos já confirmados (RN02).]
- **Limites do protótipo:** [No protótipo funcional (Canva Code), o sistema operará apenas em front-end com dados fictícios armazenados em memória ou localStorage, troca simulada entre os perfis Cliente e Atendente 01 sem login real, e sem integração com servidor externo, banco de dados real ou envio de mensagens.]

Próximo: [06 - Fluxo de telas](06-fluxo-de-telas.md).
