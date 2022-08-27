|           | Caso de Uso|
|:-----------|--------------------------|
|Identificação | UC_01|
|Função| Cadastrar profissional da saúde no sistema|
|Atores | Profissional, Moderador|
|Pré-condições| Página de cadastro é exibida|
|Pós-condições| Informações de cadastro são salvas no banco de dados|
|Fluxo Principal|1. Profissional clica na opção Cadastrar no menu<br>2. Profissional informa os dados de cadastro no formulário e clica no botão confirmar<br>3. Moderador recebe os dados de cadastro e aprova o Profissional no sistema<br>4. Profissional recebe notificação que o acesso ao sistema foi liberado
|Fluxo Alternativo|3.1 Moderador não aprova o cadastro por dados inválidos<br>4.1 Profissional recebe notificação de acesso negado devido aos dados inválidos
|Inclusão|n/a|
|Extensão| UC_0X Clube de Membros|