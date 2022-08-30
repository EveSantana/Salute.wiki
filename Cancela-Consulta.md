|           | Caso de Uso| | |
|:-----------|--------------------------| --------------------------|  --------------------------|
|Identificação | UC_07|
|Função| Cancelar consulta agendada |
|Atores | Paciente, Profissional |
|Pré-condições| Paciente/Profissional logado no sistema e ter uma consulta agendada|
|Pós-condições| Atores serão notificados sobre cancelamento|
|Fluxo Principal|<strong>Atores: Paciente/Profissional </strong> <br> 1. Um dos atores vê sua consultas marcadas <br> 2. O paciente ou o profissional escolhem uma cnto<br> 5. O cancelador vê os detalhes da consulta e confirma o cancelamento <br> 10. O Responsavel por cancelar a consulta é notificado sobre o cancelamento.| <strong> Sistema </strong> <br> 2. O sistema lista as opções de pagamento. <br> 4. Solicita o preenchimento das informações de pagamento. <br>   9. Processa o status do pagamento e notifica o paciente.| <strong>  Ator: Sistema de pagamento de externo</strong> <br> 6. Recebe e analisa os dados de pagamento . <br> 7. Efetua o pagamento <br> 8.Envia uma resposta ao sistema. |
|Fluxão Alternativo |5.1 O usuario cancela o cancelamento da consulta <br> 5.2 A pessoa e informada do cancelamento do cancelamento da consulta.|
|Fluxo de Exceção| 4.1 As informações preenchidas são inválidas. <br> 7.1 Recusa o pagamento.<br> 10.1 O paciente é notificado que o pagamento não foi aprovado.| | | |
|Inclusão|UC_01 - Login|
|Extensão| n/a|