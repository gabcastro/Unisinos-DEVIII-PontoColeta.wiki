# Configuração e execução em ambiente local

Como o projeto foi criado em .NET Core, a necessidade de uso do Visual Studio não é obrigatória. Tendo o VSCode já basta para realizar os passos seguintes.

Para poder executar a aplicação será necessário primeiro criar as entidade no banco de dados. Para isso, basta executar os seguintes comandos:

`dotnet ef migrations add attemptAzure1`

`dotnet ef database update`

Após isso, as entidades já estaram prontas no banco, bastando dar um `F5` para debug ou `dotnet run`. A aplicação irá subir no localhost, sendo possível abrir no navegador ou Postman.

