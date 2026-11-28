# 02 | Requisitos e regras de negócio

RF descreve o que o sistema faz. RNF indica uma qualidade ou restrição. RN é uma regra que o domínio exige. Use IDs estáveis em toda a documentação.

## Requisitos funcionais

| ID | O sistema deve... | Ator | Critério de aceitação |
|---|---|---|---|
| RF01 | Permitir o cadastro básico do pet (nome, porte e espécie) vinculado ao tutor para seleção no agendamento. | Cliente | O cliente informa os dados obrigatórios do pet, salva o registro e o pet fica imediatamente disponível para escolha na tela de agendamento. |
| RF02 | Exibir os serviços disponíveis (banho, tosa, combo) e os horários livres para a data selecionada, permitindo solicitar um agendamento. | Cliente | Ao escolher pet, serviço, data e horário livre, o sistema registra a solicitação com status "Pendente" e exibe a confirmação na lista do cliente. |
| RF03 | Exibir a agenda diária consolidada com todos os agendamentos ordenados por horário, identificando cliente, pet, serviço e status. | Atendente 1 | Ao selecionar uma data, o atendente visualiza todos os agendamentos do dia em ordem cronológica, diferenciando visualmente os status (Pendente, Confirmado, Cancelado). |
| RF04 | Permitir confirmar, reagendar ou cancelar solicitações de agendamento na agenda. | Atendente 1 | Ao confirmar uma solicitação pendente, o status muda para "Confirmado" e o horário fica bloqueado para novas solicitações; ao cancelar, o horário volta a ficar livre. |

## Requisitos não funcionais

| ID | Qualidade / restrição | Como verificar (protótipo ou produção) |
|---|---|---|
| RNF01 | Garantir interface responsiva adaptada para dispositivos móveis a partir de 360 px de largura. | Redimensionar a janela do navegador para 360 x 800 px no modo responsivo e verificar se todos os botões, formulários e cards da agenda permanecem legíveis e sem rolagem horizontal. |
| RNF02 | Responder às ações de consulta e atualização de status da agenda em tempo inferior a 2 segundos e utilizar comunicação criptografada (HTTPS) em ambiente de produção. | Medir no protótipo a atualização instantânea do estado da agenda após clique e, em produção, validar o certificado SSL/TLS ativo (https://) no navegador. |

## Regras de negócio

| ID | Regra | Exemplo de violação / resultado esperado |
|---|---|---|
| RN01 | Bloqueio de conflito de horário (Overbooking): Não pode haver mais de um agendamento ativo (Pendente ou Confirmado) para o mesmo dia e horário. | Violação: Dois clientes tentam agendar banho para terça-feira às 10h00. |
Resultado esperado: Assim que o primeiro registra a solicitação, o horário das 10h00 deixa de aparecer como disponível (ou exibe aviso de indisponibilidade), bloqueando o segundo agendamento. |

| RN02 | Restrição de gestão e cancelamento: Apenas o Atendente 01 pode confirmar ou reagendar horários; o Cliente só pode cancelar um agendamento se o status ainda estiver como Pendente. | Violação: O cliente tenta alterar o status de um horário já Confirmado diretamente pela tela do cliente.


Resultado esperado: O botão de alteração/cancelamento fica oculto ou desabilitado para agendamentos confirmados, orientando contato com o atendimento. |

Próximo: [03 - Casos de uso](03-casos-de-uso.md).
