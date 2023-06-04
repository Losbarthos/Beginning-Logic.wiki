\documentclass{book}
\usepackage[utf8]{inputenc}
\usepackage[ngerman]{babel}
\usepackage{amsmath,amssymb,amsthm}
\usepackage{graphicx}
\usepackage{hyperref}
\usepackage{csquotes}
\usepackage{graphicx}

\newcommand{\mirroredvdash}{\mathrel{\reflectbox{\ensuremath{\vdash}}}}


\newtheorem{theorem}{Theorem}
\newtheorem*{theorem*}{Theorem}
\newtheorem{corollary}[theorem]{Korollar}
\theoremstyle{remark}
\newtheorem*{remark}{Bemerkung}
\theoremstyle{definition}
\newtheorem{definition}{Definition}[section]
\newtheorem{example}{Beispiel}[section]

\title{Die Grundlagen der Mathematik}
\author{Ihr Name}
\date{}

\begin{document}
	\selectlanguage{ngerman}
	\maketitle
	\tableofcontents
	
	\chapter{Aussagenlogik und Prädikatenlogik}
	\section{Aussagenlogik}
	Die Aussagenlogik ist ein Bereich der Logik, der sich mit Aussagen und den logischen Beziehungen zwischen ihnen befasst. Eine Aussage ist eine Behauptung, die entweder wahr oder falsch sein kann. In der Aussagenlogik verwenden wir oft Symbole, um Aussagen darzustellen. Zum Beispiel könnten wir die Symbole \(p\) und \(q\) verwenden, um zwei verschiedene Aussagen darzustellen.
	
	Die Aussagenlogik verwendet eine Reihe von logischen Operatoren, um komplexere Aussagen aus einfacheren zu bilden. Die grundlegenden logischen Operatoren sind:
	
	\begin{itemize}
		\item Die Konjunktion \(\land\), die "`und"' bedeutet.
		\item Die Disjunktion \(\lor\), die "`oder"' bedeutet.
		\item Die Implikation \(\rightarrow\), die "`impliziert"' oder "`führt zu"' bedeutet.
		\item Die Negation \(\neg\), die "`nicht"' bedeutet.
	\end{itemize}
	
	Jeder dieser Operatoren hat bestimmte Regeln, wie er in Beweisen verwendet werden kann. Diese Regeln sind Teil des Kalküls des natürlichen Schließens, einem formalen System, das in der Aussagen- und Prädikatenlogik verwendet wird, um Beweise zu führen. Die spezifischen Regeln für jeden Operator wurden in den vorherigen Abschnitten detailliert beschrieben.

	\section{Kalkül des natürlichen Schließens in der Aussagenlogik}
	\subsection{Einführung}
	Das Kalkül des natürlichen Schließens ist ein formales System, das in der Aussagen- und Prädikatenlogik verwendet wird, um Beweise zu führen. Es wurde entwickelt, um eine Methode zur Verfügung zu stellen, die der Art und Weise, wie Menschen intuitiv logische Schlussfolgerungen ziehen, so nahe wie möglich kommt.
	
	Im Kalkül des natürlichen Schließens gibt es zwei Arten von Regeln für jeden logischen Operator: Einführungs- und Eliminierungsregeln. Die Einführungsregeln erlauben es uns, eine Aussage mit einem bestimmten Operator zu "`erzeugen"', während die Eliminierungsregeln es uns erlauben, diesen Operator wieder zu "`entfernen"'.
	
	Zum Beispiel erlaubt die Einführungsregel für die Konjunktion (und) uns, aus den Aussagen \(A\) und \(B\) die Aussage \(A \land B\) zu erzeugen. Die entsprechende Eliminierungsregel erlaubt es uns, aus der Aussage \(A \land B\) entweder \(A\) oder \(B\) zu extrahieren.
	
	Ein wichtiger Aspekt des Kalküls des natürlichen Schließens ist, dass er es uns erlaubt, Beweise "`von unten nach oben"' zu führen. Das heißt, wir beginnen mit den Prämissen und wenden dann die Regeln an, um die gewünschte Schlussfolgerung zu erreichen. Dies steht im Gegensatz zu anderen formalen Systemen, in denen man oft "`von oben nach unten"' arbeitet, indem man versucht, die Schlussfolgerung in bekanntere Aussagen zu zerlegen.
	
	In den folgenden Abschnitten werden wir die spezifischen Regeln des natürlichen Schließens für die verschiedenen logischen Operatoren im Detail betrachten und Beispiele für ihre Anwendung geben.

	
	\subsection{Regeln des natürlichen Schließens}
	Im Kalkül des natürlichen Schließens werden Beweise oft in einer tabellarischen Form präsentiert, in der jede Zeile eines Beweises eine Aussage, eine Zeilennummer, eine Regel und eine Referenz auf die Zeilen enthält, auf die die Regel angewendet wird. Zusätzlich wird jeder Aussage ein Satz von Annahmenindizes zugeordnet, die anzeigen, auf welchen Annahmen die Aussage basiert.
	
	Die allgemeine Form einer Zeile in einem Beweis im Kalkül des natürlichen Schließens sieht folgendermaßen aus:
	
	\[
	\begin{array}{llll}
		i_1, i_2, \ldots, i_k & (n) & p & \text{Regel} \, j_1, j_2, \ldots, j_l \\
	\end{array}
	\]
	
	Hier repräsentiert \(i_1, i_2, \ldots, i_k\) die Indizes der Annahmen, auf denen die Aussage \(p\) basiert, \((n)\) ist die Zeilennummer, "Regel" ist die Regel, die in dieser Zeile angewendet wird, und \(j_1, j_2, \ldots, j_l\) sind die Zeilennummern, auf die die Regel angewendet wird.
	
	In den folgenden Abschnitten werden wir die spezifischen Regeln des natürlichen Schließens für die verschiedenen logischen Operatoren im Detail betrachten und Beispiele für ihre Anwendung geben.


	
	\subsubsection{Regeln für die Konjunktion}
	Die Konjunktion, oft dargestellt durch das Symbol \(\land\), ist ein logischer Operator, der "`und"' bedeutet. Im Kalkül des natürlichen Schließens gibt es zwei grundlegende Regeln für die Konjunktion: die Einführungs- und die Eliminierungsregel.
	
	\[
	\begin{array}{llll}
		1 & (1) \, p & A & \\
		2 & (2) \, q & A & \\
		1,2 & (3) \, p \land q & 1,2 \, \land I & \\
	\end{array}
	\]
	
	Die Einführungsregel für die Konjunktion (\(\land I\)) besagt, dass wenn wir zwei Aussagen \(p\) und \(q\) haben, wir daraus die Aussage \(p \land q\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) \, p \land q & A & \\
		1 & (2) \, p & 1 \, \land E1 & \\
		1 & (3) \, q & 1 \, \land E2 & \\
	\end{array}
	\]
	
	Die Eliminierungsregeln für die Konjunktion (\(\land E1\) und \(\land E2\)) besagen, dass wenn wir eine Aussage der Form \(p \land q\) haben, wir daraus entweder \(p\) oder \(q\) ableiten können.
	
	\subsubsection{Regeln für die Disjunktion}
	Die Disjunktion, oft dargestellt durch das Symbol \(\lor\), ist ein logischer Operator, der "`oder"' bedeutet. Im Kalkül des natürlichen Schließens gibt es zwei grundlegende Regeln für die Disjunktion: die Einführungs- und die Eliminierungsregel.
	
	Die Einführungsregeln für die Disjunktion (\(\lor I1\) und \(\lor I2\)) besagen, dass wenn wir eine Aussage \(p\) oder \(q\) haben, wir daraus die Aussage \(p \lor q\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & p & A \\
		1 & (2) & p \lor q & \lor I1 \, (1) \\
	\end{array}
	\]
	
	\[
	\begin{array}{llll}
		1 & (1) & q & A \\
		1 & (2) & p \lor q & \lor I2 \, (1) \\
	\end{array}
	\]
	
	Die Eliminierungsregel für die Disjunktion (\(\lor E\)) besagt, dass wenn wir eine Aussage der Form \(p \lor q\) haben und wir wissen, dass aus beiden \(p\) und \(q\) eine bestimmte Aussage \(r\) folgt, wir daraus \(r\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & p \lor q & A \\
		2 & (2) & p & A \\
		2 & (3) & r & ... \\
		3 & (4) & q & A \\
		3 & (5) & r & ... \\
		1 & (6) & r & \lor E \, (1,2,3,4,5) \\
	\end{array}
	\]

	
	\subsubsection{Regeln für die Implikation}
	Die Implikation, oft dargestellt durch das Symbol \(\rightarrow\), ist ein logischer Operator, der "`impliziert"' oder "`führt zu"' bedeutet. Im Kalkül des natürlichen Schließens gibt es zwei grundlegende Regeln für die Implikation: die Einführungs- und die Eliminierungsregel.
	
	Die Einführungsregel für die Implikation (\(\rightarrow I\)) besagt, dass wenn wir aus der Annahme \(p\) die Aussage \(q\) ableiten können, wir daraus die Aussage \(p \rightarrow q\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & p & A \\
		1 & (2) & q & ... \\
		& (3) & p \rightarrow q & \rightarrow I \, (1,2) \\
	\end{array}
	\]
	
	Die Eliminierungsregel für die Implikation (\(\rightarrow E\)) besagt, dass wenn wir eine Aussage der Form \(p \rightarrow q\) und die Aussage \(p\) haben, wir daraus die Aussage \(q\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & p \rightarrow q & A \\
		2 & (2) & p & A \\
		1,2 & (3) & q & \rightarrow E \, (1,2) \\
	\end{array}
	\]
	
		\subsubsection{Regeln für die Äquivalenz}
	Die Einführungsregel für die Äquivalenz (\(\Leftrightarrow I\)) besagt, dass wenn wir Aussagen der Form \(p \rightarrow q\) und \(q \rightarrow p\) haben, wir daraus die Aussage \(p \Leftrightarrow q\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & p \rightarrow q & A \\
		2 & (2) & q \rightarrow p & A \\
		1,2 & (3) & p \Leftrightarrow q & \Leftrightarrow I \, (1,2) \\
	\end{array}
	\]
	
	Die Eliminierungsregel für die Äquivalenz (\(\Leftrightarrow E\)) besagt, dass wenn wir eine Aussage der Form \(p \Leftrightarrow q\) haben, wir daraus die Aussagen \(p \rightarrow q\) und \(q \rightarrow p\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & p \Leftrightarrow q & A \\
		1 & (2) & p \rightarrow q & \Leftrightarrow E1 \, (1) \\
		1 & (3) & q \rightarrow p & \Leftrightarrow E2 \, (1) \\
	\end{array}
	\]
	
	In diesen Tabellen bezeichnet die erste Spalte jeder Zeile die getroffenen Annahmen, von denen die Zeile abhängt, die zweite Spalte die Zeilennummer, die dritte Spalte die Aussage, die geschlussfolgert wurde, und die vierte Spalte die Regel, die zum Schließen der Aussage verwendet wurde. Die Regel A bezeichnet die Regel der Annahme.
	
	\subsubsection{Regeln für die Negation}
	Die Negation, oft dargestellt durch das Symbol \(\neg\), ist ein logischer Operator, der "`nicht"' bedeutet. Im Kalkül des natürlichen Schließens gibt es zwei grundlegende Regeln für die Negation: die Einführungs- und die Eliminierungsregel.
	
	Die Einführungsregel für die Negation (\(\neg I\)) besagt, dass wenn wir aus der Annahme \(p\) einen Widerspruch ableiten können, wir daraus die Aussage \(\neg p\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & p & A \\
		1 & (2) & \bot & ... \\
		& (3) & \neg p & \neg I \, (1,2) \\
	\end{array}
	\]
	
	Die Eliminierungsregel für die Negation (\(\neg E\)) besagt, dass wenn wir eine Aussage der Form \(p\) und die Aussage \(\neg p\) haben, wir daraus einen Widerspruch ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & p & ... \\
		2 & (2) & \neg p & ... \\
		1,2 & (3) & \bot & \bot I \, (1,2) \\
	\end{array}
	\]
	
	\subsubsection{Regeln für die doppelte Negation}
	Die doppelte Negation, oft dargestellt durch das Symbol \(\neg \neg\), ist ein logischer Operator, der "`nicht nicht"' bedeutet. Im Kalkül des natürlichen Schließens gibt es eine grundlegende Regel für die doppelte Negation: die Eliminierungsregel.
	
	Die Eliminierungsregel für die doppelte Negation (\(\neg \neg E\)) besagt, dass wenn eine Aussage \(\neg \neg p\) vorliegt, daraus die Aussage \(p\) abgeleitet werden kann.
	
	\[
	\begin{array}{llll}
		1 & (1) & \neg \neg p & A \\
		1 & (2) & p & \neg \neg E \, (1) \\
	\end{array}
	\]
	
	Es ist zu beachten, dass die doppelte Negationseleminierungsregel in einigen logischen Systemen, wie der intuitionistischen Logik, nicht akzeptiert wird. In diesen Systemen ist die Aussage \(p\) nicht notwendigerweise äquivalent zu \(\neg \neg p\).
	
	
	Das Widerspruchssymbol \(\bot\) wird verwendet, um einen logischen Widerspruch darzustellen. Ein Widerspruch tritt auf, wenn wir aus den gegebenen Annahmen sowohl eine Aussage als auch ihre Negation ableiten können. Im Kalkül des natürlichen Schließens wird ein Widerspruch oft als Beweisziel verwendet, insbesondere wenn wir die Negation einer Aussage beweisen wollen. Wenn wir aus der Annahme einer Aussage einen Widerspruch ableiten können, dann können wir schließen, dass die ursprüngliche Aussage falsch sein muss, und daher ist ihre Negation wahr.
	

	


	
	\section{Prädikatenlogik}
	\subsection{Syntax der Prädikatenlogik}
	
	Die Syntax der Prädikatenlogik definiert die Struktur und Formation von Aussagen oder Ausdrücken in der Prädikatenlogik. Hier sind die grundlegenden Elemente:
	
	\begin{enumerate}
		\item \textbf{Terme}: Terme repräsentieren Objekte. Sie können aus einzelnen Variablen (wie \(x, y, z\)), Konstanten (wie \(a, b, c\)) oder Funktionssymbolen (wie \(f, g, h\)) bestehen, die auf andere Terme angewendet werden.
		
		\item \textbf{Prädikate}: Prädikate sind Funktionen, die Terme aufnehmen und einen Wahrheitswert zurückgeben. Sie werden oft durch Großbuchstaben (wie \(P, Q, R\)) dargestellt. Ein Prädikat mit den Termen kann als eine Aussage betrachtet werden. Zum Beispiel könnte \(P(x)\) eine Aussage sein, die wahr ist, wenn \(x\) eine bestimmte Eigenschaft hat, und falsch, wenn \(x\) diese Eigenschaft nicht hat.
		
		\item \textbf{Quantoren}: Es gibt zwei Quantoren in der Prädikatenlogik: den Allquantor (\(\forall\)) und den Existenzquantor (\(\exists\)). Der Allquantor \(\forall x P(x)\) besagt, dass \(P(x)\) für alle \(x\) wahr ist. Der Existenzquantor \(\exists x P(x)\) besagt, dass es mindestens ein \(x\) gibt, für das \(P(x)\) wahr ist.
		
		\item \textbf{Logische Operatoren}: Die Prädikatenlogik verwendet die gleichen logischen Operatoren wie die Aussagenlogik: Negation (\(\neg\)), Konjunktion (\(\land\)), Disjunktion (\(\lor\)), Implikation (\(\rightarrow\)), und Äquivalenz (\(\leftrightarrow\)).
		
		\item \textbf{Klammern}: Klammern werden verwendet, um die Reihenfolge der Operationen in Ausdrücken zu klären.
		
		\item \textbf{Mengenbildner-Notation}: Die Mengenbildner-Notation, oft dargestellt durch das Symbol \(\{x | P(x)\}\), wird verwendet, um eine Menge zu definieren, deren Elemente eine bestimmte Eigenschaft erfüllen. In dieser Notation repräsentiert \(x\) eine Variable, die für jedes Element in der Menge steht, und \(P(x)\) ist ein Prädikat, das eine Aussage über \(x\) macht. Das Symbol "`"' wird gelesen als "`so dass"' oder "`für die gilt"'.
	\end{enumerate}
	
	Ein Ausdruck in der Prädikatenlogik ist dann gut geformt, wenn er den Regeln der Syntax folgt. Zum Beispiel sind \(P(x)\), \(\forall x P(x)\), und \(\exists x (P(x) \land Q(x))\) gut geformte Ausdrücke in der Prädikatenlogik.

	\section{Kalkül des natürlichen Schließens in der \\ Prädikatenlogik}
	\subsubsection{Regeln für den Allquantor}
	
	Die Allquantifikation, oft dargestellt durch das Symbol \(\forall\), ist ein logischer Operator, der "`für alle"' bedeutet. Im Kalkül des natürlichen Schließens gibt es zwei grundlegende Regeln für die Allquantifikation: die Einführungs- und die Eliminierungsregel.
	
	Die Einführungsregel für die Allquantifikation (\(\forall I\)) besagt, dass wenn wir eine Aussage \(P(x)\) für eine beliebige, aber fest gewählte Variable \(x\) beweisen können, wir daraus die allgemeine Aussage \(\forall x, P(x)\) ableiten können. Dabei darf \(x\) in den Annahmen, aus denen \(P(x)\) abgeleitet wird, nicht vorkommen.
	
	\[
	\begin{array}{llll}
		1 & (1) & P(x) & ... \\
		& (2) & \forall x, P(x) & \forall I \, (1) \\
	\end{array}
	\]
	
	Die Eliminierungsregel für die Allquantifikation (\(\forall E\)) besagt, dass wenn wir eine allgemeine Aussage der Form \(\forall x, P(x)\) haben, wir daraus eine spezielle Aussage \(P(t)\) für ein beliebiges Term \(t\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & \forall x, P(x) & A \\
		1 & (2) & P(t) & \forall E \, (1) \\
	\end{array}
	\]
	
	Bitte beachten Sie, dass in der Prädikatenlogik Variablen und Terme eine wichtige Rolle spielen. Eine Variable ist ein Platzhalter, der für jedes Objekt in der Domäne der Diskussion stehen kann. Ein Term ist eine konkrete Bezeichnung für ein spezifisches Objekt in der Domäne. In der Regel der Allquantor-Eliminierung steht \(t\) für einen solchen Term.
	
	\subsubsection{Regeln für den Existenzquantor}
	Der Existenzquantor, oft dargestellt durch das Symbol \(\exists\), ist ein logischer Operator, der "`es existiert"' bedeutet. Im Kalkül des natürlichen Schließens gibt es zwei grundlegende Regeln für den Existenzquantor: die Einführungs- und die Eliminierungsregel.
	
	Die Einführungsregel für den Existenzquantor (\(\exists I\)) besagt, dass wenn wir eine Aussage \(P(t)\) haben, wobei \(t\) ein Term ist, wir daraus die Aussage \(\exists x P(x)\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & P(t) & A \\
		& (2) & \exists x P(x) & \exists I \, (1) \\
	\end{array}
	\]
	
	Die Eliminierungsregel für den Existenzquantor (\(\exists E\)) besagt, dass wenn wir eine Aussage der Form \(\exists x P(x)\) haben und aus der Annahme \(P(t)\) für ein neues \(t\) (\(t\) ist eine Variable, die in den bisherigen Schritten des Beweises noch nicht verwendet wurde) eine Aussage \(Q\) ableiten können, die kein \(x\) enthält, wir daraus die Aussage \(Q\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & \exists x P(x) & A \\
		1 & (2) & P(t) & A \\
		1 & (3) & Q & ... \\
		& (4) & Q & \exists E \, (1,2,3) \\
	\end{array}
	\]
	
	\subsubsection{Regeln für das Identitätssymbol}
	Das Identitätssymbol, oft dargestellt durch das Symbol \(=\), wird in der Prädikatenlogik verwendet, um die Gleichheit von Termen auszudrücken. Im Kalkül des natürlichen Schließens gibt es zwei grundlegende Regeln für das Identitätssymbol: die Einführungs- und die Eliminierungsregel.
	
	Die Einführungsregel für das Identitätssymbol (\(=I\)) besagt, dass für jeden Term \(t\), die Aussage \(t = t\) wahr ist.
	
	\[
	\begin{array}{lll}
		(1) & t = t & =I \\
	\end{array}
	\]
	
	Die Eliminierungsregel für das Identitätssymbol (\(=E\)) besagt, dass wenn wir eine Aussage der Form \(t = u\) und eine Aussage \(P(t)\) haben, wir daraus die Aussage \(P(u)\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & t = u & A \\
		2 & (2) & P(t) & A \\
		1,2 & (3) & P(u) & =E \, (1,2) \\
	\end{array}
	\]
	
		\section{Element-Symbol}
	% Hier kommt der Text zum Element-Symbol.
	
	Das Elementsymbol, oft dargestellt durch das Symbol \(\in\), wird in der Mengenlehre verwendet, um die Zugehörigkeit eines Elements zu einer Menge auszudrücken. Im Kalkül des natürlichen Schließens gibt es zwei grundlegende Regeln für das Elementsymbol: die Einführungs- und die Eliminierungsregel.
	
	Die Einführungsregel für das Elementsymbol (\(\in I\)) besagt, dass wenn wir eine Aussage der Form \(P(a)\) haben, wir daraus die Aussage \(a \in \{x | P(x)\}\) ableiten können, vorausgesetzt, die Variable \(a\) kommt nicht in \(P(x)\) als freie Variable vor.
	
	\[
	\begin{array}{llll}
		1 & (1) & P(a) & A \\
		& (2) & a \in \{x | P(x)\} & \in I \, (1) \\
	\end{array}
	\]
	
	Die Eliminierungsregel für das Elementsymbol (\(\in E\)) besagt, dass wenn wir eine Aussage der Form \(a \in \{x | P(x)\}\) haben, wir daraus die Aussage \(P(a)\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & a \in \{x | P(x)\} & A \\
		& (2) & P(a) & \in E \, (1) \\
	\end{array}
	\]
	
	In beiden Fällen darf die Variable \(a\) nicht in \(P(x)\) als freie Variable vorkommen. Diese Einschränkung verhindert die Bildung von selbstbezüglichen Mengen und vermeidet Paradoxien wie das Russell-Paradoxon.
	
	\section{Einführung neuer Symbole und Inferenzregeln}
	
	In der formalen Logik ist es üblich, neue Symbole durch Äquivalenzen einzuführen. Bei der Einführung eines neuen Symbols \(S\) über eine Äquivalenz, z.B. \(A(S) \leftrightarrow P\), wobei \(P\) eine Aussage ist, die bereits in einem logischen System definiert ist, können zwei neue Inferenzregeln gewonnen werden: eine Einführungsregel (\(S I\)) und eine Eliminationsregel (\(S E\)).
	
	Die Einführungsregel ermöglicht die Verwendung des neuen Symbols in einer Beweiszeile, wenn die rechte Seite der Äquivalenz gegeben ist. In diesem Fall, wenn \(P\) in einer Beweiszeile gegeben ist, kann \(A(S)\) gefolgert werden. Die Einführungsregel könnte wie folgt aussehen:
	
	\[
	\begin{array}{lll}
		1 & P & \\
		& A(S) & S I \, (1) \\
	\end{array}
	\]
	
	Die Eliminationsregel ermöglicht die Verwendung der rechten Seite der Äquivalenz in einer Beweiszeile, wenn das neue Symbol gegeben ist. In diesem Fall, wenn \(A(S)\) gegeben ist, kann \(P\) gefolgert werden. Die Eliminationsregel könnte wie folgt aussehen:
	
	\[
	\begin{array}{lll}
		1 & A(S) & \\
		& P & S E \, (1) \\
	\end{array}
	\]
	
	Dieses Verfahren kann auf beliebige neue Symbole angewendet werden. Es ist wichtig zu beachten, dass die neuen Inferenzregeln konsistent mit den bestehenden Regeln und Axiomen sein sollten, um die Konsistenz des logischen Systems zu gewährleisten.


	
	\section{Zusammenfassung der Regeln der Aussagenlogik und Prädikatenlogik}
	
	\subsection{Aussagenlogik}
	\subsubsection{Regeln für die Konjunktion}
	\[
	\begin{array}{llll}
		1 & (1) \, p & A & \\
		2 & (2) \, q & A & \\
		1,2 & (3) \, p \land q & 1,2 \, \land I & \\
	\end{array}
	\]
	\[
	\begin{array}{llll}
		1 & (1) \, p \land q & A & \\
		1 & (2) \, p & 1 \, \land E1 & \\
		1 & (3) \, q & 1 \, \land E2 & \\
	\end{array}
	\]
	
	\subsubsection{Regeln für die Disjunktion}
	\[
	\begin{array}{llll}
		1 & (1) & p & A \\
		1 & (2) & p \lor q & \lor I1 \, (1) \\
	\end{array}
	\]
	\[
	\begin{array}{llll}
		1 & (1) & q & A \\
		1 & (2) & p \lor q & \lor I2 \, (1) \\
	\end{array}
	\]
	\[
	\begin{array}{llll}
		1 & (1) & p \lor q & A \\
		2 & (2) & p & A \\
		2 & (3) & r & ... \\
		3 & (4) & q & A \\
		3 & (5) & r & ... \\
		1 & (6) & r & \lor E \, (1,2,3,4,5) \\
	\end{array}
	\]
	
	\subsubsection{Regeln für die Implikation}
	\[
	\begin{array}{llll}
		1 & (1) & p & A \\
		1 & (2) & q & ... \\
		& (3) & p \rightarrow q & \rightarrow I \, (1,2) \\
	\end{array}
	\]
	\[
	\begin{array}{llll}
		1 & (1) & p \rightarrow q & A \\
		2 & (2) & p & A \\
		1,2 & (3) & q & \rightarrow E \, (1,2) \\
	\end{array}
	\]
	
	\subsubsection{Regeln für die Äquivalenz}
	
		\[
	\begin{array}{llll}
		1 & (1) & p \rightarrow q & A \\
		2 & (2) & q \rightarrow p & A \\
		1,2 & (3) & p \Leftrightarrow q & \Leftrightarrow I \, (1,2) \\
	\end{array}
	\]
	
	\[
	\begin{array}{llll}
		1 & (1) & p \Leftrightarrow q & A \\
		1 & (2) & p \rightarrow q & \Leftrightarrow E1 \, (1) \\
		1 & (3) & q \rightarrow p & \Leftrightarrow E2 \, (1) \\
	\end{array}
	\]

	
	\subsubsection{Regeln für die Negation}
	\[
	\begin{array}{llll}
		1 & (1) & p & A \\
		1 & (2) & \bot & ... \\
		& (3) & \neg p & \neg I \, (1,2) \\
	\end{array}
	\]
	\[
	\begin{array}{llll}
		1 & (1) & p & ... \\
		2 & (2) & \neg p & ... \\
		1,2 & (3) & \bot & \bot I \, (1,2) \\
	\end{array}
	\]
	
	\subsubsection{Regel für die doppelte Negation}
	
	\[
	\begin{array}{llll}
		1 & (1) & \neg \neg p & A \\
		1 & (2) & p & \neg \neg E \, (1) \\
	\end{array}
	\]
	
	\subsection{Prädikatenlogik}
	\subsubsection{Regeln für den Allquantor}
	\[
	\begin{array}{llll}
		1 & (1) & P(x) & ... \\
		& (2) & \forall x, P(x) & \forall I \, (1) \\
	\end{array}
	\]
	Dabei darf \(x\) in den Annahmen, aus denen \(P(x)\) abgeleitet wird, nicht vorkommen.
	\[
	\begin{array}{llll}
		1 & (1) & \forall x, P(x) & A \\
		1 & (2) & P(t) & \forall E \, (1) \\
	\end{array}
	\]
	
	\subsubsection{Regeln für den Existenzquantor}
	\[
	\begin{array}{llll}
		1 & (1) & P(t) & ... \\
		1 & (2) & \exists x, P(x) & \exists I \, (1) \\
	\end{array}
	\]
	\[
	\begin{array}{llll}
		1 & (1) & \exists x, P(x) & A \\
		2 & (2) & P(y) & ... \\
		2 & (3) & Q & ... \\
		1 & (4) & Q & \exists E \, (1,2) \\
	\end{array}
	\]
	\(y\) ist eine Variable, die in den bisherigen Schritten des Beweises noch nicht verwendet wurde
	\subsubsection{Regeln für das Identitätssymbol}
	
	\[
	\begin{array}{lll}
		(1) & t = t & =I \\
	\end{array}
	\]
	
	\[
	\begin{array}{llll}
		1 & (1) & t = u & A \\
		2 & (2) & P(t) & A \\
		1,2 & (3) & P(u) & =E \, (1,2) \\
	\end{array}
	\]
	
	\subsubsection{Regeln für das Element-Symbol}
	
	\[
	\begin{array}{llll}
		1 & (1) & P(a) & A \\
		& (2) & a \in \{x | P(x)\} & \in I \, (1) \\
	\end{array}
	\]
	
	\[
	\begin{array}{llll}
		1 & (1) & a \in \{x | P(x)\} & A \\
		& (2) & P(a) & \in E \, (1) \\
	\end{array}
	\]
	
	In beiden Fällen darf die Variable \(a\) nicht in \(P(x)\) als freie Variable vorkommen.
	
	\subsection{Einführung neuer Symbole und Inferenzregeln}
	
	Wenn ein neues Symbol \(S\) über eine Äquivalenz eingeführt wird, z.B. \(A(S) \leftrightarrow P\), wobei \(P\) eine Aussage ist, die bereits in einem logischen System definiert ist, können zwei neue Inferenzregeln gewonnen werden: eine Einführungsregel (\(S I\)) und eine Eliminationsregel (\(S E\)).
	
	
	\[
	\begin{array}{lll}
		1 & P & \\
		& A(S) & S I \, (1) \\
	\end{array}
	\]
	
	\[
	\begin{array}{lll}
		1 & A(S) & \\
		& P & S E \, (1) \\
	\end{array}
	\]
	
	
	
	
	
	\chapter{Grundlegende Beweisprinzipien}
	
	\section{Argumente}
	
	Ein Argument in der Logik besteht aus einer Reihe von Aussagen, die als Prämissen bezeichnet werden, und einer Aussage, die als Schlussfolgerung bezeichnet wird. Die Prämissen sollen die Schlussfolgerung unterstützen oder begründen. 
	
	Formal kann ein Argument als geordnetes Paar \((\Gamma, \phi)\) definiert werden, wobei \(\Gamma\) eine Menge von Aussagen (die Prämissen) und \(\phi\) eine einzelne Aussage (die Schlussfolgerung) ist. 
	
	In der symbolischen Logik werden Argumente oft in der Form "`\(\Gamma \vdash \phi\)"' dargestellt, wobei \(\vdash\) das Symbol für "`führt zu"' ist. Die Interpretation dieser symbolischen Darstellung ist, dass wenn alle Aussagen in \(\Gamma\) wahr sind, dann muss auch \(\phi\) wahr sein. 
	
	Wenn \(\Gamma\) nur aus einem Element \(\psi\) besteht, können wir auch die Äquivalenz "`\(\psi \mirroredvdash \vdash \phi\)"' verwenden, wobei \(\mirroredvdash\) das Symbol für "`führt zu"' in umgekehrter Richtung ist. Dies bedeutet, dass wenn \(\phi\) wahr ist, dann muss auch \(\psi\) wahr sein.
	
	Ein Argument \((\Gamma, \phi)\) wird als gültig bezeichnet, wenn es eine Ableitung der Schlussfolgerung \(\phi\) aus den Prämissen in \(\Gamma\) gemäß den Regeln des Kalküls des natürlichen Schließens gibt. Mit anderen Worten, es gibt eine Sequenz von Anwendungen der Einführungs- und Eliminierungsregeln, die von den Prämissen zu der Schlussfolgerung führt.
	
	\section{Beweise und Beweistabellen}
	Ein Beweis in diesem Kontext ist eine solche Sequenz von Anwendungen der Einführungs- und Eliminierungsregeln, die von den Prämissen eines Arguments zu seiner Schlussfolgerung führt. Ein Beweis zeigt, dass ein Argument gültig ist, indem er explizit demonstriert, wie die Schlussfolgerung aus den Prämissen abgeleitet werden kann.
	
	Ein Beweis wird oft in Form einer Beweistabelle dargestellt. Eine Beweistabelle ist eine tabellarische Darstellung eines Beweises, in der jede Zeile eine Anwendung einer Regel repräsentiert. Jede Zeile enthält vier Teile: eine Liste von Zeilennummern, die die Annahmen repräsentieren, von denen die Zeile abhängt, eine Zeilennummer, eine Aussage, die durch die Anwendung der Regel abgeleitet wird, und die verwendete Regel.
	
	Zum Beispiel betrachten Sie das folgende Argument in der Aussagenlogik:
	
	\[
	p \rightarrow q, p \vdash q
	\]
	
	Dieses Argument besteht aus zwei Prämissen, \(p \rightarrow q\) und \(p\), und einer Schlussfolgerung, \(q\). Die Interpretation dieses Arguments ist, dass wenn \(p \rightarrow q\) (wenn \(p\) dann \(q\)) wahr ist und \(p\) wahr ist, dann muss auch \(q\) wahr sein. Dies ist ein gültiges Argument in der Aussagenlogik, da es der Regel der Implikation (\(\rightarrow E\)) entspricht, die besagt, dass wenn wir eine Aussage der Form \(p \rightarrow q\) und die Aussage \(p\) haben, wir daraus die Aussage \(q\) ableiten können.
	
	Die Beweistabelle für dieses Argument sieht folgendermaßen aus:
	
	\[
	\begin{array}{llll}
		1 & (1) & p \rightarrow q & A \\
		2 & (2) & p & A \\
		1,2 & (3) & q & \rightarrow E \, (1,2) \\
	\end{array}
	\]
	
	In dieser Tabelle repräsentiert jede Zeile eine Anwendung einer Regel. Die erste Spalte listet die Zeilennummern der Annahmen auf, von denen die Zeile abhängt. Die zweite Spalte ist die Zeilennummer. Die dritte Spalte enthält die Aussage, die durch die Anwendung der Regel abgeleitet wird, und die vierte Spalte gibt die verwendete Regel an.

	
	\chapter{Beweise in der Logik}
	
	\section{Grundlegende Beweise}
	
	In diesem Abschnitt präsentieren wir Beweise für einige grundlegende Regeln der Aussagenlogik.
	
	\begin{theorem}[Modus Tollens (MT)]
		\(P \rightarrow Q, \neg Q \vdash \neg P\)
	\end{theorem}
	
	\begin{proof}
		Wir führen den Beweis mit den gegebenen Regeln der Aussagenlogik durch:
		
		\[
		\begin{array}{llll}
			1 & (1) & P \rightarrow Q & A \\
			2 & (2) & \neg Q & A \\
			3 & (3) & P & A \\
			1,3 & (4) & Q & \rightarrow E \, (1,3) \\
			1,2,3 & (5) & \bot & \bot I  \, (2,4) \\
			1,2 & (6) & \neg P & \neg I \, (3,5) \\
		\end{array}
		\]
	\end{proof}

	\begin{theorem}[Gesetz des ausgeschlossenen Dritten($P \lor \neg P$)]
		\(\vdash P \lor \neg P\)
	\end{theorem}
	
	\begin{proof}
		\[
		\begin{array}{llll}
			1 & (1) & \neg(P \lor \neg P) & A \\
			2 & (2) & P & A \\
			2 & (3) & P \lor \neg P & \lor I1 \, (2) \\
			1,2 & (4) & \bot & \bot I \, (1,3) \\
			1 & (5) & \neg P & \neg I \, (2,4) \\
			5 & (6) & P \lor \neg P & \lor I2 \, (5) \\
			1,5 & (7) & \bot & \bot I \, (1,6) \\
			& (8) & P \lor \neg P & \neg E \, (1,7) \\
		\end{array}
		\]
	\end{proof}

	\begin{theorem}[De Morgan 1]
		\(\neg(P \land Q) \mirroredvdash \vdash \neg P \lor \neg Q\)
	\end{theorem}
	
	\begin{proof}
		\(\vdash:\)
		\[
		\begin{array}{llll}
			1 & (1) & \neg(P \land Q) & A \\
			2 & (2) & P \lor \neg P & P \lor \neg P \\
			3 & (3) & P & A \\
			4 & (4) & Q & A \\
			3,4 & (5) & P \land Q & \land I \, (3,4) \\
			1,3,4 & (6) & \bot & \bot I \, (1,5) \\
			1,3 & (7) & \neg Q & \neg I \, (4,6) \\
			3 & (8) & \neg P \lor \neg Q & \lor I2 \, (7) \\
			9 & (9) & \neg P & A \\
			9 & (10) & \neg P \lor \neg Q & \lor I1 \, (9) \\
			1 & (11) & \neg P \lor \neg Q & \lor E \, (2,3,8,9,10) 
		\end{array}
		\]
		
		\(\mirroredvdash:\)
		
		\[
		\begin{array}{llll}
			1 & (1) & \neg P \lor \neg Q & A \\
			2 & (2) & P \land Q & A \\
			2 & (3) & P & \land E1 \, (2) \\
			2 & (4) & Q & \land E2 \, (2) \\
			5 & (5) & P & A \\
			2,5 & (6) & \bot & \bot I \, (3,5) \\
			2 & (7) & \neg (P \land Q) & \neg I \, (2,6) \\
			8 & (8) & \neg Q & A \\
			2,8 & (9) & \bot & \bot I \, (4,8) \\
			2 & (10) & \neg (P \land Q) & \neg I \, (2,9) \\
			1 & (11) & \neg (P \land Q) & \lor E \, (1,5,7,8,10) 
		\end{array}
	\]
	\end{proof}

		\begin{theorem}[De Morgan 2]
		\(\neg(P \lor Q) \mirroredvdash \vdash \neg P \land \neg Q\)
	\end{theorem}
	\begin{proof}
		\(\vdash:\)
		\[
		\begin{array}{llll}
			1 & (1) & \neg(P \lor Q) & A \\
			2 & (2) & P & A \\
			2 & (3) & P \lor Q & \lor I1 \, (2) \\
			1,2 & (4) & \bot & \bot I \, (1,3) \\
			1 & (5) & \neg P & \neg I \, (2,4) \\
			6 & (6) & Q & A \\
			6 & (7) & P \lor Q & \lor I2 \, (6) \\
			1,6 & (8) & \bot & \bot I \, (1,7) \\
			1 & (9) & \neg Q & \neg I \, (6,8) \\
			1 & (10) & \neg P \land \neg Q & \land I \, (5,9) \\
		\end{array}
		\]
		
		\(\mirroredvdash:\)
		\[
		\begin{array}{llll}
			1 & (1) & \neg P \land \neg Q & A \\
			1 & (2) & \neg P & \land E1 \, (1) \\
			1 & (3) & \neg Q & \land E2 \, (1) \\
			4 & (4) & P \lor Q & A \\
			5 & (5) & P & A \\
			1,5 & (6) & \bot & \bot I \, (2,5) \\
			1 & (7) & \neg (P \lor Q) & \neg I \, (4,6) \\
			8 & (8) & Q & A \\
			1,8 & (9) & \bot & \bot I \, (3,8) \\
			1 & (10) & \neg (P \lor Q) & \neg I \, (4,9) \\
			1 & (11) & \neg (P \lor Q) & \lor E \, (4,5,7,8,10) \\
		\end{array}
		\]
	\end{proof}

