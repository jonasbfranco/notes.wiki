# Criando Container do Banco de Dados Postgres

```shell
docker run --name bd-postgres -d -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -p 5433:5432 --mount "type=volume,source=pgdata,target=/var/lib/postgresql/data" postgres
```


# Configuração do meu VSCode