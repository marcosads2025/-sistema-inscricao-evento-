# Sistema de Inscrição de Evento

Aplicação web para inscrição em eventos, desenvolvida com Java e Spring Boot. O usuário preenche um formulário com nome, e-mail e telefone, e a inscrição é salva em um banco de dados PostgreSQL.

## O que o projeto faz

- Exibe uma landing page com formulário de inscrição (`GET /`).
- Recebe e salva a inscrição no banco de dados (`POST /salvar`).
- Exibe uma mensagem de confirmação após o envio.

## Stack

- **Java 17**
- **Spring Boot 3.2.2**
- **Spring Web (MVC)** — páginas renderizadas no servidor
- **Thymeleaf** — motor de templates das páginas HTML
- **Spring Data JPA / Hibernate** — persistência
- **Bean Validation** — validação dos dados do formulário
- **Lombok**
- **PostgreSQL** — banco de dados configurado em `application.properties`
- **H2** — dependência presente no `pom.xml` (o banco em uso é o PostgreSQL)
- **Maven**

## Pré-requisitos

- JDK 17 ou superior
- Maven 3.9+ (ou use o wrapper `./mvnw`)
- PostgreSQL em execução na porta **5433**, com o banco `meu_evento_db` criado

## Como rodar

### Opção 1 — localmente

1. Suba o PostgreSQL (porta 5433) e crie o banco `meu_evento_db`.
2. Ajuste as credenciais em `src/main/resources/application.properties` (`spring.datasource.username` e `spring.datasource.password`).
3. Na raiz do projeto, execute:

```bash
./mvnw spring-boot:run
```

4. Acesse [http://localhost:8080](http://localhost:8080).

### Opção 2 — com Docker Compose

Sobe a aplicação e o PostgreSQL juntos. O Compose define as credenciais do banco (`postgres`/`postgres`) e aponta a aplicação para o serviço `db`, sobrescrevendo a URL do `application.properties`:

```bash
docker compose up --build
```

Acesse [http://localhost:8080](http://localhost:8080). Para parar e remover os containers:

```bash
docker compose down
```

## Rotas

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| `GET` | `/` | Exibe o formulário de inscrição (`templates/index.html`) |
| `POST` | `/salvar` | Salva a inscrição (nome, e-mail e telefone) e exibe a confirmação |

Não é uma API REST: as rotas retornam páginas HTML renderizadas com Thymeleaf.

## Testes

O projeto possui apenas o teste padrão gerado pelo Spring Initializr, que verifica se o contexto da aplicação sobe:

- `MeuAppeventoApplicationTests` (`src/test/java/meuAppevento/`) — `contextLoads()`

Para rodar:

```bash
./mvnw test
```

> Observação: o teste de contexto usa o banco configurado em `application.properties` (PostgreSQL em `localhost:5433`). Ele só passa com o PostgreSQL disponível. O workflow de CI (`.github/workflows/ci.yml`) sobe um serviço PostgreSQL para isso.

## Estrutura do projeto

```
src
├── main
│   ├── java/com/meuAppevento
│   │   ├── MeuAppeventoApplication.java   # Classe principal
│   │   ├── controller/InscricaoController.java
│   │   ├── service/InscricaoService.java
│   │   ├── repository/InscricaoRepository.java
│   │   ├── model/Evento.java, Inscricao.java
│   │   └── dto/InscricaoDTO.java
│   └── resources
│       ├── application.properties
│       ├── templates/index.html
│       └── static/css/
└── test
    └── java/meuAppevento/MeuAppeventoApplicationTests.java
```

## Observações

- O projeto segue uma arquitetura em camadas (Controller, Service, Repository e Model).
- Projeto desenvolvido com fins de estudo, para praticar desenvolvimento backend com Spring Boot, integração com banco de dados e construção de aplicações web.
