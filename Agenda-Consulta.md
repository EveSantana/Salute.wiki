|           | Caso de Uso| |
|:-----------|--------------------------| --------------------------|
|Identificação | UC_02|
|Função| Agendar consulta médica|
|Atores | Paciente|
|Pré-condições| Login feito com sucesso|
|Pós-condições| Informações de agendamento são salvas no banco de dados|
|Fluxo Principal| <strong> Ator </strong> <br> 1. Paciente solicita agendar consulta. <br> 2. Paciente define nominalmente a especialidade, preço máximo e distância. <br> 4. Paciente escolhe o profissional. <br> 6. Paciente escolhe o horário e dia disponível. <br> 8. O paciente é notificado que a consulta foi agendada| <strong> Sistema </strong> <br> 3. Sistema lista os profissionais disponíveis com a especialidade,preço e distância escolhidas. <br> 5. O sistema lista os dias e horários disponível do profissional. <br> 7. O sistema notifica que a consulta foi agendada. | 
|Fluxo Alternativo|2.1 O paciente realiza novamente a busca com novos paramêtros. <br>||
|Fluxo de Exceção|7.1 O sistema notifica que a consulta não foi agendada devido a algum erro. <br>||
|Inclusão|UC_05 - Login|
|Extensão|n/a|
