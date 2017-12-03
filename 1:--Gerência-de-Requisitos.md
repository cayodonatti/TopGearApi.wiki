## Minimundo  
TopGear é uma empresa de aluguel de veículos. Para alugar um veículo, o cliente precisa selecionar uma entre as categorias, um modelo específico ou uma faixa de preços, e à partir desse filtro são apresentados os veículos disponíveis, bem como os dados e preços do serviço, que variam de acordo com o preço, luxo e período de aluguel dos modelos de carro. O cliente seleciona um dos veículos disponíveis e determina então o período de aluguel, os serviços extras que deseja (seguro, combustível) e local de retirada/entrega do veículo.  
  
Caso o cliente não tenha cadastro, este deve ser feito, pegando os dados do cliente (Nome, CPF, Email, Endereço e Telefone) e os dados do cartão para pagamento (Número e Código verificador). Deve então ser oferecido ao cliente um serviço de passagens aéreas do parceiro, conforme disponibilidade e período de aluguel do veículo, e levando em conta o local de retirada e endereço do cliente (passagens que vão do endereço do cliente ao local de retirada). Finalizada a reserva, o veículo reservado deve ser retirado da lista de veículos disponíveis.  
  
Na devolução do veículo, deve ser atualizada a localização do veículo. O veículo só deve ser disponibilizado para aluguel no prazo de um dia útil após a devolução, tempo em que ocorrerá a limpeza e reparos neste.  

## Diagrama de Casos de Uso
### Empresa

![UseCaseEmpresa](https://imgur.com/LTK6f5S.png)

| Caso de Uso       |                 Descrição                                                            |
|-------------------|--------------------------------------------------------------------------------------|
| Cadastrar Agência | O administrador do sistema pode cadastrar agências como local de retirada ou entrega | 
| Cadastrar Veículo | O administrador do sistema pode cadastrar veículos em uma agência                    |
| Finalizar Reserva | O administrador do sistema pode finalizar a reserva de um cliente                    |

### Cliente

![UseCaseCliente](https://imgur.com/eIyv3b7.png)

| Caso de Uso       |                 Descrição                        |
|-------------------|--------------------------------------------------|
| Efetuar Cadastro  | O cliente precisa se cadastrar no sistema para liberar as outras operações           | 
| Efetuar Reserva   | O cliente pode reservar veículos para retirada nas lojas físicas       |
| Consultar Reserva | O cliente pode consultar as reservas que efetuou        |
| Cancelar Reserva  | O cliente pode cancelar uma reserva efetuada por ele             |

### Requisitos Funcionais
| Identificador |                 Descrição                        | Prioridade | Depende  |
|---------------|--------------------------------------------------|------------|----------|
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
| RNF5          | Compatibilidade mínima com navegadores Mozilla Firefox e Google Chrome               |         |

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

| Relação               | Descrição                                                                    |
|-----------------------|------------------------------------------------------------------------------|
| Está Cadastrada       | Um carro pode estar ligado à uma agência em específico |
| Está localizado | Um carro pode estar localizado em uma agência, só podendo ser retirado nesta |
| É retirada / é entregue | Uma locação estipula agências para retirada e entrega do veículo |


## Casos de uso básicos
Seguem abaixo figuras representando os casos de uso básicos na linguagem PMfH (Paint Models from Hell).

### Consultar veículos disponíveis
![](https://i.imgur.com/sJBzz78.png)

### Reservar veículo
![](https://i.imgur.com/bKhk476.png)

### Finalizar Reserva
![](https://i.imgur.com/wgqzUWN.png)

## Cenários
Os cenários estão disponíveis em [nosso GoogleDrive. ](https://docs.google.com/document/d/1luhWhSyN4kSIfNgVZ3Q-vpLCI7_JFvhIGvDYrqiqW48/edit?usp=sharing)  