Entschuldigen Sie bitte den Fehler. Hier ist das Argument und der Beweis in LaTeX-Form:

latex

	\begin{theorem}[Distributivgesetz 1]
		\(P \land (Q\lor R) \mirroredvdash \vdash  (P \land Q) \lor (P\land R)\)
	\end{theorem}
	
	\begin{proof}
		\(\vdash:\)
		\[
		\begin{array}{llll}
			1 & (1) & P \land (Q\lor R) & A \\
			1 & (2) & P & \land E1 \, (1) \\
			1 & (3) & Q\lor R & \land E2 \, (1) \\
			4 & (4) & Q & A \\
			1,4 & (5) & P \land Q & \land I \, (2,4) \\
			1,4 & (6) & (P \land Q) \lor (P\land R) & \lor I1 \, (5) \\
			7 & (7) & R & A \\
			1,7 & (8) & P \land R & \land I \, (2,7) \\
			1,7 & (9) & (P \land Q) \lor (P\land R) & \lor I2 \, (8) \\
			1 & (10) & (P \land Q) \lor (P\land R) & \lor E \, (3,4,6,7,9) \\
		\end{array}
		\]
		
		\(\mirroredvdash:\)
		
		\[
		\begin{array}{llll}
			1 & (1) & (P \land Q) \lor (P\land R) & A \\
			2 & (2) & P \land Q & A \\
			2 & (3) & P & \land E1 \, (2) \\
			2 & (4) & Q & \land E2 \, (2) \\
			2 & (5) & Q \lor R & \lor I1 \, (4) \\
			2 & (6) & P \land (Q \lor R) & \land I \, (3,5) \\
			7 & (7) & P \land R & A \\
			7 & (8) & P & \land E1 \, (7) \\
			7 & (9) & R & \land E2 \, (7) \\
			7 & (10) & Q \lor R & \lor I2 \, (9) \\
			7 & (11) & P \land (Q \lor R) & \land I \, (8,10) \\
			1 & (12) & P \land (Q \lor R) & \lor E \, (1,2,6,7,11) 
		\end{array}
		\]
	\end{proof}

	\begin{theorem}[Distributivgesetz 2]
		\(P \lor (Q\land R) \mirroredvdash \vdash  (P \lor Q) \land (P\lor R)\)
	\end{theorem}
	
	\begin{proof}
		\(\vdash:\)
		\[
		\begin{array}{llll}
			1 & (1) & P \lor (Q \land R) & A \\
			2 & (2) & P & A \\
			2 & (3) & P \lor Q & \lor I1 \, (2) \\
			2 & (4) & P \lor R & \lor I1 \, (2) \\
			2 & (5) & (P \lor Q) \land (P \lor R) & \land I \, (3,4) \\
			6 & (6) & Q \land R & A \\
			6 & (7) & Q & \land E1 \, (6) \\
			6 & (8) & R & \land E2 \, (6) \\
			6 & (9) & P \lor Q & \lor I2 \, (7) \\
			6 & (10) & P \lor R & \lor I2 \, (8) \\
			6 & (11) & (P \lor Q) \land (P \lor R) & \land I \, (9,10) \\
			1 & (12) & (P \lor Q) \land (P \lor R) & \lor E \, (1,2,5,6,11) \\
		\end{array}
		\]
		
		\(\mirroredvdash:\)
		
		\[
	\begin{array}{llll}
		1 & (1) & (P \lor Q) \land (P \lor R) & A \\
		1 & (2) & P \lor Q & \land E1 \, (1) \\
		1 & (3) & P \lor R & \land E2 \, (1) \\
		4 & (4) & P & A \\
		4 & (5) & P \lor (Q \land R) & \lor I1 \, (4) \\
		6 & (6) & Q & A \\
		7 & (7) & R & A \\
		6,7 & (8) & Q \land R & \land I \, (6,7) \\
		6,7 & (9) & P \lor (Q \land R) & \lor I2 \, (8) \\
		1,7 & (10) & P \lor (Q \land R) & \lor E \, (2,4,5,6,9) \\
		1 & (11) & P \lor (Q \land R) & \lor E \, (3,4,5,7,10) \\
	\end{array}
		\]
	\end{proof}
	
	\section{Äquivalenzbeweise}
	
	In diesem Kapitel untersuchen wir Beweise, die sich auf die Äquivalenz von Aussagen konzentrieren. Wir beginnen mit einem grundlegenden Theorem, das die Äquivalenz der Negation in der Prädikatenlogik zeigt.
	
	\begin{theorem}[Äquivalenz der Negation (Äqv-Neg)]
		\(\forall x(P(x) \leftrightarrow Q(x)) \mirroredvdash \vdash \forall x(\neg P(x) \leftrightarrow \neg Q(x))\)
	\end{theorem}
	
	\begin{proof}
		\(\vdash:\)
		\[
		\begin{array}{llll}
			1 & (1) & \forall x (P(x) \leftrightarrow Q(x)) & A \\
			2 & (2) & P(a) \leftrightarrow Q(a) & \forall E \, (1) \\
			3 & (3) & P(a) \rightarrow Q(a) & \leftrightarrow E1 \, (2) \\
			4 & (4) & Q(a) \rightarrow P(a) & \leftrightarrow E2 \, (2) \\
			5 & (5) & \neg Q(a) & A \\
			6 & (6) & \neg P(a) & MT \, (3,5) \\
			7 & (7) & \neg P(a) \rightarrow \neg Q(a) & \rightarrow I \, (5,6) \\
			8 & (8) & \neg P(a) & A \\
			9 & (9) & \neg Q(a) & MT \, (4,8) \\
			10 & (10) & \neg Q(a) \rightarrow \neg P(a) & \rightarrow I \, (8,9) \\
			11 & (11) & \neg P(a) \leftrightarrow \neg Q(a) & \leftrightarrow I \, (7,10) \\
			12 & (12) & \forall x (\neg P(x) \leftrightarrow \neg Q(x)) & \forall I \, (11) \\
		\end{array}
		\]
		
		\(\mirroredvdash:\)
		
		\[
		\begin{array}{llll}
			1 & (1) & \forall x (\neg P(x) \leftrightarrow \neg Q(x)) & A \\
			2 & (2) & \neg P(a) \leftrightarrow \neg Q(a) & \forall E \, (1) \\
			3 & (3) & \neg P(a) \rightarrow \neg Q(a) & \leftrightarrow E1 \, (2) \\
			4 & (4) & \neg Q(a) \rightarrow \neg P(a) & \leftrightarrow E2 \, (2) \\
			5 & (5) & Q(a) & A \\
			6 & (6) & P(a) & MT \, (3,5) \\
			7 & (7) & P(a) \rightarrow Q(a) & \rightarrow I \, (5,6) \\
			8 & (8) & P(a) & A \\
			9 & (9) & Q(a) & MT \, (4,8) \\
			10 & (10) & Q(a) \rightarrow P(a) & \rightarrow I \, (8,9) \\
			11 & (11) & P(a) \leftrightarrow Q(a) & \leftrightarrow I \, (7,10) \\
			12 & (12) & \forall x (P(x) \leftrightarrow Q(x)) & \forall I \, (11) \\
		\end{array}
		\]
	\end{proof}

	\begin{theorem}[Äquivalenz zu Disjunktion von Konjunktionen]
		\(P \leftrightarrow Q \mirroredvdash \vdash  (P \land Q) \lor (\neg P\land \neg Q)\)
	\end{theorem}
	
	\begin{proof}
		\(\vdash:\)
	\[
\begin{array}{llll}
	1 & (1) & P \leftrightarrow Q & A \\
	1 & (2) & P \rightarrow Q & \leftrightarrow E1 \, (1) \\
	1 & (3) & Q \rightarrow P & \leftrightarrow E2 \, (1) \\
	4 & (4) & P \lor \neg P & P \lor \neg P \\
	5 & (5) & P & A \\
	1,5 & (6) & Q & \rightarrow E \, (2,5) \\
	1,5 & (7) & P \land Q & \land I \, (5,6) \\
	1,5 & (8) & (P \land Q) \lor (\neg P\land \neg Q) & \lor I1 \, (7) \\
	9 & (9) & \neg P & A \\
	1,9 & (10) & \neg Q & MT \, (3,9) \\
	1,9 & (11) & \neg P \land \neg Q & \land I \, (9,10) \\
	1,9 & (12) & (P \land Q) \lor (\neg P\land \neg Q) & \lor I2 \, (11) \\
	1 & (13) & (P \land Q) \lor (\neg P\land \neg Q) & \lor E \, (4,5,8,9,12) \\
\end{array}
\]
		
		\(\mirroredvdash:\)
		
