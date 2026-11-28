# 04 | Modelagem estrutural - Classes

Substitua as classes, tipos, atributos e multiplicidades pelo modelo do seu domínio. Não mantenha entidades que não possuem função no sistema.

```mermaid
classDiagram
    class Pet {
        +int id
        +String nome
        +String especie
        +String porte
        +String tutorNome
    }

    class Agendamento {
        +int id
        +Date data
        +Time horario
        +String status
    }

    class Servico {
        +int id
        +String nome
        +int duracaoMinutos
    }

    Pet "1" --> "0..*" Agendamento : solicita
    Servico "1" --> "0..*" Agendamento : classifica
```

| Classe | Responsabilidade | RF atendidos |
|---|---|---|
| [Pet] | [Armazenar os dados de identificação do animal (nome, espécie, porte) e do seu tutor responsável para vinculação nos atendimentos.] | [RF01, RF03] |
| [Agendamento] | [Registrar a solicitação de atendimento com data, horário e status (Pendente, Confirmado, Cancelado), garantindo o controle da agenda sem conflitos.] | [RF02, RF03, RF04] |
| [Servico] | [Definir e categorizar os tipos de atendimento oferecidos pelo pet shop e sua duração padrão.] | [RF02, RF03] |

**Explique as multiplicidades:** [Pet (1) para Agendamento (0..*): Um pet cadastrado pode ter zero ou vários agendamentos ao longo do tempo; porém, cada agendamento registrado pertence obrigatoriamente a um único pet.

Servico (1) para Agendamento (0..*): Um serviço do catálogo (como Banho ou Tosa) pode estar associado a zero ou vários agendamentos na agenda; cada agendamento refere-se a um serviço específico selecionado na solicitação.].

Próximo: [05 - Arquitetura](05-arquitetura.md).
