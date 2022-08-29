|           | Caso de Uso|
|:-----------|--------------------------|
|Identificação | UC_01|
|Função| Autenticar login no sistema|
|Atores | Paciente, Profissional|
|Pré-condições| Acesso às páginas Agenda Consulta, Pagamento, Visualiza Consulta Marcada, Cancela Consulta, Clube de Membros|
|Pós-condições| Usuário autenticado ao informar dados de login corretos, caso contrário o sistema solicita as informações de login novamente|
|Fluxo Principal|1. Usuário solicita acesso à uma das páginas que só pode ser acessada pós atenticação<br>2. Usuário informa dados de login<br>3. Sistema faz a validação<br>4. Sistema exibe página solicitada pelo usuário|
|Fluxo Alternativo|2.1 Usuário informa dados de login incorretos<br>2.2 Sistema solicita dados de login novamente|
|Inclusão|n/a|
|Extensão|n/a|

