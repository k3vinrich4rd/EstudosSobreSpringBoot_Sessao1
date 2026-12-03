# Estudos Spring Boot — sessão 1
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Estudos referentes a Spring boot e suas funcionalidades

## O que pratiquei aqui
- Injeção de dependência e `@Configuration` (`MyConfiguration`, `AnimalConfiguration` com `Cachorro` e `Gato`)
- Perfis de ambiente (`application-development.properties` e `application-production.properties`)
- Primeiro `@RestController` e teste de contexto

## Stack
- Java 11 · Spring Boot 2.7.3 · Spring Web · Spring Data JPA · Lombok · Maven

## Como rodar
```bash
./mvnw spring-boot:run
```
(o perfil ativo é `development`, definido em `application.properties`).

## Por onde começar a ler
- [`src/main/java/vendas/vendas/MyConfiguration.java`](src/main/java/vendas/vendas/MyConfiguration.java) — beans e configuração
- [`src/main/java/vendas/vendas/AnimalConfiguration.java`](src/main/java/vendas/vendas/AnimalConfiguration.java) — injeção entre implementações
- [`src/main/java/vendas/vendas/VendasApplication.java`](src/main/java/vendas/vendas/VendasApplication.java) — classe principal

## O que eu faria diferente hoje
- Explorar `@ConfigurationProperties` e `@Profile` com testes que provem cada perfil.
- Remover a dependência de JPA sem uso, deixando o projeto só com o que precisa.
