cliente-pet
API em Java com Spring Boot para manter as entidades Cliente e Pet. Projeto em estágio inicial — hoje o repositório tem só a estrutura base.
O que é
O objetivo é manter os domínios de negócio de cliente e pet: cadastrar clientes e seus pets, com persistência em banco de dados.
Status atual
Estrutura inicial do Spring Boot criada, na branch develop, com 1 commit.
Ainda não há entidades, repositórios nem controllers — esses são os próximos passos.
Não use este README como se o CRUD já existisse: ele descreve o que o projeto vai fazer.
Tecnologias
Java 11
Spring Boot 2.7.1 — Spring Web, Spring Data JPA e Validation
H2 Database — banco em memória, para desenvolvimento
Lombok e DevTools
Maven (com wrapper: ./mvnw)
Como rodar
./mvnw spring-boot:run
A aplicação sobe na porta padrão, 8080. Como o banco é H2 em memória, os dados são perdidos ao reiniciar.
Próximos passos
Criar as entidades Cliente e Pet, com o relacionamento entre elas.
Criar os repositórios JPA.
Criar os controllers REST com CRUD e validação.
Adicionar testes para o serviço e os endpoints.
Fazer merge da branch develop para a main quando o primeiro CRUD estiver funcionando.
