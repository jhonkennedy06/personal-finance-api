# Personal Finance REST API

Team project for a college course, BSc in Computer Science, IFMG (2023). A simplified back end for personal finances.

**Stack:** Java 11, Spring Boot 2.7, Spring Data JPA, MySQL, Lombok

## Endpoints

Each resource supports `GET` (list and by id), `POST`, `PUT` and `DELETE`.

| Path | Resource |
|---|---|
| `/categoria` | Spending categories |
| `/meta-categoria` | Spending limits per category |
| `/fatura` | Invoices, with installments |
| `/transacao` | Transactions linked to an invoice |

## Run

Requires Java 11, Maven and a local MySQL server. Set your local database user in `src/main/resources/application.properties`, then:

```
mvn spring-boot:run
```

Sample requests are in `postman/sistemaFinanceiro_collections.json`.
