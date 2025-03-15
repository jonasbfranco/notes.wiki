# Projeto

Observação: quando executar pela primeira vez, após baixar o projeto, execute o comando:

```shell
 npm install
```

Execução em modo de desenvolvimento:

```shell
npm run dev
```

verifique o arquivo .env, se está com as variáveis de ambiente configuradas, para o banco de dados e para a porta do servidor:

```env
DATABASE_URL=postgresql://...
PORT=3333
```

# Banco de dados

Executando o Prisma Studio no terminal e abrir no navegador, através do enedereço http://localhost:5555

```shell
npx prisma studio
```
