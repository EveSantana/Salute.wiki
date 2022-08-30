|           | Caso de Uso| |
|:-----------|--------------------------| --------------------------|
|Identificação | UC_06|
|Função| Adesão Salute +|
|Atores | Paciente|
|Pré-condições| Login feito com sucesso|
|Pós-condições| Informações de agendamento são salvas no banco de dados|
|Fluxo Principal| <strong> Ator </strong> <br> 1. Paciente solicita adesão salute +. <br> 3. Paciente escolhe uma opção. <br>| <strong> Sistema </strong> <br> 2. Sistema retorna as opções disponíveis. <br> 4. Processa pedido <br>5. Encaminha para pagamento. <br>6. Credita o saldo na conta do paciente. | 
|Fluxo Alternativo|1.1 O desiste de fazer a adesão. <br>||
|Fluxo de Exceção|5.1 O sistema notifica que o pagamento não foi realizado. <br>||
|Inclusão|UC_01 - Login, UC_05 - Pagamento|
|Extensão|n/a|