Nossa macro-arquitetura é subdividida em dois grande projetos: uma API que faz todo o controle de lógica de negócio e banco de dados, e uma camada de apresentação para disponibilizar os serviços ao usuário final. Essas duas camadas são totalmente independentes. Esse isolamento foi decidido por conta de uma característica exigida na disciplina de Comércio Eletrônico: o serviço deve ser independente e de fácil utilização por terceiros.

## API
A arquitetura da nossa API foi montada à partir do princípio da modularidade: cada camada é responsável por um tipo de atividade e pode ser facilmente desacoplada das camadas restante. As seções à seguir detalham as responsabilidades de cada camada.  

![Arquitetura API](https://i.imgur.com/LXt2es6.png)

### Camada de Interface com o usuário (TopGearApi)
Nesta camada são disponibilizadas ao usuário final as funções disponíveis na API. Ela foi implementada com a arquitetura MVC, onde temos três camadas:
* Visão: representa a parte visivel ao usuário. No nosso caso, temos as telas de documentação da API
* Modelo: representa os modelos de requisições com as quais a API trabalha.
* Controle: essa camada é a que faz validações iniciais com base nos modelos e, caso esteja tudo OK, direciona o processamento para a camada de lógica de negócio.  
### Camada de Lógica de Negócio (TopGearApi.DataAcess)  
Essa camada fica entre a camada de Interface e a camada de dados. Ela é responsável pela lógica de negócio e faz todo o processamento dos dados oriundos da camada de dados.  
### Camada de Modelos (TopGearApi.Domain)
Nesta camada ficam todos os Modelos utilizados pelas outras camadas. É utilizada por todas as outras camadas, mas só é fortemente trabalhada na camada de Lógica de Negócio já que as outras camadas trabalham principalmente na transmissão de dados.  
### Camada de Dados (TopGearApi.Data)
Nesta camada é definida a arquitetura do banco de dados. As estruturas são definidas á partir da camada de Modelos de forma automática, e por isso mudanças nesta não afetam a camada de Dados.  
### Camada de Testes (TopGearApi.Test)
Esta camada é responsável por garantir que todas as outras camadas estão funcionando individualmente e em conjunto.  

## Website (Camada de Apresentação)
A arquitetura do nosso Website foi dividida partir do princípio da modularidade: cada camada é responsável por um tipo de atividade e pode ser facilmente desacoplada das camadas restantes, a principal motivação é que a camada da Visão seja desacoplada da camada que consome os dados da API. As seções a seguir detalham as responsabilidades de cada camada. 

![Arquitetura Website](https://i.imgur.com/J9Uzcot.png)

### Camada de Interface com o usuário (TopGearWebSite)
Nesta camada são disponibilizadas ao usuário final as funções disponíveis no WebSite. Ela foi implementada com a arquitetura MVC, onde temos três camadas:
* Visão: representa a parte visível ao usuário. No nosso caso, temos as telas de exibição do WebSite.
* Modelo: representa os modelos da Visão, onde esta foi mapeada.
* Controle: essa camada é a que faz o processamento dos dados da visão e interage com a camada de acesso a API, também é responsável por fazer o redirecionamento das telas.
### Camada de Acesso a API (TopGearWebSite.Api)
Esta camada é responsável por consumir os dados da API, disponibilizando todos os métodos que a API possui, aqui também estão os modelos de domínio que são espelhadas na camada TopGearApi.Domain.
### Camada de Testes (TopGearWebSite.Teste)
Esta camada é responsável por garantir que todas as outras camadas estão funcionando individualmente e em conjunto.

## Plataforma de Implementação  
A plataforma de implementação escolhida foi o .NET, por duas razões:
* Familiaridade: os dois membros do grupo já trabalham com essa plataforma no dia-a-dia e estão familiarizados com as especificidades desta
* Disponibilidade de ajuda e ferramentas: os dois membros do grupo já conhecem um leque de ferramentas para lidar com essa tecnologia específica, e há uma comunidade formada na internet para dar suporte a eventuais dificuldades encontradas  

Assim, foram escolhidas as seguintes ferramentas à partir da escolha da plataforma de implementação: 
* C#: é a linguagem de programação mais atual disponível na plataforma .NET
* VisualStudio: é a melhor ferramenta de desenvolvimento para a plataforma .NET, construída especificamente para esta
* Azure: é desenvolvido pela mesma empresa que criou a plataforma .NET (Microsoft), e por conta disso é o ambiente onde há uma grande facilidade de utilização quando se trata desta plataforma
* EntityFramework: uma ferramenta de ORM para a plataforma .NET, também criada pela Microsoft

## Projeto de Persistência de Banco de Dados

O projeto de persistência de dados foi feito completamente utilizando a abordagem CodeFirst e a ferramenta EntityFramework. Dessa forma, o modelo de persistência é gerado automaticamente à partir das classes de domínio criadas no modelo de dados. Segue abaixo a estrutura do banco:  

![Modelo Banco](https://i.imgur.com/419YBBg.png)  