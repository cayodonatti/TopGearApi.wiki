Nosso grupo fez uma avaliação e constatou que a integração via barramento fugia ao escopo da idéia do nosso trabalho pelos seguintes motivos:

* A implementação foi feita com base nos requisitos da disciplina de Comércio Eletrônico: precisamos da API como ponto fim porque a integração com os outros grupos precisa, necessariamente, ser feita via API;
* A quantidade de classes é pequena, e temos um único serviço atuando no domínio da aplicação. Por este motivo, um barramento seria um _overkill_.

Por esses motivos, a implementação do barramento e sua integração com o serviço de mensageria **FOI FEITA**, mas de forma separada e independente da solução do trabalho. O relatório sobre a implementação está disponível no link: 

[LINK](https://docs.google.com/document/d/1FMuCVj-vUGN4ouh_piV69oIuMn5YdXVcZlLJlXC48_w/edit?usp=sharing)