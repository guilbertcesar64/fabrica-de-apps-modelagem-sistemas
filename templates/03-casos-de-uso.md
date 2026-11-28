# 03 | Modelagem funcional - Casos de uso

Mermaid não possui uma notação UML nativa de casos de uso; o flowchart abaixo representa atores, associações e limite do sistema em formato didático. Edite os rótulos e associações conforme os RF. Não confunda associação ator/caso de uso com sequência de telas.

```mermaid
flowchart LR
    A["Cliente"]
    B["Atendente 01"]
    subgraph S["PetCare"]
        UC01(["UC01 - Cadastrar pet"])
        UC02(["UC02 - Solicitar agendamento"])
        UC03(["UC03 - Consultar agenda diária"])
        UC04(["UC04 - Gerenciar status do agendamento"])
    end
    Ator1 --- UC01
    Ator1 --- UC02
    Ator2 --- UC03
    Ator2 --- UC04
    
```

| Caso de uso | Ator(es) | RF | Resultado |
|---|---|---|---|
| UC01 | [Cliente] | RF01 | [Pet registrado e vinculado ao tutor, ficando disponível para seleção nos agendamentos.] |
| UC02 | [Cliente] | RF02 | [Solicitação de agendamento criada com status Pendente para a data, horário e serviço escolhidos.] |
| UC03 | [Atendente 01] | RF03 | [Agenda diária exibida em ordem cronológica com dados do tutor, pet, serviço e status de cada horário.] |
| UC04 | [Atendente 01] | RF04 | [Solicitação confirmada (bloqueando o horário), reagendada ou cancelada (liberando o horário).] |

## Detalhamento do caso principal

- **Caso de uso:** UC[02]
- **Pré-condição:** [O cliente possui pelo menos um pet cadastrado no sistema (UC01 / RF01) e existem horários livres disponíveis na data desejada.]
- **Fluxo principal:** 1. [O Cliente acessa a tela de novo agendamento, seleciona o pet cadastrado e escolhe o serviço desejado] 2. [O sistema exibe os horários livres para a data selecionada, e o Cliente escolhe um horário disponível e confirma a solicitação.] 3. [O sistema valida a disponibilidade, registra o agendamento com o status Pendente e exibe o comprovante/resumo na lista de agendamentos do cliente.]
- **Fluxo alternativo:** [Caso outro cliente finalize a solicitação para o mesmo dia e horário instantes antes (conflito de horário), o sistema bloqueia a gravação, exibe a mensagem "Horário indisponível, selecione outro horário livre" e atualiza a grade de horários disponíveis.]
- **Pós-condição:** [O agendamento fica registrado na base de dados com status Pendente, reservando temporariamente o horário (RN01) e ficando visível na agenda diária do Atendente 01 (UC03) para confirmação (UC04).]

Próximo: [04 - Classes](04-classes.md).
