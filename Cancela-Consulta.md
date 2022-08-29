|           | Caso de Uso| | |
|:-----------|--------------------------| --------------------------|  --------------------------|
|Identificação | UC_07|
|Função| Cancelar |
|Atores | Paciente, Profissional |
|Pré-condições| Ser cadastrado no sistema e ter uma consulta agendada|
|Pós-condições| n/a|
|Fluxo Principal|<strong>Atores: Paciente/Profissional </strong> <br> 1. Um dos atores veem suas consultar marcadas <br> 2. O paciente ou o profissional escolhem uma consulta marcada para fazer o cancelamento<br> 5. O cancelador vê os detalhes da consulta e confirma o cancelamento <br> 10. O Responsavel por cancelar a consulta é notificado sobre o cancelamento.| <strong> Sistema </strong> <br> 2. O sistema lista as opções de pagamento. <br> 4. Solicita o preenchimento das informações de pagamento. <br>   9. Processa o status do pagamento e notifica o paciente.| <strong>  Ator: Sistema de pagamento de externo</strong> <br> 6. Recebe e analisa os dados de pagamento . <br> 7. Efetua o pagamento <br> 8.Envia uma resposta ao sistema. |
|Fluxão Alternativo |3.1 O paciente redefine o meio de pagamento <br> 3.2 O paciente seleciona como forma de pagamento o saldo existente da conta.|
|Fluxo de Exceção| 4.1 As informações preenchidas são inválidas. <br> 7.1 Recusa o pagamento.<br> 10.1 O paciente é notificado que o pagamento não foi aprovado.| | | |
|Inclusão|n/a|
|Extensão| n/a|