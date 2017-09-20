Nosso GitFlow será dividido em duas branches:  
* Master, onde fica todo o trabalho funcional
* Dev, onde fica o código em desenvolvimento  

![GitFlow Paint](https://i.imgur.com/Uyo0D4u.png)  

Esse GitFlow simplificado foi escolhido por conta das limitações de tráfego impostas pelos ambientes gratuitos utilizados, bem como o fato de não ser necessária a manutenção de código em produção (já que todo o serviço e website estão em desenvolvimento, logo, não há "produção"). Como só temos acesso a um único banco de dados (é possível criar mais, mas os recursos totais disponíveis são divididos entre estes), é preferível fazer os testes localmente e subir para a branch principal o código testado e funcional. A branch dev também é construída, mas não é feito deploy desta.  

O controle de versão do banco de dados é feito utilizando Migrations com o Entity Framework. Para cada alteração no modelo de classes, é necessário rodar o comando "Add-Migration {nome}" no console do Package Manager do Visual Studio para gerar um script de alteração para o estado atual do banco de dados se equipar ao estado atual do modelo. Como ainda não há dados reais, o processo é simplificado e não necessita de tratamentos manuais. Para efetivar a alteração no banco, é necessário executar o comando "Update-Database", que verifica e realiza todas os scripts de migração ainda não executados no banco para o qual o Entity está configurado.  