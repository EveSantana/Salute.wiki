|           | Caso de Uso|        |
|:-----------|--------------------------| ----------|
|Identificação | UC_04|
|Função| Visualizar a agenda de consultas marcadas|
|Atores | Paciente/Profissional| 
|Pré-condições| Login feito com sucesso| 
|Pós-condições| n/a|
|Fluxo Principal| <strong> Ator </strong> <br> 1. Paciente seleciona a opção agenda no aplicativo<br>3. Lista de consultas agendadas é exibida  | <strong> Sistema </strong> <br>2. Apresenta listagem das consultas agendadas<br>4. Apresenta as informações detalhadas.|
|Fluxo Alternativo|3.1 Não há nenhuma consulta a ser exibida <br>3.2 Paciente solicita cancelamento de consulta marcada exibida na lista
|Inclusão|UC_01 - Login|
|Extensão| UC_07 - Cancela Consulta|
