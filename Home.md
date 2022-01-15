# Introduction
In the book of E.J. Lemmon "[Beginning Logic](https://en.wikipedia.org/wiki/John_Lemmon)", he introduces the language of propositional logic within formal rules of derivation. This rules are very natural and easy to understand. Based on this concepts he is able to proof simple theorems of logic like de morgans law `(¬(a∧b)) ⟷ ((¬a)∨(¬b))` and  `(¬(a∨b)) ⟷ ((¬a)∧(¬b))` of propositional logic without truth tables in a very obvious different way.  

This motivates me to start this little project. My aim is some program which gets as input some conclusion and assumptions. The result or output should be an derivation table introduced in the book and on top a graph which represents the derivation also.

## Output
Roughly defined by Lemmon, our procedure in setting out arguments will be as follows. Each step will be marked by a new line, and each line will be numbered consecutively. On each line will appear either an assumption of the argument as a whole or a conclusion drawn from propositions at earlier lines and based on these propositions as premisses. To the right of each proposition will be stated the rule of derivation used to justify its appearance at that stage and (where necessary) the numbers of the premisses used. To the left of each proposition will appear the numbers of the original assumptions on which the argument at that stage depends.

##