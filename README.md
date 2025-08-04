## Project proposal
Create an API REST to control Anime registration with Spring Boot, hexagonal architecture and Swagger Documentation.


## Technologies
- Java 17
- Spring Boot
- Maven
- H2 Data Base
- Swagger
- JPA + Hibernate

## Hexagonal Architecture
```text
          [ Interface Usuário / API REST / CLI ]
                          |
              +---------------------------+
              |  Adaptador de Entrada     | <- Ex: REST Controller
              +---------------------------+
                          |
               +------------------------+
               | Porta de Entrada       | <- Interface
               | (Casos de Uso)         |
               +------------------------+
                          |
               +------------------------+
               | Core da Aplicação      |
               |  - Implementação dos   |
               |    Casos de Uso        |
               |  - Orquestra o Domínio |
               +------------------------+
                          |
               +------------------------+
               | Porta de Saída         | <- Interface
               | (Ex: Repositório, MQ)  |
               +------------------------+
                          |
              +---------------------------+
              |  Adaptador de Saída       | <- Ex: JPA, REST client, Kafka
              +---------------------------+
                          |
             [ Banco / API Externa / MQ / Filesystem ]

```