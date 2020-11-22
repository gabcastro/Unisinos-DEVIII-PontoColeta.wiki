### 1. Criação do resourse group

Um grupo de recursos é um contêiner que mantém os recursos relacionados a uma solução do Azure. O grupo de recursos pode incluir todos os recursos para a solução ou apenas os recursos que foram criados conforme a necessidade. É possível decidir como desejamos alocar recursos para grupos de recursos com base no que faz mais sentido para a aplicação em questão. Em geral, se adiciona recursos que compartilham o mesmo ciclo de vida no mesmo grupo de recursos, para que possa implantar, atualizar e excluí-los como um grupo facilmente.

Para isso, ao acessar o portal da Azure, procure pelo serviço `Resource Groups`. A criação de um novo é simples, em suma basta selecionar a _Subscription_ e escolher um nome para o novo grupo.

** A região você deve escolher conforme for mais adequada para você.


### 2. Criação do SQL Database e Server

O Banco de Dados SQL do Azure, que faz parte da família do SQL do Azure, é o serviço de banco de dados relacional, inteligente e escalonável criado para a nuvem. 

Com ele teremos as informações sobre as Categorias e Coordenadas armazenadas para consulta e atualização conforme necessidade.

Para criar um novo banco, procure por `SQL Database` no portal. Dentre as principais configurações, na aba _Basic_ selecione o Resource Group criado anteriormente e crie um novo _Server_ dentro desse grupo de recurosos. 

- Configure o Compute + storage conforme as necessidade (nesse caso a configuração mais básica já é suficiente)

Em _Networking_ escolha inicialmente a opção No access para o método de conexão.

### 3. Criação do App Service