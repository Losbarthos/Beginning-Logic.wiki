# Introduction
In the book of E.J. Lemmon "[Beginning Logic](https://en.wikipedia.org/wiki/John_Lemmon)", he introduces the language of propositional logic within formal rules of derivation. This rules are very natural and easy to understand. Based on this concepts he is able to proof simple theorems of logic like de morgans law `(¬(a∧b)) ⟷ ((¬a)∨(¬b))` and  `(¬(a∨b)) ⟷ ((¬a)∧(¬b))` of propositional logic without truth tables in a very obvious different way.  

This motivates me to start this little project. My aim is some program which gets as input some conclusion and assumptions. The result or output should be an derivation table introduced in the book and on top a graph which represents the derivation also.

# Input
**conclusion**: proposition which we will show with help of rules of derivation

**assumptions**: propositions which are needed to resolve the conclusion by the rules of derivation.

# Output
**Convention:** We distinguish between assumptions and premisses. By an premiss, we shall  understand a proposition which is used, at a particular stage in the total argument, to obtain a certain conclusion.


Our output is the procedure which represents a derivation from the assumptions `a1, a2, ..., an` to the conclusion `c`.

## Output as table
Roughly defined by Lemmon, our procedure in setting out arguments will be as follows. Each step will be marked by a new line, and each line will be numbered consecutively. On each line will appear either an assumption of the argument as a whole or a conclusion drawn from propositions at earlier lines and based on these propositions as premisses. To the right of each proposition will be stated the rule of derivation used to justify its appearance at that stage and (where necessary) the numbers of the premisses used. To the left of each proposition will appear the numbers of the original assumptions on which the argument at that stage depends.

# Rules of derivation
Our rules of derivation shortly represented here as with the following table. The big letters A, B and C are representations of propositions. The rules itself are stored in a .`csv`-file. Call it r`ules.csv`.


| Name          | Conclusion    | Assumption 1  | Assumption 2  | Assumption 3  |
| ------------- |:-------------:| -------------:| -------------:| -------------:|
| ∧I	        | (A∧B)         |   A           |     B         |               |
| ∧E 1	        |  A            |  (A∧B)        |               |               |
| ∧E 2          |  B            |  (A∧B)        |               |               |
| ∨I 1          | (A∨B)         |   A           |               |               |
| ∨I 2	        | (A∨B)         |   B           |               |               |
| ∨E	        |  C            |  (A∨B)        | (A→C)         |  (B→C)        |
| ¬I	        |  (¬C)         | (C→(A∧(¬A)))  |               |               |
| ¬E	        |  C            |  (¬(¬C))      |               |               |
| ↔I	        | (A↔B)	        | (A→B)         |  (B→A)        |               |
| ↔E	        |((A→B)∧(B→A))	|  (A↔B)        |               |               |
| →E	        | C	        |  A	        |  (A→C)        |               |

# Basic concept of our derivation

## Step 1 - Initializing
In our first step, all the input variables (assumptions `a1,..., an` and conclusion `c`) will be represented as nodes of a graph.![](https://github.com/Losbarthos/Beginning-Logic/blob/main/concept/source/ill1.png)  
Blue node - conclusion

red nodes - assumptions

## Step 2 - Evaluating some node
Pick some node of blue/red ones from step 1 and evaluate it in following way:

### Case 1 - Blue node
It is possible to find some rule in `rules.csv`, call it `ri1` described by `A1, ..., AN ⊢ C` in which `A1, ... , AN` are functions which can be fully described by `a1, ..., an` and `c`. That means:
* `A1 = A1(a1,...,an,c)`
* `A2 = A2(a1,...,an,c)`
* `...`
* `AN = AN(a1,...,an,c)`

and `C` can possibly substituted by `c`. With convention 
* `p1,1 ≔ A1(a1,...,an,c)`
* `p1,2 ≔ A1(a1,...,an,c)`
* `...`
* `p1,N ≔ AN(a1,...,an,c)`
we get the graph (p stands for premiss):
![](https://github.com/Losbarthos/Beginning-Logic/blob/main/concept/source/ill2.png)

Blue nodes - premisses (interpreted in further steps as conclusions) 

red nodes - assumptions 

yellow node - inspected node

