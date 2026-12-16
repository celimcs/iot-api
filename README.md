# iot-api

API em Java com Spring Boot e MySQL para gerenciamento de dispositivos IoT.

## Tecnologias

Java, Spring Boot, Spring Data JPA, MySQL, Maven.

## Como rodar

1. Tenha o MySQL rodando localmente na porta 3307, banco `minha_api_db`.
2. Defina a variável de ambiente `DB_PASSWORD` com a senha do seu MySQL
   (opcionalmente `DB_USERNAME`, padrão `root`).
3. Rode:

```bash
./mvnw spring-boot:run
```

Veja `ESTUDO.md` para o material de estudo do projeto.
