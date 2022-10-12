# Diagrama de Componentes

## Páginas do App Salute
CLIENTE
Index -> login, cadastro
> home -> visualiza agenda/consultas, agendar consulta, menu disponivel em todas as paginas(Perfil, agendamentos, meios de pagamento, Salute+)
-> Pagina de perfil
-> agendamentos do menu (vai pra mesma pagina de visualiza agenda/consultas)

-> visualiza agenda/consultas -> consultas marcadas(se ja ocorreu, pode deixar um review) -> review, opção de cancelar consulta
--> consultas marcadas (ja ocorreu) -> review
-> agendar consulta -> agendamento, pagamento
-> adesão Salute+


PROFISSIONAL
Index -> login, cadastro
> home -> visualiza agenda/consultas, menu disponivel em todas as paginas(Perfil, agendamentos)
-> Pagina de perfil
-> agendamentos do menu (vai pra mesma pagina de visualiza agenda/consultas)

--> visualiza agenda/consultas -> pode cancelar consulta, ler review de consultas anteriores


MODERADOR
Index -> login
> home -> solicitações pendentes de documentação do profissional -> aceitar ou nao

## Componentes de logica de negocio Salute
- Classes java do diagrama de classes

## Base de dados Salute
Database:
- Cliente
- Profissional
- Moderador
- Pagamento
- Consulta
- Pedido
- Membros Salute+

<br><br><br>
esboço<br>
![diagrama-de-componentes drawio](https://user-images.githubusercontent.com/37374749/195217905-a8c1be52-2d5d-4438-9b6b-ef5565339a2b.png)

# Diagrama de Implantação
...