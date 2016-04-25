# Exercício 2: Subclasses e Superclasses
Neste exercício da disciplina de CES22, foram dadas uma superclasse Shape e suas subclasses Circle e Square. 

A superclasse Shape possui o atributo _name_ e método _getName()_, que devido à herança também estão presentes nas classes Circle e Square. A subclasse Circle possui o atributo _radius_ e método _calculateArea()_, equanto que Square possui o atributo _side_ e método _calculateArea()_, além das heranças.

Pede-se então que seja implementada uma nova subclasse Triangle de Shape.

## Implementação da Subclasse Triangle

Os atributos novos da subclasse são _a_, _b_ e _c_, que correspondem a cada um dos lados do triângulo. Além disso, foi implementada também a função _calculateArea()_ em função desses atributos.

## Vantagens do uso de subclasses e superclasses

Na Programação Orientada a Objeto, a utilização de subclasses e superclasses introduz o conceito de **herança**, que nada mais é que criar classes utilizando outras já existentes, herdando seus atributos e métodos e alcançando uma determinada especificação.

A primeira vantagem, e talvez a mais óbvia, está na utilização menos prolixa do código. Entretanto, mais do que isso, dispor as classes de maneira hierárquica replica de maneira intuitiva a realidade, tornando o código de mais fácil compreensão e assimilação por parte do programador.

Ao fazer com que as subclasses recebam todos os atributos e métodos de sua superclasse, são criados níveis de especificidade (no sentido das subclasses) e generalização (no sentido das superclasses) de maneira muito semelhante à organização de sistemas reais.