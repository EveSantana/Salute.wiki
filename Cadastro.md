|           | Caso de Uso| | |
|:-----------|--------------------------| --------------------------|  --------------------------|
|Identificação | UC_02|
|Função| Cadastrar dados dos atores ao sistema|
|Atores | Paciente, Profissional, Moderador|
|Pré-condições| Não ser cadastrado no sistema|
|Pós-condições| Informações de cadastro são salvas no banco de dados|
|Fluxo Principal|<strong>Ator: Paciente/Profissional </strong> <br> 1. Paciente/Profissional solicita formulário de cadastro <br> 3. Paciente/Profissional entra com seus dados e documentos comprobatórios <br> 7. Paciente/Profissional recebe a notificação e acessa o aplicativo| <strong> Sistema </strong> <br> 2. O sistema disponibiliza o formulário para a entrada dos dados <br> 4. Verifica a formatação e envia os dados/documentos para um moderador. <br> 6. Sistema notifica que o profissional foi aprovado. | <strong> Ator: Moderador </strong> <br> 5. Moderador analisa os documentos e envia uma resposta. |
|Fluxo de Exceção| 4.1- Sistema detecta dados inválidos. <br> 4.1.1 - Paciente/Profissional é notificado que inseriu dados inválidos e refaz o cadastro. <br> 5.1 Moderador não aprova o cadastro do profissional por alguma irregularidade jurídica. <br>5.1.1 Paciente/Profissional é notificado que não pôde ter o cadastro finalizado.| | | |
|Inclusão|n/a|
|Extensão| UC_06 Clube de Membros|

