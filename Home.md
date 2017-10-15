# TopGear - Aluguel de Veículos
[![Build status](https://ci.appveyor.com/api/projects/status/7fmtvv4c64t0fngl/branch/master?svg=true&passingText=master%20-%20OK&failingText=master%20-%20FAIL)](https://ci.appveyor.com/project/cayodonatti/topgearapi)
[![Quality Gate](https://sonarqube.com/api/badges/gate?key=topgearapi)](https://sonarqube.com/dashboard/index/topgearapi)
[![Waffle.io - Columns and their card count](https://badge.waffle.io/cayodonatti/TopGearApi.svg?columns=all)](http://waffle.io/cayodonatti/TopGearApi)  

Links:  
http://topgearwebsite.azurewebsites.net/  
http://topgearapi.azurewebsites.net/help  

## Integrantes  
Cayo Donatti  
Ricardo Sabaini  

# Minimundo  
TopGear é uma empresa de aluguel de veículos. Para alugar um veículo, o cliente precisa selecionar uma entre as categorias, um modelo específico ou uma faixa de preços, e à partir desse filtro são apresentados os veículos disponíveis, bem como os dados e preços do serviço, que variam de acordo com o preço, luxo e período de aluguel dos modelos de carro. O cliente seleciona um dos veículos disponíveis e determina então o período de aluguel, os serviços extras que deseja (seguro, combustível) e local de retirada/entrega do veículo.  
  
Caso o cliente não tenha cadastro, este deve ser feito, pegando os dados do cliente (Nome, CPF, Email, Endereço e Telefone) e os dados do cartão para pagamento (Número e Código verificador). Deve então ser oferecido ao cliente um serviço de passagens aéreas do parceiro, conforme disponibilidade e período de aluguel do veículo, e levando em conta o local de retirada e endereço do cliente (passagens que vão do endereço do cliente ao local de retirada). Finalizada a reserva, o veículo reservado deve ser retirado da lista de veículos disponíveis.  
  
Na devolução do veículo, deve ser atualizada a localização do veículo. O veículo só deve ser disponibilizado para aluguel no prazo de um dia útil após a devolução, tempo em que ocorrerá a limpeza e reparos neste.  

# Modelagem  

## Diagrama de Casos de Uso
### Empresa

![UseCaseEmpresa](https://imgur.com/Tmb0nZ2.png)

### Cliente

![UseCaseCliente](https://imgur.com/eBfiola.png)

### Requisitos Funcionais
| Identificador |                 Descrição                        |Prioridade|Depende |
|:-------------:|:------------------------------------------------:|:--------:|:--------:|
| RF1           | O sistema deve permitir o cadastro de categorias de veículos                                                        |   Alta |         |
| RF2           | O sistema deve permitir o cadastro dos veículos  |   Alta |   RF1   |
| RF3           | O sistema deve permitir o cadastro de seguros    |   Média|         |
| RF4           | O cliente pode fazer a locação de veículos       |   Alta | RF2,RF3 |
| RF5           | O sistema deve permitir a busca parametrizada de veículos | Média  | RF2   |
| RF6           | O sistema deve oferecer os processos de consulta e locação via serviço para utilização de terceiros | Baixa | RF4 |
| RF7           | O sistema deve oferecer integração com o serviço de passagens aéreas| Baixa | RF6  |
| RF8           | O cliente pode consultar suas reservas | Alta | RF4  |
| RF9           | O cliente pode fazer o cancelamento de reservas | Média  | RF6  |
| RF10          | O sistema deve oferecer a opção de pagamento via cartão de crédito e boleto bancário | Alta | RF4  |
| RF11          | O sistema deve permitir o cadastro de clientes | Alta  |   |


### Requisitos Não Funcionais
| Identificador | Descrição                                                                            | Depende |
|---------------|--------------------------------------------------------------------------------------|---------|
| RNF1          | Serviços Web,hospedados em servidor                                                  |         |
| RNF2          | Banco de dados, persistente para armazenar os dados                                  |         |
| RNF3          | Integridade e segurança nos dados armazenados                                        |         |
| RNF4          | Use de Design responsivo nas interfaces Gráficas                                     |         |
| RNF5         | Compatibilidade mínima com navegadores Mozilla Firefox e Google Chrome               |         |

### Regras de Negócios
| Identificador | Descrição                                                                                                                         |Prioridade| Depende |
|---------------|-----------------------------------------------------------------------------------------------------------------------------|-----------|---------|
| RN1     | A diária do aluguel do carro é de 24 horas a partir da hora de retirada do carro com até uma hora de tolerância para devolução | Alta |  RF4   |
| RN2     | A partir da 25º hora da retirada do carro alugado incidira cobrança de hora extra (1/5 do valor da diária para cada hora extra), sendo cobrada, inclusive, a hora de tolerância | Alta  |  RF4  |
| RN3     | O veículo pode ser retirado em uma agência e entregue em outra | Média  | RF4   |
| RN4     | O locatário deve ter 21 anos completos e CNH categoria B dentro do prazo de validade | Alta | RF11   |
| RN5     | Se a locação for contratada com tarifa em que houver limitação de KM rodados, será cobrada um valor adicional por KM excedente | Alta |  RF4  |
| RN6     | Para reserva que não for cancelada com antecedência mínima de quatro horas do horário agendado para a retirada do veículo, será cobrada uma diária de locação do carro reservado | Alta |  RF9    |  
| RN7     | Veículos em manutenção ficarão indisponíveis para locação | Alta   |    |
| RN8     | O veículo entregue após a locação ficará indisponível durante o período de 24 horas para limpeza e inspeção | Alta |    |
 
## Diagrama de Classes

![Diagrama de Classes](https://imgur.com/PxqYyNH.png)

## Modelagenm de Processos
### Processo de Locação
O Processo de locação está disponível [ no nosso GoogleDrive. ](https://drive.google.com/file/d/0B1eGlZFCaKLRd2sxczZ3VXFySXc/view?usp=sharing ) 

# Gestão de Projetos  
## Project Model Canvas  
O PMC está disponível [ no nosso GoogleDrive. ](https://drive.google.com/file/d/0B4Iy_hvv6AoLbXV3bGlRNm5uTzg/view?usp=sharing )  

## Backlog do Projeto
O backlog completo do trabalho e as funcionalidades à serem desenvolvidas/em desenvolvimento na sprint atual podem ser acompanhados pelo link:  
https://waffle.io/cayodonatti/TopGearApi  

As histórias de usuário e macro-funcionalidades principais se encontram categorizadas no nosso [Google Drive.](https://docs.google.com/spreadsheets/d/11qHYgpIOdLoUAmHY7qbrtBlcN3UQwWUGqu5qv-g9kZU/edit#gid=0)  

As funcionalidades da primeira sprint não aparecem no planejamento porque foram feitas conforme a necessidade inicial do semestre, onde não havia sido feito o planejamento mas já havia cobrança por parte dos professores. As funcionalidades planejadas para cada entrega seguinte podem ser acompanhadas em:  
 
* [Segunda Entrega](https://waffle.io/cayodonatti/TopGearApi?milestone=Segunda%20Entrega)
* [Terceira Entrega](https://waffle.io/cayodonatti/TopGearApi?milestone=Terceira%20entrega)
* [Última Entrega](https://waffle.io/cayodonatti/TopGearApi?milestone=%C3%9Altima%20entrega)  

Nesses links, é possível acompanhar todas as atividades planejadas e o esforço estimado para cada uma. A priorização foi utilizada aplicando a técnica MoSCoW direcionada às demandas de cada disciplina na qual o projeto está envolvido: isso significa que não necessariamente as funcionalidades entregues inicialmente seriam as mais relevantes para o cliente final, mas sim que foram mais relevantes para as entregas exigidas por cada professor.  

## Throughtput
Este gráfico apresenta o trabalho do time nas últimas semanas:  
[![Throughput Graph](https://graphs.waffle.io/cayodonatti/TopGearApi/throughput.svg)](https://waffle.io/cayodonatti/TopGearApi/metrics/throughput)  

## Burndown  
O Burndown por sprint pode ser visualizado no nosso Waffle:  
* [Segunda Entrega](https://waffle.io/cayodonatti/TopGearApi/metrics/burndown?milestone=Segunda%20Entrega)
* [Terceira Entrega](https://waffle.io/cayodonatti/TopGearApi/metrics/burndown?milestone=Terceira%20entrega)
* [Última Entrega](https://waffle.io/cayodonatti/TopGearApi/metrics/burndown?milestone=%C3%9Altima%20entrega)

## Velocidade do time  
Na segunda entrega (a primeira que teve o backlog planejado), nosso time foi capaz de produzir 48 pontos de esforço (de acordo com o peso de cada atividade planejada no nosso Waffle) no período de um mês. A determinação dos pontos de esforço de cada atividade foi feita utilizando a técnica de Planning Poker e a experiência de cada um dos desenvolvedores no tipo de atividade à ser realizada.  

# Gestão de Configuração  
## GitFlow
Nosso GitFlow será dividido em duas branches:  
* Master, onde fica todo o trabalho funcional
* Dev, onde fica o código em desenvolvimento  

![GitFlow Paint](https://i.imgur.com/Uyo0D4u.png)  

Esse GitFlow simplificado foi escolhido por conta das limitações de tráfego impostas pelos ambientes gratuitos utilizados, bem como o fato de não ser necessária a manutenção de código em produção (já que todo o serviço e website estão em desenvolvimento, logo, não há "produção"). Como só temos acesso a um único banco de dados (é possível criar mais, mas os recursos totais disponíveis são divididos entre estes), é preferível fazer os testes localmente e subir para a branch principal o código testado e funcional. A branch dev também é construída, mas não é feito deploy desta.  

O controle de versão do banco de dados é feito utilizando Migrations com o Entity Framework. Para cada alteração no modelo de classes, é necessário rodar o comando "Add-Migration {nome}" no console do Package Manager do Visual Studio para gerar um script de alteração para o estado atual do banco de dados se equipar ao estado atual do modelo. Como ainda não há dados reais, o processo é simplificado e não necessita de tratamentos manuais. Para efetivar a alteração no banco, é necessário executar o comando "Update-Database", que verifica e realiza todas os scripts de migração ainda não executados no banco para o qual o Entity está configurado.  

## Build and Deploy Pipeline: Do GitHub ao Azure  

Uma imagem vale mais que mil palavras: segue um infográfico simplificado da nossa pipeline de configuração e entrega:  



![4Dummies](https://i.imgur.com/V56caF9.png)

O mesmo processo ocorre para a Branch Dev, com exceção do Deploy. Todos os builds feitos pelo AppVeyor geram uma notificação com o Status do build (completed, failed) via Slack.  

## Tecnologias Utilizadas  
Segue abaixo um detalhamento das tecnologias citadas nas seções anteriores:  

* AppVeyor: é um serviço de integração e entrega contínua desenvolvido para a plataforma .NET. É de fácil configuração e alta confiabilidade
* Slack: serviço de mensagens, será utilizado para mensagens relativas à builds e deploys
* GitHub: um dos serviços mais populares de versionamento de código, de fácil integração com outras tecnologias como o AppVeyor
* Azure: utilizado para hospedagem do Website por oferecer um plano gratuito para estudantes
* Sonar: uma ferramenta de avaliação de código: ele dá uma "nota" para este à partir de padrões de projeto e Clean Code, sugerindo melhoras e apontando riscos  

# Projeto de Software  
Nossa macro-arquitetura é subdividida em dois grande projetos: uma API que faz todo o controle de lógica de negócio e banco de dados, e uma camada de apresentação para disponibilizar os serviços ao usuário final. Essas duas camadas são totalmente independentes. Esse isolamento foi decidido por conta de uma característica exigida na disciplina de Comércio Eletrônico: o serviço deve ser independente e de fácil utilização por terceiros.

## API
A arquitetura da nossa API foi montada à partir do princípio da modularidade: cada camada é responsável por um tipo de atividade e pode ser facilmente desacoplada das camadas restante. As seções à seguir detalham as responsabilidades de cada camada.  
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

# Gerência de Qualidade  
## Qualidade de Código
O nosso controle de qualidade de código é feito pelo Sonar e pode ser acompanhado nos links:  
https://sonarcloud.io/dashboard?id=topgearapi  
https://sonarcloud.io/dashboard?id=websitetoken 
  
Foi utilizado o controle de qualidade proposto pelo Sonar por acreditarmos que este possui regras suficientemente boas para a nossa implementação. Nosso objetivo é manter o rating A em todos os quesitos analisados.  
Optamos por ignorar completamente as partes do projeto que possuem código gerado automaticamente na análise do Sonar, visto que o objetivo é avaliar o trabalho da NOSSA equipe, e não das equipes que criaram as ferramentas e plugins que estamos utilizando. Vale ressaltar que essa análise pode ser válida em alguns outros casos.  
Os padrões impostos pelo Sonar para obter o rating A são listados abaixos:  
![Métricas Sonar](https://i.imgur.com/Z9fchIU.png)  

A variação dos quesitos de qualidade de cada projeto pode ser acompanhada em:  
* [API](https://sonarcloud.io/project/activity?id=topgearapi)
* [Website](https://sonarcloud.io/project/activity?id=websitetoken)  

## Qualidade de Projeto  
A qualidade de projeto será definida com base em duas métricas:

* Pontuação planejada/entregue dentro do prazo de cada sprint
* Média das notas nas disciplinas

### Pontuação planejada/entregue por sprint
![Gráfico 1](https://i.imgur.com/tmXUR9k.png)

Por se tratar de uma única variável avaliada ao longo do tempo foi escolhido o gráfico XMr. O gráfico superior mostra a progressão da porcentagem entregue em relação à uma média superior e inferior aceitável, enquanto o gráfico inferior mostrar a progressão da variação entre as porcentagens entregues em cada sprint.

### Média das notas nas disciplinas
Acreditamos que os professores têm capacidade de fazer uma avaliação mais completa do trabalho do que nós alunos. Dessa forma, a média das notas obtidas também será uma métrica de qualidade, uma espécie de feedback do "cliente final".  

![Média das notas](https://i.imgur.com/3O7d7py.png)

O gráfico gerado é do tipo X-Bar R, mostrando as médias obtidas no gráfico superior e a variação das notas no gráfico inferior.

