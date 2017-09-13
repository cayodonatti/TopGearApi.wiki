Nosso GitFlow será dividido em três tipos de branch:  
* Master, onde fica todo o trabalho finalizado das sprints passadas
* Dev, onde fica o código da branch Master mais as stories finalizadas da sprint atual
* Cayo/Ricardo, onde fica o código das funcionalidades em desenvolvimento  

Os commits serão feitos da seguinte forma:
* Da Dev para a Master ao fim de cada sprint, se e somente se o build estiver OK e todos os testes passando
* Das Branches dos desenvolvedores para a Dev ao fim do desenvolvimento de cada atividade
* Da Dev para Cayo/Ricardo sempre que for necessário utilizar algum componente feito pelo outro integrante, e ao fim de cada sprint
* Cayo/Ricardo à qualquer momento

A ferramenta de CI Appveyor foi utilizada para realização da Integração Contínua, as branch Dev e Master foram configuradas para Build e Deploy(caso passe no build e testes) e assim serem implantadas diretamente para o Azure.
Um ambiente de homologação e produção foram criados na plataforma Azure, o deploy gerado a partir da branch Dev é implantado no ambiente de homologação para a realização de testes, e o deploy gerado a partir da branch master é implantado no ambiente de produção.
  

![GitFlow Paint](http://i.imgur.com/H7GnpMN.png)