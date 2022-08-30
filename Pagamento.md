|           | Caso de Uso| | |
|:-----------|--------------------------| --------------------------|  --------------------------|
|Identificação | UC_05|
|Função| Cadastrar profissional da saúde no sistema|
|Atores | Paciente, Sistema de pagamento de externo|
|Pré-condições| Ser cadastrado no sistema|
|Pós-condições| n/a|
|Fluxo Principal|<strong>Ator</strong> <br> 1. Paciente solicita o pagamento de um pedido <br> 3. O paciente seleciona uma das opções de pagamentos listadas<br> 5. O paciente preenche  e envia os dados <br> 10. O paciente é notificado que o pagamento foi aprovado.| <strong> Sistema </strong> <br> 2. O sistema lista as opções de pagamento. <br> 4. Solicita o preenchimento das informações de pagamento. <br>   9. Processa o status do pagamento e notifica o paciente.| <strong>  Sistema de pagamento de externo</strong> <br> 6. Recebe e analisa os dados de pagamento . <br> 7. Efetua o pagamento <br> 8.Envia uma resposta ao sistema. |
|Fluxo Principal|<strong>Ator: Paciente</strong> <br> 1. Paciente solicita o pagamento de um pedido <br> 3. O paciente seleciona uma das opções de pagamentos listadas<br> 5. O paciente preenche  e envia os dados <br> 10. O paciente é notificado que o pagamento foi aprovado.| <strong> Sistema </strong> <br> 2. O sistema lista as opções de pagamento. <br> 4. Solicita o preenchimento das informações de pagamento. <br>   9. Processa o status do pagamento e notifica o paciente.| <strong>  Ator: Sistema de pagamento de externo</strong> <br> 6. Recebe e analisa os dados de pagamento . <br> 7. Efetua o pagamento <br> 8.Envia uma resposta ao sistema. |
|Fluxão Alternativo |3.1 O paciente redefine o meio de pagamento <br> 3.2 O paciente seleciona como forma de pagamento o saldo existente da conta.|
|Fluxo de Exceção| 4.1 As informações preenchidas são inválidas. <br> 7.1 Recusa o pagamento.<br> 10.1 O paciente é notificado que o pagamento não foi aprovado.| | | |
|Inclusão|n/a|