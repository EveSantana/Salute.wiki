|           | Caso de Uso| | 
|:-----------|--------------------------| --------------------------|  
|Identificação | UC_07|
|Função| Cancelar consulta agendada |
|Atores | Paciente, Profissional |
|Pré-condições| Paciente/Profissional logado no sistema e ter uma consulta agendada|
|Pós-condições| Atores serão notificados sobre cancelamento|
|Fluxo Principal|<strong>Atores: Paciente/Profissional </strong> <br> 1. Paciente/Profissional vê sua consultas marcadas <br> 3. Paciente/Profissional escolhem uma consulta<br> 5. O cancelador vê os detalhes da consulta e confirma o cancelamento <br> | <strong> Sistema </strong> <br> 2. O sistema lista as consultas agendadas. <br> 4. O sistema mostra as consulta selecionada. <br>   6. Sistema envia notificação para o paciente e profissional sobre o cancelamento.
|Fluxão Alternativo |5.1 Caso o Paciente/Profissional clica no botão desfazer cancelamento. <br> |
|Inclusão|UC_01 - Login|
|Extensão|n/a|