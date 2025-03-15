# Projeto

Execução em modo de desenvolvimento:

```shell
npm run dev
```

Crie o arquivo .evn com as variáveis de ambiente para o banco de dados:

```env
DATABASE_URL=postgresql://...
PORT=3333
```

Observação: quando executar pela primeira vez, após baixar o projeto, execute o comando:

```shell
 npm install
```

# Banco de dados

Executando o Prisma Studio no terminal e abrir no navegador, através do enedereço http://localhost:5555:

```shell
npx prisma studio
```
