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

## Testes
Tanto a API quanto o WebSite possuem testes automatizados. Na API foram utilizados testes unitários simples em virtude da natureza da aplicação (requisição - resposta), enquanto no Website foi utilizada a abordagem BDD, focando os testes no comportamento geral esperado da aplicação.  
Os testes podem ser encontrados em:  
* [Testes unitários da API](https://github.com/cayodonatti/TopGearApi/tree/master/TopGearApi.Test)
* [Features e casos de uso do Website](https://github.com/ricardosa1992/TopGearWebSite/tree/master/TopGearWebSite.test)

Os testes são executados automaticamente no processo de build pelo AppVeyor. Caso algum teste falhe, o deploy é cancelado.  

## Qualidade de Projeto  
A qualidade de projeto será definida com base em duas métricas:

* Pontuação planejada/entregue dentro do prazo de cada sprint
* Média das notas nas disciplinas

### Pontuação planejada/entregue por sprint
![Gráfico 1](https://i.imgur.com/vtFIyYk.png)

Por se tratar de uma única variável avaliada ao longo do tempo foi escolhido o gráfico XMr. O gráfico superior mostra a progressão da porcentagem entregue em relação à uma média superior e inferior aceitável, enquanto o gráfico inferior mostrar a progressão da variação entre as porcentagens entregues em cada sprint.

### Média das notas nas disciplinas
Acreditamos que os professores têm capacidade de fazer uma avaliação mais completa do trabalho do que nós alunos. Dessa forma, a média das notas obtidas também será uma métrica de qualidade, uma espécie de feedback do "cliente final".  

![Média das notas](https://i.imgur.com/m02CBXA.png)

O gráfico gerado é do tipo X-Bar R, mostrando as médias obtidas no gráfico superior e a variação das notas no gráfico inferior.

## Gerência de Qualidade e Desenvolvimento

A gestão da qualidade do projeto, ao garantir que este fosse construído da melhor forma, facilitou bastante o processo de desenvolvimento. Ao longo do trabalho, houveram diversas alterações no escopo e nos requisitos inicialmente propostos, e, graças à qualidade garantida do projeto, as alterações foram mais facilmente implementadas e testadas automaticamente, reduzindo os custos da equipe com testes e correções.