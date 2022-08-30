|           | Caso de Uso| | 
|:-----------|--------------------------| --------------------------|  
|Identificação | UC_07|
|Função| Cancelar consulta agendada |
|Atores | Paciente, Profissional |
|Pré-condições| Paciente/Profissional logado no sistema e ter uma consulta agendada|
|Pós-condições| Atores serão notificados sobre cancelamento|
|Fluxo Principal|<strong>Atores: Paciente/Profissional </strong> <br> 1. Paciente/Profissional vê sua consultas marcadas <br> 3. Paciente/Profissional escolhem uma consulta<br> 5. Paciente/Profissional visualizam os detalhes da consulta e confirma o cancelamento <br> | <strong> Sistema </strong> <br> 2. O sistema lista as consultas agendadas. <br> 4. O sistema mostra as consulta selecionada. <br>   6. Sistema envia notificação para o paciente e profissional sobre o cancelamento.
|Fluxão Alternativo |5.1  Paciente/Profissional  visualizam os detalhes da consulta. <br> 5.3   Paciente/Profissional desfazem o cancelamento da consulta | 5.2 sistema exibe pop-up para confirmação de cancelamento <br> 5.4 sistema volta para a tela de mostrar consultas |
|Inclusão|UC_01 - Login|
|Extensão|n/a|