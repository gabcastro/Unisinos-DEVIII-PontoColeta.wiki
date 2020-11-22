## Conteúdo nesta página

- [1. Criação do resourse group](#resource_group)
   - [1.1 Descrição](#desc_rg)
   - [1.2 Passos para a criação](#passos_rg)
- [2. Criação do SQL Database e Server](#sql_server)
   - [2.1 Descrição](#desc_sql)
   - [2.2 Passos para criação](#passos_sql)
- [3. Criação do App Service](#app_service)
   - [3.1 Descrição](#desc_app)
   - [3.2 Passos para criação](#passos_app)


***


### 1. Criação do resource group <a name = "resource_group"></a> ###

##### 1.1 Descrição <a name = "desc_rg"></a> #####

Um grupo de recursos é um contêiner que mantém os recursos relacionados a uma solução do Azure. O grupo de recursos pode incluir todos os recursos para a solução ou apenas os recursos que foram criados conforme a necessidade. É possível decidir como desejamos alocar recursos para grupos de recursos com base no que faz mais sentido para a aplicação em questão. Em geral, se adiciona recursos que compartilham o mesmo ciclo de vida no mesmo grupo de recursos, para que possa implantar, atualizar e excluí-los como um grupo facilmente.

##### 1.2 Passos para a criação <a name = "passos_rg"></a> #####

Para isso, ao acessar o portal da Azure, procure pelo serviço `Resource Groups`. A criação de um novo é simples, em suma basta selecionar a _Subscription_ e escolher um nome para o novo grupo.

** A região você deve escolher conforme for mais adequada para você.

![Resource group](https://raw.githubusercontent.com/gabcastro/Unisinos-DEVIII-PontoColeta/master/Docs/img/config.azure/Screenshot_229.png)

### 2. Criação do SQL Database e Server <a name = "sql_server"></a> ###

##### 2.1 Descrição <a name = "desc_sql"></a> #####

O Banco de Dados SQL do Azure, que faz parte da família do SQL do Azure, é o serviço de banco de dados relacional, inteligente e escalonável criado para a nuvem. Com ele teremos as informações sobre as Categorias e Coordenadas armazenadas para consulta e atualização conforme necessidade.

##### 2.2 Passos para criação <a name = "passos_sql"></a> #####

Para criar um novo banco, procure por `SQL Database` no portal. Dentre as principais configurações, na aba _Basic_ selecione o Resource Group criado anteriormente e crie um novo _Server_ dentro desse grupo de recurosos. 

![Config Server](https://raw.githubusercontent.com/gabcastro/Unisinos-DEVIII-PontoColeta/master/Docs/img/config.azure/Screenshot_230.png)

- Configure o Compute + storage conforme as necessidade (nesse caso a configuração mais básica já é suficiente)

Em _Networking_ escolha inicialmente a opção **No access** para o método de conexão.

### 3. Criação do App Service <a name = "app_service"></a> ###

##### 3.1 Descrição <a name = "desc_app"></a> #####

Com o App Service é possível criar, implantar e escalar rapidamente aplicativos Web e APIs da maneira a se desejar. É possível trabalhar com .NET, .NET Core, Node.js, Java, Python ou PHP, em contêineres ou em execução no Windows ou no Linux.

No contexto do projeto, foi utilizado .NET Core 3.1 e aplicação será vinculada através do código publicado no github. Onde, cada PR realizado atualiza a aplicação levantada no serviço criado.

##### 3.2 Passos para criação <a name = "passos_app"></a> #####

A criação aqui também segue passos parecidos com os anteriores. Em suma:
- Selecionar o resource group;
- Se será publicado o código ou um container (nesse caso o código);
- Escolher o stack de runtime;
- A região;
- Infraestrutura utilizada (para esse projeto basta deixar na básica - FREE F1)

Abaixo é mostrado as configurações importantes a serem mexidas.

![3.2.1](https://raw.githubusercontent.com/gabcastro/Unisinos-DEVIII-PontoColeta/master/Docs/img/config.azure/Screenshot_231.png)

![3.2.2](https://raw.githubusercontent.com/gabcastro/Unisinos-DEVIII-PontoColeta/master/Docs/img/config.azure/Screenshot_232.png)

![3.2.3](https://raw.githubusercontent.com/gabcastro/Unisinos-DEVIII-PontoColeta/master/Docs/img/config.azure/Screenshot_233.png)
