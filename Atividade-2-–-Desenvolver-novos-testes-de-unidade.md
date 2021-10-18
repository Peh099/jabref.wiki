# Identificação de método sem cobertura de teste
<div style="text-align:justify"> Para identificar um método que não possuía cobertura de testes foi feita uma analise pelo código do projeto até que foi encontrada nas classes de teste um método que poderia ser aplicados os conhecimentos aprendidos na disciplina. A classe de testes do respectivo método se encontrava com a mensagem de "deve ser adicionado", como mostra a figura abaixo. Esse método foi escolhido para a aplicação dos testes.  </div>

![dentificacaoMetodoSemTestes](https://i.ibb.co/XL7S0sF/Identificacao-Metodo-Sem-Testes.png)

*Figura 1 -  Imagem indicando método que não possui cobertura de testes*

# Tabelas das Decisões/Condições

Tendo esse método como base, foi feito um trabalho para as identificações das decisões do método, das condições de cada decisão e dos casos de teste para que assim fosse possível realizar uma cobertura de multi-condições . Abaixo é encontrado os prints indicando como foi feita essa identificação.

![IdentifcacaoDasDecisoes](https://i.ibb.co/93T0TmC/Identifcacao-Das-Decisoes.png)

*Figura 2 -  Imagem da identificação das decisões do método*

![IdentificacaoDasCondicoes](https://i.ibb.co/m4V15mg/Identificacao-Das-Condicoes.png)

*Figura 3 -  Imagem da identificação das condições de cada decisão do método*

![IdentifcacaoCasosDeTeste](https://i.ibb.co/T4zBxf0/Identifcacao-Casos-De-Teste.png)

*Figura 4 -  Imagem da identificação dos casos de teste do método.*

# Implementação dos testes
A partir da identificação dos casos de teste, partindo do pressuposto que deveria executar cada condição de cada decisão pelo menos uma vez, foi criado um ou mais caso de teste para cada condição. A imagem com o código do teste pode ser encontrada abaixo.

![ImplementacaoTestes](https://i.ibb.co/bJcdzWF/Implementacao-Testes.png)

*Figura 5 -  Imagem da implementação dos casos de teste.*

O resultado da execução dos casos de teste pode ser encontrada na imagem abaixo.

![ExecucaoClasseTeste](https://i.ibb.co/bvR7BWb/Execucao-Classe-Teste.png)

Os testes também foram executados em uma classe separada para melhor visualização.

![ExecucaoTestesClasseSeparada](https://i.ibb.co/BwQ1ZYN/Execucao-Testes-Classe-Separada.png)

Obs.:
Os testes foram executados na IDE "interllij" por conta de incompatibilidades na execução dos testes no "Eclipse", no entanto não encontrei uma maneira de mostrar visualmente se os casos de teste passaram por todas condições como é possível ser feito no "Eclipse".
