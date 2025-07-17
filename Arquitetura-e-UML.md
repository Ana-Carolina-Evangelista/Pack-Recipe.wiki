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

* UML significa Linguagem de modelagem unificada, são as ferramentas usadas para o desenvolvimento do diagrama de caso de uso
* Um diagrama de uso mostra uma visão geral das interações entre sistema, ator(usuário) e os casos de uso. Se usa um Diagrama de caso de uso para visualizar as interações entre usuário e sistema, definir e organizar requisitos para o sistema, especificar contextos em que o sistema vai ser colocado em prática e modelar o fluxo do sistema montado.

Um diagrama de caso de uso tem:
Atores(Objetos/usuário externos que interagem com o sistema), sistemas(Sequencia de interações), metas(Resultado)