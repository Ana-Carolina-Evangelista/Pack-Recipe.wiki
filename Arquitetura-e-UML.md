## Arquiteturas de projetos em SwiftUI (MVVM e  MVC)
 
Arquitetura de dados: São estruturas de organização de código, servem para manter o código organizado de uma forma que permita uma futura extensão ou mudanças/atualizações

MVVM:
significa Model View ViewModel
É um tipo de Arquitetura de dados que se separa em Model(estrutura e lógica), View(representação visual da informação), ViewModel(É o intermediário e conecta a lógica a parte visual do código).
* É mais suscetível a testes, ja que te possibilita modificar a ViewModel sem modificar individualmente a View ou a Model, ja que um não depende diretamente das interações do outro.
* Tem muitos componentes que se comunicam, o que torna o processo mais lento complicado.
* dificulta o reuso entre View e ViewModel

MVC:
significa Model View Control
É um tipo de Arquitetura de dados que se separa em Model(Dados que obtém as informações usadas no app), View(representação visual do modelo), Control(conecta a View com o modelo). Uma ação é executada na View e recebida no control que por sua vez controla a lógica executada.
* Pode dificultar a fase de testes e modificações por depender da View, além de tornar as vezes o código mais complexo, ja que com as alterações o código acaba se transferindo para o control
* Teoricamente é mais fácil de ser aplicado

## UML (Diagrama de Caso de Uso)
## Conclusão