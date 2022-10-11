## Operação Completa
... <br><br>

## Agenda Consulta
![](https://github.com/EveSantana/Salute/blob/main/img/Diagrama%20de%20Atividade%20de%20Agenda%20Consulta.drawio.png?raw=true)

<br><br>

## Pagamento
(fazer crescimento na vertical para melhorar a visualizacao)<br><br>
![image](https://user-images.githubusercontent.com/101369072/195212651-44302205-f7e9-4582-8eab-a822eb3636f1.png)
-----------------
<br>
exemplo de fluxo (agenda consulta):<br>
estado inicial -> cliente loga no app -> <br>
-> buscar por especialidade -> seleciona especialidade -> <br>
-> seleciona data e horario disponiveis -> seleciona pagamento -> <br>
-> se pagamento efetuado -> atualiza agenda(paciente, profissional) -> envia notificacao de agendamento (paciente, profissional) -> finaliza pedido -> fim <br>
-> senao pagamento rejeitado -> envia notificacao ao paciente -> fim <br>
