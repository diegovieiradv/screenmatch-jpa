# ScreenMatch com Spring Data JPA

> Exercício de estudo derivado do [repositório de curso da Alura](https://github.com/alura-cursos/3355-java-screenmatch-com-jpa), preservando a relação de fork e a autoria original.

API REST de estudo para consultar um catálogo de séries e episódios armazenado em PostgreSQL. Evolui o [ScreenMatch no terminal](https://github.com/diegovieiradv/screenmatch-terminal) com persistência e rotas de leitura para a [interface web](https://github.com/diegovieiradv/screenmatch-web).

## O que está disponível

| Rota GET | Retorno |
| --- | --- |
| `/series` | Séries cadastradas |
| `/series/top5` | Cinco séries com as maiores avaliações |
| `/series/lancamentos` | Séries com episódios mais recentes, segundo a consulta ao banco |
| `/series/categoria/{nomeGenero}` | Séries de um gênero reconhecido pelo catálogo |
| `/series/{id}` | Dados de uma série |
| `/series/{id}/temporadas/todas` | Episódios agrupáveis por temporada |
| `/series/{id}/temporadas/{numero}` | Episódios de uma temporada |
| `/series/{id}/temporadas/top` | Episódios mais bem avaliados da série |

O [controller](src/main/java/br/com/alura/screenmatch/controller/SerieController.java) direciona as consultas ao serviço e ao repositório JPA; os dados são retornados por DTOs. A rotina de terminal contém o fluxo original de importação da OMDb, mas não é ativada na aplicação web padrão. A API não tem rotas de cadastro; um banco novo não vem com catálogo de exemplo. A sinopse usada é a recebida da origem; as rotas não fazem tradução automática.

## Tecnologias e execução

Java 17, Spring Boot 3.1.1, Spring Web, Spring Data JPA/Hibernate, PostgreSQL e Maven Wrapper.

1. Crie um banco PostgreSQL dedicado ao estudo.
2. Configure `DB_URL` (URL JDBC), `DB_USER` e `DB_PASS` (não `DB_PASSWORD`) no ambiente local. Use credenciais próprias, sem versioná-las.
3. Rode `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`) e consulte `http://localhost:8080/series`.

O [CORS](src/main/java/br/com/alura/screenmatch/config/CorsConfiguration.java) autoriza a interface em `http://127.0.0.1:5500` na configuração atual. O fluxo precisa de um banco com registros para exibir séries; não depende de consulta à OMDb a cada requisição.
