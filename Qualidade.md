O controle de qualidade será feito em duas linhas:  
* Comportamental: serão escritos testes para cada funcionalidade (caso de uso) da API e do Website. Caso algum dos testes falhe, o merge com a branch master será bloqueado, bem como o deploy. Os testes devem garantir que a funcionalidade... Funcione.   
* Clean code: será utilizado o conjunto de regras "Microsoft Extended Correctness Rules" para código em C#. A métrica principal é o índice de mantenabilidade calculado pelo Visual Studio (valor entre 0 a 100, quanto maior, melhor): este deverá ser mantido acima de 80%. A quantidade de Warnings gerados deve ser sempre mantida inferior a 15. 

![Complexidade](https://i.imgur.com/u4hpB1K.png)

![Complexidade](https://pasteboard.co/GLTxozP.png)