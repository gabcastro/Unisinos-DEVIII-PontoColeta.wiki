Ao criar um banco de dados, o serviço já gera automáticamente uma connection string e localizada de fácil acesso no painel principal do serviço.

![](https://raw.githubusercontent.com/gabcastro/Unisinos-DEVIII-PontoColeta/master/Docs/img/config.azure/Screenshot_239.png)


Essa conexão então deve ser adicionada nas configurações do App Services criado, para que ele identifique a necessidade de uso dela ao ler no projeto a variável criada no `appsettings.json`, e fazer a substituição da conexão local.

![](https://raw.githubusercontent.com/gabcastro/Unisinos-DEVIII-PontoColeta/master/Docs/img/config.azure/Screenshot_238.png)