\[
\begin{array}{llll}
	1 & (1) & (P \land Q) \lor (\neg P\land \neg Q) & A \\
	2 & (2) & P \land Q & A \\
	2 & (3) & P & \land E1 \, (2) \\
	2 & (4) & Q & \land E2 \, (2) \\
	2 & (5) & P \rightarrow Q & \rightarrow I \, (3,4) \\
	2 & (6) & Q \rightarrow P & \rightarrow I \, (4,3) \\
	2 & (7) & P \leftrightarrow Q & \leftrightarrow I \, (5,6) \\
	8 & (8) & \neg P \land \neg Q & A \\
	8 & (9) & \neg P & \land E1 \, (8) \\
	8 & (10) & \neg Q & \land E2 \, (8) \\
	8 & (11) & P \rightarrow Q & \rightarrow I \, (9,10) \\
	8 & (12) & Q \rightarrow P & \rightarrow I \, (10,9) \\
	8 & (13) & P \leftrightarrow Q & \leftrightarrow I \, (11,12) \\
	1 & (14) & P \leftrightarrow Q & \lor E \, (1,2,7,8,13) \\
\end{array}
\]
	\end{proof}

	\chapter*{Zusammenfassung der bewiesenen Sätze}
	
	In diesem Kapitel fassen wir die bewiesenen Sätze aus dem vorherigen Kapitel zusammen.
	
	\begin{itemize}
		\item \textbf{Modus Tollens (MT):} \(P \rightarrow Q, \neg Q \vdash \neg P\)
		\item \textbf{Gesetz des ausgeschlossenen Dritten($P \lor \neg P$):} \(\vdash P \lor \neg P\)
		\item \textbf{De Morgan 1:} \(\neg(P \land Q) \mirroredvdash \vdash \neg P \lor \neg Q\)
		\item \textbf{De Morgan 2:} \(\neg(P \lor Q) \mirroredvdash \vdash \neg P \land \neg Q\)
		\item \textbf{Äquivalenz der Negation (Äqv-Neg):} \(\forall x(P(x) \leftrightarrow Q(x)) \mirroredvdash \vdash \forall x(\neg P(x) \leftrightarrow \neg Q(x))\)
	\end{itemize}
	
	Diese Sätze bilden die Grundlage für viele weitere Beweise in der Logik. Sie sind grundlegende Werkzeuge, die in vielen verschiedenen Kontexten angewendet werden können.
	
		
	\chapter{Mengenlehre}
	
	Die Mengenlehre ist ein fundamentaler Teil der Mathematik, der die Grundlage für viele andere Bereiche bildet. In diesem Kapitel werden wir die Zermelo-Fraenkel (ZF) Axiome der Mengenlehre einführen und diskutieren.
	
	\section{Das Extensionalitätsaxiom}
	
	Das erste Axiom, das wir betrachten, ist das Extensionalitätsaxiom (Ext). Es besagt, dass zwei Mengen gleich sind, wenn sie genau die gleichen Elemente haben. Formal ausgedrückt: 
	
	\[
	\forall A \forall B (A = B \leftrightarrow \forall x (x \in A \leftrightarrow x \in B))
	\]
	
	Dieses Axiom ist fundamental für die Definition von Gleichheit in der Mengenlehre.
	
	\section{Definition der Teilmenge und Beweis der Äquivalenz}
	
	\begin{definition}[Teilmenge]
		Für zwei Mengen A und B, sagen wir, dass A eine Teilmenge von B ist (geschrieben als \(A \subseteq B\)), wenn jedes Element von A auch ein Element von B ist. Formal ausgedrückt: 
		\[
		A \subseteq B \leftrightarrow \forall x (x \in A \rightarrow x \in B).
		\]
	\end{definition}
	
	Unter Verwendung dieser Definition und der gegebenen Regeln der Aussagenlogik und Prädikatenlogik können wir das folgende Argument beweisen: 
	\[
	A \subseteq B, B \subseteq A, \forall A \forall B (A = B \leftrightarrow \forall x (x \in A \leftrightarrow x \in B)) \vdash A = B 
	\]
	\begin{proof}
	\[
	\begin{array}{llll}
		1 & (1) & A \subseteq B & A \\
		2 & (2) & B \subseteq A & A \\
		3 & (3) & \forall A \forall B (A = B \leftrightarrow \forall x (x \in A \leftrightarrow x \in B)) & Ext \\
		4 & (4) & A = B \leftrightarrow \forall x (x \in A \leftrightarrow x \in B) & \forall E \, (3) \\
		5 & (5) & \forall x (x \in A \rightarrow x \in B) & \subseteq E \, (1) \\
		6 & (6) & \forall x (x \in B \rightarrow x \in A) & \subseteq E \, (2) \\
		7 & (7) & \forall x (x \in A \leftrightarrow x \in B) & \leftrightarrow I \, (5,6) \\
		8 & (8) & A = B & \leftrightarrow E \, (4,7) \\
	\end{array}
	\]
	\end{proof}

	\section{Das Axiom der leeren Menge}
	
	Das Axiom der leeren Menge ($\emptyset$) in der Zermelo-Fraenkel Mengenlehre besagt, dass es eine Menge gibt, die keine Elemente enthält. Formal ausgedrückt:
	\[
	\exists O \forall x (x \notin O)
	\]
	Dieses Axiom garantiert die Existenz der leeren Menge, die wir oft mit $\emptyset$ bezeichnen.
	
	\subsection{Die Eindeutigkeit der leeren Menge}
	
	Um zu zeigen, dass die leere Menge eindeutig bestimmt ist, können wir das Extensionalitätsaxiom verwenden. Angenommen, es gibt zwei leere Mengen $O_1$ und $O_2$. Nach dem Extensionalitätsaxiom sind diese beiden Mengen gleich, wenn sie die gleichen Elemente haben. Da beide Mengen keine Elemente haben, müssen sie gleich sein. Daher ist die leere Menge eindeutig.
	
	\begin{theorem}[Eindeutigkeit der leeren Menge]
		Es gibt nur eine leere Menge, das heißt:
		\[
		\forall O_1 \forall O_2 \left( \left( \forall x (x \notin O_1) \land \forall x (x \notin O_2) \right) \vdash \left( O_1 = O_2 \right) \right)
		\]
	\end{theorem}
	
	\begin{proof}
		\[
		\begin{array}{llll}
			1 & (1) & \forall x (x \notin O_1) & \text{$\emptyset$} \\
			2 & (2) & \forall x (x \notin O_2) & \text{$\emptyset$} \\
			3 & (3) & \forall A \forall B (A = B \leftrightarrow \forall x (x \in A \leftrightarrow x \in B)) & \text{Ext} \\
			4 & (4) & O_1 = O_2 \leftrightarrow \forall x (x \in O_1 \leftrightarrow x \in O_2) & \forall E \, (3) \\
			5 & (5) & \forall x (x \in O_1 \leftrightarrow x \in O_2) & \leftrightarrow I \, (1,2) \\
			6 & (6) & O_1 = O_2 \leftrightarrow \forall x (x \in O_1 \leftrightarrow x \in O_2) & \leftrightarrow E \, (4,5) \\
		\end{array}
		\]
	\end{proof}
	\begin{remark}
		In diesem Beweis beginnen wir direkt mit den Aussagen \(\forall x (x \notin O_1)\) und \(\forall x (x \notin O_2)\), die besagen, dass \(O_1\) und \(O_2\) beide leer sind. Wir könnten auch mit der allgemeineren Annahme \(\forall O_1 \forall O_2 \left( \forall x (x \notin O_1) \land \forall x (x \notin O_2) \right)\) beginnen und dann die Regeln \(\forall E\) und \(\land E\) anwenden, um diese Aussagen zu erhalten. Wir überspringen jedoch diese Schritte, um die Übersichtlichkeit zu erhöhen und uns auf die wesentlichen Teile des Beweises zu konzentrieren.
	\end{remark}
	\begin{remark}
		Das Symbol \(\emptyset\) wird oft verwendet, um die leere Menge zu repräsentieren. Es stammt aus der skandinavischen Schreibweise des Buchstabens "`O"' und wurde von den Mathematikern André Weil und Bourbaki eingeführt. Es ist wichtig zu beachten, dass \(\emptyset\) nur ein Symbol ist und nicht als eine Zahl oder ein anderes mathematisches Objekt betrachtet werden sollte. In der Mengenlehre repräsentiert es speziell eine Menge, die keine Elemente enthält.
	\end{remark}


	
	
	\chapter{Mengenlehre}	
	
	\section{Einführung in die Mengenlehre}
	
	Die Mengenlehre ist ein grundlegender Zweig der Mathematik, der die Konzepte von Mengen und ihren Beziehungen zu Elementen und anderen Mengen untersucht. Sie wurde im späten 19. und frühen 20. Jahrhundert von Mathematikern wie Georg Cantor und Richard Dedekind entwickelt, um ein solides Fundament für die Mathematik zu schaffen und Widersprüche und Paradoxa zu beseitigen, die in den damaligen mathematischen Theorien auftraten.
	
	In diesem Buch werden wir die Zermelo-Fraenkel-Mengenlehre (ZF) verwenden, die eine axiomatische Grundlage für die Mengenlehre bietet. Die Axiome der ZF-Mengenlehre legen die Regeln für die Bildung und Manipulation von Mengen fest und ermöglichen die Untersuchung der grundlegenden Eigenschaften von Mengen und ihren Beziehungen zu Elementen.
	
	Wir beginnen mit der Definition grundlegender Mengenoperationen, wie die leere Menge, die Vereinigung, den Durchschnitt und die Differenz. Diese Operationen sind essentiell für das Verständnis der Mengenlehre und werden in den folgenden Axiomen und Definitionen verwendet.
	
	Anschließend präsentieren wir die Axiome der Zermelo-Fraenkel-Mengenlehre, die die Grundlage für unsere Untersuchung der Mathematik bilden. Mit diesen Axiomen können wir die grundlegenden Strukturen und Prinzipien der Mengenlehre entwickeln, wie zum Beispiel die Einführung von Zahlen, arithmetischen Operationen und grundlegenden Funktionen.
	
	Im Laufe des Buches werden wir die Mengenlehre verwenden, um die verschiedenen Zweige der Mathematik, wie Algebra, Analysis und Topologie, systematisch zu entwickeln. Die Mengenlehre ist eine mächtige und vielseitige Sprache, die uns erlaubt, die grundlegenden Prinzipien der Mathematik klar und präzise zu formulieren und ein tiefes Verständnis der Struktur und Logik der mathematischen Theorien zu erlangen.
	
	
	\section{Element-Symbol}
	% Hier kommt der Text zum Element-Symbol.
	
	Das Elementsymbol, oft dargestellt durch das Symbol \(\in\), wird in der Mengenlehre verwendet, um die Zugehörigkeit eines Elements zu einer Menge auszudrücken. Im Kalkül des natürlichen Schließens gibt es zwei grundlegende Regeln für das Elementsymbol: die Einführungs- und die Eliminierungsregel.
	
	Die Einführungsregel für das Elementsymbol (\(\in I\)) besagt, dass wenn wir eine Aussage der Form \(P(a)\) haben, wir daraus die Aussage \(a \in \{x | P(x)\}\) ableiten können, vorausgesetzt, die Variable \(a\) kommt nicht in \(P(x)\) als freie Variable vor.
	
	\[
	\begin{array}{llll}
		1 & (1) & P(a) & A \\
		& (2) & a \in \{x | P(x)\} & \in I \, (1) \\
	\end{array}
	\]
	
	Die Eliminierungsregel für das Elementsymbol (\(\in E\)) besagt, dass wenn wir eine Aussage der Form \(a \in \{x | P(x)\}\) haben, wir daraus die Aussage \(P(a)\) ableiten können.
	
	\[
	\begin{array}{llll}
		1 & (1) & a \in \{x | P(x)\} & A \\
		& (2) & P(a) & \in E \, (1) \\
	\end{array}
	\]
	
	In beiden Fällen darf die Variable \(a\) nicht in \(P(x)\) als freie Variable vorkommen. Diese Einschränkung verhindert die Bildung von selbstbezüglichen Mengen und vermeidet Paradoxien wie das Russell-Paradoxon.
		
	
	\section{Grundlegende Mengenoperationen}
	
	In diesem Abschnitt definieren wir einige grundlegende Mengenoperationen, die wir in den folgenden Axiomen verwenden werden.
	
	\subsection{Leere Menge}
	
	\textbf{Leere Menge} ($\emptyset$ oder $\varnothing$): Die Menge, die keine Elemente enthält.
	\begin{equation*}
		\forall x (\lnot(x \in \emptyset))
	\end{equation*}
	\begin{remark}
		Die leere Menge wird im folgenden auch mit dem Symbol $\{\}$ bezeichnet.
	\end{remark}
	
	\subsection{Teilmenge}
	
	\textbf{Teilmenge} ($A \subseteq B$): Die Menge $A$ ist eine Teilmenge von $B$, wenn jedes Element von $A$ auch ein Element von $B$ ist.
	\begin{equation*}
		A \subseteq B \iff \forall x(x \in A \Rightarrow x \in B)
	\end{equation*}

	\subsection{Gleichheit durch beidseitige Teilmengenbeziehung}
	
	\begin{theorem}[Gleichheit durch beidseitige Teilmengenbeziehung]
		Wenn eine Menge $A$ eine Teilmenge von $B$ ist und gleichzeitig $B$ eine Teilmenge von $A$, dann sind $A$ und $B$ gleich.
	\end{theorem}
	
	\begin{proof}
		Angenommen, $A \subseteq B$ und $B \subseteq A$. Gemäß der Definition der Teilmengenbeziehung bedeutet dies, dass jedes Element von $A$ ein Element von $B$ ist und jedes Element von $B$ ein Element von $A$ ist:
		
		\begin{equation*}
			\forall x(x \in A \Rightarrow x \in B) \quad \text{und} \quad \forall x(x \in B \Rightarrow x \in A)
		\end{equation*}
		
		Aus diesen beiden Aussagen können wir folgern, dass jedes Element, das in $A$ ist, auch in $B$ ist und umgekehrt:
		
		\begin{equation*}
			\forall x(x \in A \leftrightarrow x \in B)
		\end{equation*}
		
		Nach dem Axiom der Extensionalität, welches im nächsten Abschnitt eingeführt wird, sind zwei Mengen gleich, wenn sie dieselben Elemente enthalten. Daher folgt aus der oben gezeigten Aussage, dass $A = B$:
		
		\begin{equation*}
			\forall A , \forall B , ((\forall x , (x \in A \leftrightarrow x \in B)) \rightarrow A = B)
		\end{equation*}
	\end{proof}
	
	\subsection{Potenzmenge}
	
	\textbf{Potenzmenge} ($\mathcal{P}(A)$): Die Menge aller Teilmengen von $A$.
	\begin{equation*}
		\forall B (B \subseteq A \iff B \in \mathcal{P}(A))
	\end{equation*}



	\subsection{Vereinigung}
	
	\textbf{Vereinigung} ($A \cup B$): Die Menge, die alle Elemente aus den Mengen $A$ und $B$ enthält.
	\begin{equation*}
		\forall x (x \in (A \cup B) \leftrightarrow (x \in A \lor x \in B))
	\end{equation*}
	
	\subsection{Durchschnitt}
	
	\textbf{Durchschnitt} ($A \cap B$): Die Menge, die alle Elemente enthält, die sowohl in $A$ als auch in $B$ enthalten sind.
	\begin{equation*}
		\forall x (x \in (A \cap B) \leftrightarrow (x \in A \land x \in B))
	\end{equation*}
	
	\subsection{Differenz}
	
	\textbf{Differenz} ($A \setminus B$): Die Menge, die alle Elemente aus $A$ enthält, die nicht in $B$ enthalten sind.
	\begin{equation*}
		\forall x (x \in (A \setminus B) \leftrightarrow (x \in A \land \lnot(x \in B)))
	\end{equation*}
	
	\subsection{Eindeutigkeit der Mengenoperationen}
	
	\begin{remark}
		Die Eindeutigkeit der in diesem Abschnitt definierten Mengenoperationen (leere Menge, Potenzmenge, Vereinigung, Durchschnitt und Differenz) ergibt sich direkt aus dem \emph{Axiom der Extensionalität}. Dieses Axiom besagt, dass zwei Mengen gleich sind, wenn sie die gleichen Elemente enthalten. Da die Mengen, die durch diese Operationen entstehen, eindeutig durch die Elemente der beteiligten Mengen bestimmt sind, folgt ihre Eindeutigkeit aus dem Axiom der Extensionalität, welches im nächsten Abschnitt definiert wird. Zum Beispiel wird die Vereinigungsmenge von zwei Mengen A und B eindeutig durch die Elemente von A und B bestimmt (alle Elemente, die entweder in A oder in B oder in beiden enthalten sind), und es kann keine andere Vereinigungsmenge mit unterschiedlichen Elementen geben. Die Teilmenge hingegen ist keine (eindeutige) Mengenoperation, sondern eine Relation zwischen Mengen.
	\end{remark}

	\section{Axiome der Zermelo-Fraenkel-Mengenlehre (ZF)}

	\begin{enumerate}
		\item \textbf{Axiom der Extensionalität:} Zwei Mengen sind gleich, wenn sie dieselben Elemente enthalten.
		\begin{equation*}
			\forall A \, \forall B \, ((\forall x \, (x \in A \leftrightarrow x \in B)) \rightarrow A = B)
		\end{equation*}
		
		\item \textbf{Axiom der leeren Menge:} Es gibt eine Menge, die keine Elemente enthält.
		\begin{equation*}
			\exists A \, \forall x \, \lnot(x \in A)
		\end{equation*}
		\begin{remark}
			Das Element A ist wegen der Extensionalität eindeutig bestimmt und wird im folgenden mit $\emptyset$ bezeichnet.
		\end{remark}
		\item \textbf{Axiom der Paarmenge:} Zu je zwei Mengen gibt es eine Menge, die genau diese beiden Mengen als Elemente enthält.
		\begin{equation*}
			\forall a \, \forall b \, \exists A \, \forall x \, (x \in A \leftrightarrow (x = a \lor x = b))
		\end{equation*}
		
		\item \textbf{Axiom der Unionsmenge oder Axiom der Vereinigung:} Zu jeder Menge gibt es eine Menge, die alle Elemente der Mengen in der gegebenen Menge enthält.
		\begin{equation*}
			\forall A \, \exists B \, \forall x \, (x \in B \leftrightarrow \exists C \, (C \in A \land x \in C))
		\end{equation*}
		
		\item \textbf{Axiom der Potenzmenge:} Zu jeder Menge gibt es eine Menge, die alle Teilmengen der gegebenen Menge enthält.
		\begin{equation*}
			\forall A \, \exists B \, \forall C \, (C \subseteq A \rightarrow C \in B)
		\end{equation*}
		
		\item \textbf{Axiom der Unendlichkeit:} Es gibt eine unendliche Menge, die die leere Menge enthält und für jedes Element auch dessen Vereinigung mit der Einermenge, die nur dieses Element enthält, enthält.
		\begin{equation*}
			\exists A \, (\emptyset \in A \land \forall x \, (x \in A \rightarrow x \cup \{x\} \in A))
		\end{equation*}
		
		\item \textbf{Axiom der Regularität:} Jede nichtleere Menge enthält ein Element, das disjunkt zu ihr ist (d. h. deren Durchschnitt die leere Menge ist).
		\begin{equation*}
			\forall A \, (\lnot(A = \emptyset) \rightarrow \exists x \, (x \in A \land x \cap A = \emptyset))
		\end{equation*}
		\item \textbf{Axiom der Substitution (Aussonderung/Absonderung):} Für jede Menge und eine Eigenschaft, die von ihren Elementen abhängt, gibt es eine Menge, die genau diejenigen Elemente der gegebenen Menge enthält, die die Eigenschaft erfüllen.
		\begin{equation*}
			\forall A \, \forall P \, \exists B \, \forall x \, (x \in B \leftrightarrow (x \in A \land P(x)))
		\end{equation*}
	\end{enumerate}

	\section{Notation von Mengen mit geschweiften Klammern}
	
	In diesem Abschnitt definieren wir die Notation von Mengen mit geschweiften Klammern und stellen eine formale Definition mit Hilfe der Quantorenlogik vor.
	
	Die geschweifte Klammer-Notation ist eine Standardmethode, um Mengen auszudrücken. Eine Menge wird durch geschweifte Klammern dargestellt, die ihre Elemente umschließen. 
	
	Eine formale Definition der geschweiften Klammer-Notation mit Hilfe der Quantorenlogik kann wie folgt gegeben werden:
	
	\begin{definition}
		Sei $U$ eine Menge und $P(x)$ eine mathematische Aussage, die von der Variablen $x$ abhängt. Dann kann eine Menge $A$ mit der geschweiften Klammer-Notation als
		\begin{equation*}
			A = \{x \in U \mid P(x)\}
		\end{equation*}
		dargestellt werden, wobei $P(x)$ eine Bedingung für die Elemente der Menge $A$ beschreibt.
		
		Die Definition besagt, dass für alle Elemente $y$ aus der Menge $U$ gilt:
		\begin{equation*}
			y \in A \leftrightarrow (y \in U \land P(y))
		\end{equation*}
		Das bedeutet, dass ein Element $y$ genau dann in der Menge $A$ enthalten ist, wenn $y$ in $U$ enthalten ist und die Aussage $P(y)$ wahr ist.
	\end{definition}
	\begin{remark}
		Diese Definition und Notation folgen direkt aus dem Aussonderungsaxiom der Zermelo-Fraenkel-Mengenlehre. Das Aussonderungsaxiom besagt, dass wir aus einer bestehenden Menge $U$ eine Teilmenge $A$ auswählen können, indem wir eine bestimmte Eigenschaft $P(x)$ verwenden. Dieses Axiom gibt uns eine präzise Methode, um aus einer bestehenden Menge eine Teilmenge zu erstellen, indem wir eine bestimmte Bedingung oder Eigenschaft verwenden. Es ist wichtig zu beachten, dass das Aussonderungsaxiom uns nicht erlaubt, eine Menge "`aus dem Nichts"' zu erschaffen. Wir können nicht einfach sagen "`Lass uns die Menge aller Dinge, die $P(x)$ erfüllen, erstellen"', weil das zu Paradoxien führen kann. Stattdessen müssen wir immer von einer bereits existierenden Menge ausgehen und eine Teilmenge davon erstellen.
	\end{remark}
	

	\begin{example}
	Angenommen, wir haben die Menge $S = \{a, b, c, d, e\}$ und möchten die Teilmenge $A$ von $S$ definieren, die nur die Elemente enthält, die mit der Bedingung \glqq ist ein Vokal\grqq übereinstimmen. In diesem Fall können wir die geschweifte Klammer-Notation verwenden, um $A$ wie folgt auszudrücken:
	
	\begin{equation*}
		A = \{x \in S \mid x \text{ ist ein Vokal}\}
	\end{equation*}
	
	Da die Elemente $a$ und $e$ Vokale sind und zu $S$ gehören, ist die Menge $A$ gleich $\{a, e\}$. Beachten Sie, dass die Bedingung \glqq ist ein Vokal\grqq hier lediglich ein Beispiel ist, und je nach Kontext können verschiedene Bedingungen verwendet werden, um Mengen mit geschweiften Klammern auszudrücken.
	\end{example}
	
	Obwohl die geschweifte Klammer-Notation und das Aussonderungsaxiom uns die Möglichkeit geben, eine Vielzahl von Mengen zu definieren, gibt es dennoch Grenzen, was wir als Menge definieren können. Ein berühmtes Beispiel ist das sogenannte Russell'sche Paradoxon, benannt nach dem britischen Philosophen und Logiker Bertrand Russell.
	
	\begin{theorem}[Russell's Paradox]
		In der Zermelo-Fraenkel-Mengenlehre ist $R = \{x : x \not\in x\}$ nicht wohldefiniert und kann daher nicht als Menge betrachtet werden.
	\end{theorem}
	
	\begin{proof}
		Angenommen, $R$ wäre eine Menge. Betrachten wir die Frage, ob $R \in R$ ist. Es gibt zwei Möglichkeiten:
		
		\begin{itemize}
			\item Wenn $R \in R$, dann nach der Definition von $R$ muss $R \not\in R$ sein.
			\item Wenn $R \not\in R$, dann nach der Definition von $R$ muss $R \in R$ sein.
		\end{itemize}
		
		In beiden Fällen entsteht ein Widerspruch. Daher kann die angenommene Menge $R$ nicht existieren. Dies ist das Russell'sche Paradoxon, und es zeigt, dass $R = \{x : x \not\in x\}$ in der Zermelo-Fraenkel-Mengenlehre nicht als Menge definiert werden kann.
	\end{proof}
	
	Das Russell'sche Paradoxon ist ein wichtiges Beispiel dafür, warum wir sorgfältig sein müssen, wenn wir Mengen definieren. Es zeigt, dass wir nicht einfach jede Bedingung $P(x)$ verwenden können, um eine Menge zu definieren, ohne auf mögliche Paradoxien zu achten.
	
	\section{Kartesisches Produkt und symmetrische Differenz}
	
	In diesem Kapitel werden wir zwei wichtige Operationen in der Mengenlehre einführen: das kartesische Produkt und die symmetrische Differenz. Wir werden diese Operationen definieren und zeigen, dass sie wohldefiniert sind.
	
	\subsection{Kartesisches Produkt}
	
	Bevor wir das kartesische Produkt von zwei Mengen definieren, führen wir das Konzept des geordneten Paares ein.
	
	\begin{definition}
		Ein \textit{geordnetes Paar} $(a, b)$ ist definiert als die Menge $\{\{a\}, \{a, b\}\}$.
	\end{definition}
	
	\begin{theorem}
		Für jede Menge $a$ und jede Menge $b$ existiert eine Menge, die das geordnete Paar $(a, b)$ ist.
	\end{theorem}
	
	\begin{proof}
		Seien $a$ und $b$ Mengen. Nach dem Axiom der Paarmenge existiert eine Menge, die genau $a$ und $b$ als Elemente hat. Das heißt, es existiert eine Menge $\{a, b\}$.
		
		Nun wenden wir das Axiom der Paarmenge erneut an, dieses Mal auf $a$ und $\{a, b\}$. Also existiert eine Menge, die genau $a$ und $\{a, b\}$ als Elemente hat, das heißt, es existiert eine Menge $\{\{a\}, \{a, b\}\}$.
		
		Daher existiert für jede Menge $a$ und jede Menge $b$ eine Menge, die das geordnete Paar $(a, b)$ ist.
	\end{proof}
	
	Jetzt definieren wir das kartesische Produkt von zwei Mengen $A$ und $B$, geschrieben als $A \times B$, als die Menge aller geordneten Paare $(a, b)$, wobei $a \in A$ und $b \in B$. 
	
	\begin{definition}
		Das kartesische Produkt von zwei Mengen $A$ und $B$ ist definiert als
		\[
		A \times B = \{ (a, b) : a \in A \land b \in B \}.
		\]
	\end{definition}
	
	Um die Wohldefiniertheit des kartesischen Produkts zu zeigen, müssen wir beweisen, dass für jede Menge $A$ und jede Menge $B$ eine Menge existiert, die $A \times B$ ist. 
	
	
	
	\begin{theorem}
		Für jede Menge $A$ und jede Menge $B$ existiert eine Menge $C$ mit
		\[
		C = \{ (a, b) : a \in A \land b \in B \}.
		\]
	\end{theorem}

	\begin{proof}
		Wir definieren das kartesische Produkt $X \times Y$ als die Menge aller geordneten Paare $(x, y)$, wobei $x \in X$ und $y \in Y$. Damit wird das kartesische Produkt zu
		
		$$X \times Y = \{(x, y) : x \in X, y \in Y\}.$$
		
		Um zu zeigen, dass dies eine Menge ist, gehen wir wie folgt vor:
		
		\begin{enumerate}
			\item Verwenden Sie das Axiom der Vereinigung und das Axiom der Absonderung, um die Menge aller geordneten Paare zu bilden, die Elemente von $X \times Y$ sein sollen.
		\end{enumerate}
		
		Formell können wir das so schreiben:
		
		$$X \times Y = \{p \in \mathcal{P}(\mathcal{P}(X \cup Y)) | \exists x \in X, \exists y \in Y, p = (x, y)\}$$
		
		Hier bezeichnet $\mathcal{P}(X)$ die Potenzmenge von $X$, also die Menge aller Teilmengen von $X$.
	\end{proof}

	
	
	\subsection{Symmetrische Differenz}
	
	Die symmetrische Differenz von zwei Mengen $A$ und $B$, geschrieben als $A \Delta B$, ist die Menge aller Elemente, die in genau einer der beiden Mengen, aber nicht in beiden, vorkommen.
	
	\begin{definition}
		Die symmetrische Differenz von zwei Mengen $A$ und $B$ ist definiert als
		\[
		A \Delta B = \{ x : (x \in A \land x \notin B) \lor (x \in B \land x \notin A) \}.
		\]
	\end{definition}
	
	Um die Wohldefiniertheit der symmetrischen Differenz zu zeigen, müssen wir beweisen, dass für jede Menge $A$ und jede Menge $B$ eine Menge existiert, die $A \Delta B$ ist.
	
	\begin{theorem}
		Für jede Menge $A$ und jede Menge $B$ existiert eine Menge $C$ mit
		\[
		C = \{ x : (x \in A \land x \notin B) \lor (x \in B \land x \notin A) \}.
		\]
	\end{theorem}

	\begin{proof}
		Die Menge $C$ ist definiert als die Menge aller Elemente, die entweder in $A$ aber nicht in $B$ sind oder in $B$ aber nicht in $A$. Dies ist die Definition der symmetrischen Differenz von $A$ und $B$.
		
		Um zu zeigen, dass diese Menge existiert, verwenden wir die Axiome der Zermelo-Fraenkel Mengenlehre. Insbesondere verwenden wir das Axiom der Vereinigung, das Axiom der Paare und das Axiom der Absonderung.
		
		Zunächst betrachten wir die Vereinigung der Mengen $A$ und $B$. Nach dem Axiom der Vereinigung existiert die Menge $A \cup B$.
		
		Jetzt wollen wir alle Elemente aus $A \cup B$ auswählen, die entweder in $A$ aber nicht in $B$ oder in $B$ aber nicht in $A$ sind. Hierfür verwenden wir das Axiom der Absonderung. Nach diesem Axiom existiert eine Menge $C$ mit
		\[
		C = \{ x \in A \cup B : (x \in A \land x \notin B) \lor (x \in B \land x \notin A) \}.
		\]
		Dies ist genau die gewünschte Menge. Daher existiert $C$ nach den Zermelo-Fraenkel Axiomen.
	\end{proof}

	\chapter{Relationen}
	
	\section{Definition und Eigenschaften von Relationen}
	\begin{definition}
		Eine Relation \(R\) auf einer Menge \(A\) ist definiert als
		\begin{equation*}
			\forall (a, b) \in R: a \in A \land b \in A
		\end{equation*}
	\end{definition}
	
	Eine Relation kann als eine Art "`Beziehung"' zwischen den Elementen einer Menge verstanden werden. Jedes geordnete Paar in der Relation repräsentiert eine spezifische "`Beziehung"' zwischen zwei Elementen. Zum Beispiel könnte in der Menge der Menschen eine Relation "`ist befreundet mit"' sein, wobei jedes Paar in der Relation eine Freundschaft zwischen zwei Personen darstellt.
	
	Die Eigenschaften von Relationen können in der Prädikatenlogik wie folgt ausgedrückt werden:
	
	\begin{itemize}
		\item \textbf{Reflexivität:} Eine Relation \(R\) auf einer Menge \(A\) ist reflexiv, wenn
		\begin{equation*}
			\forall a \in A: (a, a) \in R
		\end{equation*}
		Dies bedeutet, dass jedes Element in Beziehung zu sich selbst steht.
		
		\item \textbf{Irreflexivität:} Eine Relation \(R\) auf einer Menge \(A\) ist irreflexiv, wenn
		\begin{equation*}
			\forall a \in A: \neg (a, a) \in R
		\end{equation*}
		Dies bedeutet, dass kein Element in Beziehung zu sich selbst steht.
		
		\item \textbf{Symmetrie:} Eine Relation \(R\) auf einer Menge \(A\) ist symmetrisch, wenn
		\begin{equation*}
			\forall (a, b) \in R: (b, a) \in R
		\end{equation*}
		Dies bedeutet, dass wenn \(a\) in Beziehung zu \(b\) steht, dann steht auch \(b\) in Beziehung zu \(a\).
		
		\item \textbf{Transitivität:} Eine Relation \(R\) auf einer Menge \(A\) ist transitiv, wenn
		\begin{equation*}
			\forall (a, b), (b, c) \in R: (a, c) \in R
		\end{equation*}
		Dies bedeutet, dass wenn \(a\) in Beziehung zu \(b\) steht und \(b\) in Beziehung zu \(c\) steht, dann steht auch \(a\) in Beziehung zu \(c\).
		
		\item \textbf{Antisymmetrie:} Eine Relation \(R\) auf einer Menge \(A\) ist antisymmetrisch, wenn
		\begin{equation*}
			\forall (a, b) \in R, (b, a) \in R: a = b
		\end{equation*}
		Dies bedeutet, dass wenn \(a\) in Beziehung zu \(b\) steht und \(b\) in Beziehung zu \(a\) steht, dann muss \(a\) gleich \(b\) sein.
	\end{itemize}

	\section{Spezielle Arten von Relationen}
	\subsection{Äquivalenzrelationen}
	Eine Äquivalenzrelation ist eine Relation, die \textbf{reflexiv}, \textbf{symmetrisch} und \textbf{transitiv} ist.
	
	\subsection{Ordnungsrelationen}
	\subsubsection{Partielle Ordnung}
	Eine partielle Ordnung ist eine Relation, die \textbf{reflexiv}, \textbf{antisymmetrisch} und \textbf{transitiv} ist.
	
	\subsubsection{Strikte Ordnung}
	Eine strikte Ordnung ist eine Relation, die \textbf{irreflexiv}, \textbf{transitiv} und \textbf{antisymmetrisch} ist.
	
	\subsubsection{Die kleiner-als-Relation}
	Die kleiner-als-Relation, oft bezeichnet als \(<\), ist eine spezielle Art von strikter Ordnung. Für zwei Elemente \(a\) und \(b\) in einer Menge, schreiben wir \(a < b\), wenn \(a\) in Beziehung zu \(b\) steht unter der kleiner-als-Relation.
	
	\subsubsection{Die kleiner-gleich-Relation}
	Die kleiner-gleich-Relation, oft bezeichnet als \(\leq\), ist eine spezielle Art von partieller Ordnung. Für zwei Elemente \(a\) und \(b\) in einer Menge, schreiben wir \(a \leq b\), wenn \(a\) in Beziehung zu \(b\) steht unter der kleiner-gleich-Relation.
	
	\subsubsection{Die größer-als-Relation}
	Die größer-als-Relation, oft bezeichnet als \(>\), ist definiert als die Negation der kleiner-gleich-Relation. Für zwei Elemente \(a\) und \(b\) in einer Menge, schreiben wir \(a > b\), wenn es nicht der Fall ist, dass \(a \leq b\). Prädikatenlogisch ausgedrückt bedeutet dies:
	\begin{equation*}
		\forall a, b: a > b \leftrightarrow b < a
	\end{equation*}

	\begin{theorem}
	Die größer-als-Relation \(>\) ist eine strikte Ordnung. Das heißt, sie erfüllt die folgenden Eigenschaften:
	\begin{itemize}
		\item \textbf{Irreflexivität:} Für jedes Element \(a\), gilt nicht, dass \(a > a\).
		\begin{equation*}
			\forall a: \neg (a > a)
		\end{equation*}
		
		\item \textbf{Transitivität:} Wenn \(a > b\) und \(b > c\), dann \(a > c\).
		\begin{equation*}
			\forall a, b, c: (a > b) \land (b > c) \rightarrow (a > c)
		\end{equation*}
		
		\item \textbf{Antisymmetrie:} Wenn \(a > b\) und \(b > a\), dann \(a = b\). Aber da die größer-als-Relation irreflexiv ist, kann diese Situation nicht eintreten.
		\begin{equation*}
			\forall a, b: (a > b) \land (b > a) \rightarrow (a = b)
		\end{equation*}
	\end{itemize}
\end{theorem}

	\begin{proof}
		Wir müssen zeigen, dass die größer-als-Relation \(>\) die Eigenschaften der Irreflexivität, Transitivität und Antisymmetrie erfüllt.
		
		\begin{itemize}
			\item \textbf{Irreflexivität:} Nach Definition ist eine Relation irreflexiv, wenn für jedes Element \(a\), es nicht gilt, dass \(a > a\). Da die kleiner-als-Relation \(<\) eine strikte Ordnung ist und somit irreflexiv, gilt nicht, dass \(a < a\). Nach unserer Definition von \(>\) bedeutet dies, dass es nicht gilt, dass \(a > a\). Daher ist die größer-als-Relation irreflexiv.
			
			\item \textbf{Transitivität:} Nach Definition ist eine Relation transitiv, wenn für alle \(a, b, c\), wenn \(a > b\) und \(b > c\), dann \(a > c\). Da die kleiner-als-Relation \(<\) eine strikte Ordnung ist und somit transitiv, wenn \(c < b\) und \(b < a\), dann \(c < a\). Nach unserer Definition von \(>\) bedeutet dies, dass wenn \(a > b\) und \(b > c\), dann \(a > c\). Daher ist die größer-als-Relation transitiv.
			
			\item \textbf{Antisymmetrie:} Nach Definition ist eine Relation antisymmetrisch, wenn für alle \(a, b\), wenn \(a > b\) und \(b > a\), dann \(a = b\). Aber da die größer-als-Relation irreflexiv ist, kann diese Situation nicht eintreten. Daher ist die größer-als-Relation antisymmetrisch.
		\end{itemize}
		
		Da die größer-als-Relation alle diese Eigenschaften erfüllt, ist sie eine strikte Ordnung. Dies beweist das Theorem.
	\end{proof}
	
	\subsubsection{Die größer-gleich-Relation}
	Die größer-gleich-Relation, oft bezeichnet als \(\geq\), ist definiert als die Negation der kleiner-als-Relation. Für zwei Elemente \(a\) und \(b\) in einer Menge, schreiben wir \(a \geq b\), wenn es nicht der Fall ist, dass \(a < b\). Prädikatenlogisch ausgedrückt bedeutet dies:
	\begin{equation*}
		\forall a, b: a \geq b \leftrightarrow b \leq a
	\end{equation*}

	\begin{theorem}
	Die größer-gleich-Relation \(\geq\) ist eine partielle Ordnung. Das heißt, sie erfüllt die folgenden Eigenschaften:
	\begin{itemize}
		\item \textbf{Reflexivität:} Für jedes Element \(a\), gilt, dass \(a \geq a\).
		\begin{equation*}
			\forall a: (a \geq a)
		\end{equation*}
		
		\item \textbf{Transitivität:} Wenn \(a \geq b\) und \(b \geq c\), dann \(a \geq c\).
		\begin{equation*}
			\forall a, b, c: (a \geq b) \land (b \geq c) \rightarrow (a \geq c)
		\end{equation*}
		
		\item \textbf{Antisymmetrie:} Wenn \(a \geq b\) und \(b \geq a\), dann \(a = b\).
		\begin{equation*}
			\forall a, b: (a \geq b) \land (b \geq a) \rightarrow (a = b)
		\end{equation*}
	\end{itemize}
	\end{theorem}
	
	\begin{proof}
		Wir müssen zeigen, dass die größer-gleich-Relation \(\geq\) die Eigenschaften der Reflexivität, Transitivität und Antisymmetrie erfüllt.
		
		\begin{itemize}
			\item \textbf{Reflexivität:} Nach Definition ist eine Relation reflexiv, wenn für jedes Element \(a\), es gilt, dass \(a \geq a\). Da die kleiner-gleich-Relation \(\leq\) eine partielle Ordnung ist und somit reflexiv, gilt, dass \(a \leq a\). Nach unserer Definition von \(\geq\) bedeutet dies, dass es gilt, dass \(a \geq a\). Daher ist die größer-gleich-Relation reflexiv.
			
			\item \textbf{Transitivität:} Nach Definition ist eine Relation transitiv, wenn für alle \(a, b, c\), wenn \(a \geq b\) und \(b \geq c\), dann \(a \geq c\). Da die kleiner-gleich-Relation \(\leq\) eine partielle Ordnung ist und somit transitiv, wenn \(c \leq b\) und \(b \leq a\), dann \(c \leq a\). Nach unserer Definition von \(\geq\) bedeutet dies, dass wenn \(a \geq b\) und \(b \geq c\), dann \(a \geq c\). Daher ist die größer-gleich-Relation transitiv.
			
			\item \textbf{Antisymmetrie:} Nach Definition ist eine Relation antisymmetrisch, wenn für alle \(a, b\), wenn \(a \geq b\) und \(b \geq a\), dann \(a = b\). Da die kleiner-gleich-Relation \(\leq\) eine partielle Ordnung ist und somit antisymmetrisch, wenn \(a \leq b\) und \(b \leq a\), dann \(a = b\). Nach unserer Definition von \(\geq\) bedeutet dies, dass wenn \(a \geq b\) und \(b \geq a\), dann \(a = b\). Daher ist die größer-gleich-Relation antisymmetrisch.
		\end{itemize}
		
		Da die größer-gleich-Relation alle diese Eigenschaften erfüllt, ist sie eine partielle Ordnung. Dies beweist das Theorem.
	\end{proof}

	\subsubsection{Die Teilmenge-Relation}
	Die Teilmenge-Relation, oft bezeichnet als \(\subseteq\), ist eine spezielle Art von partieller Ordnung auf der Menge aller Teilmengen einer gegebenen Menge. Für zwei Mengen \(A\) und \(B\), schreiben wir \(A \subseteq B\), wenn jedes Element von \(A\) auch ein Element von \(B\) ist. Prädikatenlogisch ausgedrückt bedeutet dies:
	\begin{equation*}
		\forall a: (a \in A \rightarrow a \in B)
	\end{equation*}
	
	\begin{theorem}
		Die Teilmenge-Relation \(\subseteq\) ist eine partielle Ordnung. Das heißt, sie erfüllt die folgenden Eigenschaften:
		\begin{itemize}
			\item \textbf{Reflexivität:} Für jede Menge \(A\), gilt, dass \(A \subseteq A\).
			\begin{equation*}
				\forall A: (A \subseteq A)
			\end{equation*}
			
			\item \textbf{Transitivität:} Wenn \(A \subseteq B\) und \(B \subseteq C\), dann \(A \subseteq C\).
			\begin{equation*}
				\forall A, B, C: (A \subseteq B) \land (B \subseteq C) \rightarrow (A \subseteq C)
			\end{equation*}
			
			\item \textbf{Antisymmetrie:} Wenn \(A \subseteq B\) und \(B \subseteq A\), dann \(A = B\).
			\begin{equation*}
				\forall A, B: (A \subseteq B) \land (B \subseteq A) \rightarrow (A = B)
			\end{equation*}
		\end{itemize}
	\end{theorem}
	
	\begin{proof}
		Wir müssen zeigen, dass die Teilmenge-Relation \(\subseteq\) die Eigenschaften der Reflexivität, Transitivität und Antisymmetrie erfüllt.
		
		\begin{itemize}
			\item \textbf{Reflexivität:} Nach Definition ist eine Relation reflexiv, wenn für jede Menge \(A\), es gilt, dass \(A \subseteq A\). Dies ist offensichtlich wahr, da jedes Element von \(A\) auch ein Element von \(A\) ist. Daher ist die Teilmenge-Relation reflexiv.
			
			\item \textbf{Transitivität:} Nach Definition ist eine Relation transitiv, wenn für alle \(A, B, C\), wenn \(A \subseteq B\) und \(B \subseteq C\), dann \(A \subseteq C\). Dies ist wahr, da wenn jedes Element von \(A\) auch ein Element von \(B\) ist und jedes Element von \(B\) auch ein Element von \(C\) ist, dann muss jedes Element von \(A\) auch ein Element von \(C\) sein. Daher ist die Teilmenge-Relation transitiv.
			
			\item \textbf{Antisymmetrie:} Nach Definition ist eine Relation antisymmetrisch, wenn für alle \(A, B\), wenn \(A \subseteq B\) und \(B \subseteq A\), dann \(A = B\). Dies ist wahr, da wenn jedes Element von \(A\) auch ein Element von \(B\) ist und jedes Element von \(B\) auch ein Element von \(A\) ist, dann müssen \(A\) und \(B\) die gleichen Elemente enthalten und sind daher gleich. Daher ist die Teilmenge-Relation antisymmetrisch.
		\end{itemize}
		
		Da die Teilmenge-Relation alle diese Eigenschaften erfüllt, ist sie eine partielle Ordnung. Dies beweist das Theorem.
	\end{proof}

	\begin{definition}[Echte Teilmenge]
		Eine Menge $A$ ist eine echte Teilmenge einer Menge $B$, oft bezeichnet als $A \subset B$, wenn jedes Element von $A$ auch ein Element von $B$ ist und es mindestens ein Element in $B$ gibt, das nicht in $A$ ist. Dies kann in der Prädikatenlogik wie folgt ausgedrückt werden:
		\begin{equation*}
			\forall a \in A: a \in B \land \exists b \in B: b \notin A
		\end{equation*}
	\end{definition}
	
	\begin{definition}[Obermenge]
		Eine Menge $B$ ist eine Obermenge einer Menge $A$, oft bezeichnet als $B \supseteq A$, wenn jedes Element von $A$ auch ein Element von $B$ ist. Dies kann in der Prädikatenlogik wie folgt ausgedrückt werden:
		\begin{equation*}
			\forall a \in A: a \in B
		\end{equation*}
	\end{definition}
	
	\begin{definition}[Echte Obermenge]
		Eine Menge $B$ ist eine echte Obermenge einer Menge $A$, oft bezeichnet als $B \supset A$, wenn jedes Element von $A$ auch ein Element von $B$ ist und es mindestens ein Element in $B$ gibt, das nicht in $A$ ist. Dies kann in der Prädikatenlogik wie folgt ausgedrückt werden:
		\begin{equation*}
			\forall a \in A: a \in B \land \exists b \in B: b \notin A
		\end{equation*}
	\end{definition}

	\subsection{Minimum und Maximum}
	
	\begin{definition}
		Das \textbf{Minimum} einer Menge \(A\) unter einer Ordnungsrelation \(\leq\) ist ein Element \(m \in A\), so dass für alle \(a \in A\), es gilt, dass \(m \leq a\). Dies kann in der Prädikatenlogik wie folgt ausgedrückt werden:
		\begin{equation*}
			\exists m \in A: \forall a \in A: (m \leq a)
		\end{equation*}
	\end{definition}
	
	\begin{definition}
		Das \textbf{Maximum} einer Menge \(A\) unter einer Ordnungsrelation \(\leq\) ist ein Element \(M \in A\), so dass für alle \(a \in A\), es gilt, dass \(a \leq M\). Dies kann in der Prädikatenlogik wie folgt ausgedrückt werden:
		\begin{equation*}
			\exists M \in A: \forall a \in A: (a \leq M)
		\end{equation*}
	\end{definition}




	\chapter{Konstruktion und Eigenschaften der natürlichen Zahlen}

	\section{Von Neumann Zahlen}
	
	Die von Neumann Zahlen bieten eine Möglichkeit, die natürlichen Zahlen in der Mengenlehre zu definieren. Diese Definition ist besonders nützlich, da sie gut in das Axiomensystem der Zermelo-Fraenkel Mengenlehre passt und keine Zirkularität aufweist. 
	
	Die Definition ist wie folgt:
	
	\begin{itemize}
		\item Die Zahl 0 ist definiert als die leere Menge, \(0 := \emptyset\).
		\item Für jede natürliche Zahl \(n\), ist die Zahl \(n+1\) definiert als die Vereinigung von \(n\) und der Menge, die nur \(n\) enthält, also \(n+1 = n \cup \{n\}\).
	\end{itemize}
	
	\begin{theorem}[Existenz der von Neumann Zahlen]
		In der Zermelo-Fraenkel-Mengenlehre existiert eine Menge \(N\) mit den folgenden Eigenschaften:
		\begin{itemize}
			\item \(\emptyset \in N\) und wir definieren \(0 := \emptyset\).
			\item Für jedes \(n \in N\), ist \(n \cup \{n\} \in N\) und wir definieren \(n+1 := n \cup \{n\}\).
		\end{itemize}
	\end{theorem}
	
	\begin{proof}
		Die Existenz von \(N\) folgt direkt aus dem Axiom der Unendlichkeit:
		\begin{equation*}
			\exists A \, (\emptyset \in A \land \forall x \, (x \in A \rightarrow x \cup \{x\} \in A))
		\end{equation*}
		Wir können \(A\) als die Menge der von Neumann Zahlen interpretieren, wobei wir \(\emptyset\) als die natürliche Zahl 0 interpretieren und die Operation \(x \cup \{x\}\) als die Bildung der natürlichen Zahl \(n+1\) aus \(n\) interpretieren.
	\end{proof}
	
	\begin{definition}[Die Menge der natürlichen Zahlen]
		Die Menge der natürlichen Zahlen, bezeichnet mit \(\mathbb{N}\), ist die kleinste Menge, die die folgenden Eigenschaften erfüllt:
		
		\begin{itemize}
			\item \(0 := \emptyset \in \mathbb{N}\).
			\item Für jedes \(n \in \mathbb{N}\), ist \(n+1 := n \cup \{n\} \in \mathbb{N}\).
		\end{itemize}
	\end{definition}
	In Bezug auf die Relation der Teilmenge bedeutet "kleiner" in diesem Kontext, dass eine Menge eine echte Teilmenge einer anderen ist.
	
	\begin{theorem}[Existenz und Eindeutigkeit von \(\mathbb{N}\)]
		In der Zermelo-Fraenkel-Mengenlehre existiert eine eindeutige Menge \(\mathbb{N}\) der natürlichen Zahlen.
	\end{theorem}
	\begin{proof}
		Wir wissen aus dem Theorem der Existenz der von Neumann Zahlen, dass eine solche Menge \(\mathbb{N}\) existiert, die diese Eigenschaften erfüllt. Daher müssen wir nur die Eindeutigkeit von \(\mathbb{N}\) zeigen.
		
		Angenommen, es gibt zwei Mengen \(\mathbb{N}_1\) und \(\mathbb{N}_2\), die beide die obigen Eigenschaften erfüllen. Da \(\mathbb{N}_1\) die kleinste Menge ist, die die obigen Eigenschaften erfüllt, gilt offenbar \(\mathbb{N}_1\subseteq\mathbb{N}_2\). Umgekehrt gilt das aber auch für \(\mathbb{N}_2\), da \(\mathbb{N}_2\) ebenso die kleinste Menge ist, die die obigen Eigenschaften erfüllt. Daher ist \(\mathbb{N}_1 = \mathbb{N}_2\).
	\end{proof}

	\section{Peano-Axiome}
	
	Die Peano-Axiome sind eine Reihe von Axiomen, die die grundlegenden Eigenschaften der natürlichen Zahlen festlegen. Sie sind wie folgt definiert:

	\begin{definition}[Peano-Axiome]
		\mbox{}
		\begin{enumerate}
			\item \(0 \in \mathbb{N}\)
			\item \(\forall n \in \mathbb{N}, n+1 \in \mathbb{N}\)
			\item \(\forall n \in \mathbb{N}, n+1 \neq 0\)
			\item \(\forall n, m \in \mathbb{N}, (n+1 = m+1) \rightarrow (n = m)\)
			\item \(\forall S \subseteq \mathbb{N} ((0 \in S \land \forall n \in \mathbb{N} (n \in S \rightarrow n+1 \in S)) \rightarrow S = \mathbb{N})\)
		\end{enumerate}
	\end{definition}

	
	\begin{theorem}[Von Neumann Zahlen erfüllen die Peano-Axiome]
		Die natürlichen Zahlen, wie sie als Von Neumann Zahlen definiert sind, erfüllen die Peano-Axiome.
	\end{theorem}
	
	\begin{proof}
		Wir zeigen, dass die Von Neumann Zahlen jedes der Peano-Axiome erfüllen:
		
		\begin{enumerate}
			\item Nach unserer Definition ist \(0 = \emptyset\) eine natürliche Zahl.
			\item Nach unserer Definition ist, wenn \(n\) eine natürliche Zahl ist, dann ist \(n+1 = n \cup \{n\}\) auch eine natürliche Zahl.
			\item Angenommen, \(n+1 = m+1\) für zwei natürliche Zahlen \(n\) und \(m\). Nach unserer Definition ist \(n+1 = n \cup \{n\}\) und \(m+1 = m \cup \{m\}\). Da \(n+1\) und \(m+1\) gleich sind, sind die Mengen \(n\) und \(m\) gleich, da das einzige zusätzliche Element in \(n+1\) und \(m+1\) im Vergleich zu \(n\) und \(m\) die Zahlen \(n\) und \(m\) selbst sind. 
			
			Nach dem Theorem "Eigenschaften der von Neumann Zahlen" ist jede natürliche Zahl die Menge aller natürlichen Zahlen kleiner als sie selbst. Daher enthält die Menge \(n\) alle natürlichen Zahlen kleiner als \(n\), und die Menge \(m\) enthält alle natürlichen Zahlen kleiner als \(m\). Da die Mengen \(n\) und \(m\) gleich sind (weil \(n+1 = m+1\)), müssen sie die gleichen Elemente enthalten, also müssen sie die gleiche natürliche Zahl repräsentieren. Daher müssen \(n\) und \(m\) gleich sein.
			\item Angenommen, \(S\) ist eine Teilmenge von \(\mathbb{N}\) so dass \(0 \in S\) und für jedes \(n \in S\), \(n+1 \in S\). Wir müssen zeigen, dass \(S = \mathbb{N}\). Angenommen, das ist nicht der Fall. Dann gibt es eine natürliche Zahl, die in \(\mathbb{N}\) aber nicht in \(S\) ist. Betrachten wir die kleinste natürliche Zahl, die in \(\mathbb{N}\) aber nicht in \(S\) ist, und nennen wir diese Zahl \(m\). Da \(0 \in S\), muss \(m\) größer als \(0\) sein, also gibt es eine natürliche Zahl \(n\), so dass \(m = n+1\). Da \(n < m\) und \(m\) die kleinste natürliche Zahl ist, die nicht in \(S\) ist, muss \(n\) in \(S\) sein. Aber da \(n\) in \(S\) ist, muss auch \(n+1 = m\) in \(S\) sein, was einen Widerspruch darstellt. Daher muss \(S = \mathbb{N}\) sein.
		\end{enumerate}
		
		Da die Von Neumann Zahlen alle Peano-Axiome erfüllen, folgt das Theorem.
	\end{proof}

	\section{Das Prinzip der vollständigen Induktion}
	
	Das Prinzip der vollständigen Induktion ist eine Methode zum Beweisen von Aussagen, die für alle natürlichen Zahlen gelten. Es besteht aus zwei Schritten:
	
	\begin{enumerate}
		\item \textbf{Basisfall}: Zeigen Sie, dass die Aussage für die erste natürliche Zahl (normalerweise 0 oder 1) wahr ist.
		\item \textbf{Induktionsschritt}: Nehmen Sie an, dass die Aussage für eine beliebige natürliche Zahl n wahr ist, und zeigen Sie dann, dass sie auch für n+1 wahr ist.
	\end{enumerate}
	
	Wenn beide Schritte erfolgreich durchgeführt werden, dann folgt aus dem Prinzip der vollständigen Induktion, dass die Aussage für alle natürlichen Zahlen wahr ist.
	
	\begin{theorem}[Eigenschaften der von Neumann Zahlen]
		Jede natürliche Zahl in \(N\) ist die Menge aller natürlichen Zahlen kleiner als sie selbst.
	\end{theorem}
	
	\begin{proof}
		Um zu zeigen, dass jede natürliche Zahl in \(N\) gleich der Menge aller natürlichen Zahlen ist, die kleiner als sie selbst sind, führen wir eine Induktion durch.
		
		\textbf{Induktionsbasis:} Für \(n=0\), ist \(0 = \emptyset\) die Menge aller natürlichen Zahlen kleiner als 0, was korrekt ist, da es keine natürlichen Zahlen kleiner als 0 gibt.
		
		\textbf{Induktionsschritt:} Nehmen wir an, dass die Aussage für ein bestimmtes \(n\) gilt, das heißt, \(n\) ist die Menge aller natürlichen Zahlen kleiner als \(n\). Dann ist \(n+1 = n \cup \{n\}\) die Menge aller natürlichen Zahlen kleiner als \(n+1\), da sie alle Elemente von \(n\) und zusätzlich \(n\) selbst enthält. Dies zeigt, dass die Aussage auch für \(n+1\) gilt.
		Da die Aussage sowohl für \(n=0\) als auch für den Übergang von \(n\) zu \(n+1\) gilt, folgt aus dem Prinzip der vollständigen Induktion, dass jede natürliche Zahl in \(N\) die Menge aller natürlichen Zahlen ist, die kleiner als sie selbst sind.
	\end{proof}


\end{document}