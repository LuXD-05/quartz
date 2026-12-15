# Lezione 2

###### Automi a stati finiti

Un **automa a stati finiti** è un modello di calcolo con <u>memoria finita</u> che, in base al suo **stato** (valore assumibile in un certo momento di tempo) e ad un **input** (di $\Sigma$) <u>cambia stato</u> in base ad una **tabella di transizione**; essi quindi riconoscono dei **linguaggi** $L \subseteq \Sigma^{*}$ e vengono rappresentati con **diagrammi degli stati**:

![](https://i.imgur.com/B06m3kD.png)

### DFA

Un **DFA** (automa a stati finiti deterministico) è una quintupla $\color{lightgreen}{A = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$ dove:

- $Q$: è l'**insieme** <u>finito</u> e <u>non vuoto</u> degli **stati**,
- $\Sigma$: è l'alfabeto di **input** (finito, contiene solo simboli indicati con $a$, $b$...),
- $\delta$: è la **funzione di transizione** ($Q \times \Sigma \rightarrow Q$),
- $q_{0}$: è lo **stato iniziale** ($q_{0} \in Q$),
- $F$: è l'insieme degli **stati finali** ($F \subseteq Q$) <u>accettati</u> (quelli con doppio cerchio).

> [!important] Deterministico
> I DFA sono **deterministici** in quanto da ogni stato <u>deve partire una freccia di transizione per ogni simbolo</u> di $\Sigma$.

##### Funzione di transizione

Prima $\delta$ è definita genericamente indicandone **dominio** ($Q \times \Sigma$, stato + simbolo in input) e **codominio** ($Q$, stato risultante); tuttavia, per ogni automa specifico, è necessario definire esplicitamente i valori della funzione per ogni coppia di <u>stato e input</u> del dominio ($\;(q,a) \in Q \times \Sigma\;$).

Questo è possibile per il <u>determinismo</u>, che rende $\delta$ una <u>funzione totale</u> (mappa ad ogni elemento del dominio, uno nel codominio) per il fatto che $Q \times \Sigma$ è un dominio finito. Per questo $\delta$ (e quindi ogni coppia di stato + input) è descrivibile con una **tabella di transizione**:

![437](https://i.imgur.com/j3DjXpA.png)

Dove il valore di ogni combinazione di <u>stato</u> $\color{aqua}{q}$ e <u>simbolo</u> $\color{lightcoral}{a}$ è contenuto nella <u>cella di intersezione</u> tra essi.

###### Esempio $\delta$

![408](https://i.imgur.com/AHVt0cm.png)

Nell'esempio sono specificati i simboli che indicano lo <u>stato iniziale</u> ($\color{\lightcoral}{\rightarrow}$) e gli <u>stati finali</u> ($\color{\lightcoral}{*}$) per descrivere completamente l'automa.

##### Accettazione

###### Mosse

Dato un DFA $A = \langle Q, \Sigma, \delta, q_{0}, F \rangle$, si indica una **mossa** come una <u>transizione</u> da uno stato ${\color{lightcoral}{p}}$ ad uno stato ${\color{lightcoral}{r}}$ leggendo un input ${\color{aqua}{a}}$ così:

$${\color{lightcoral}{p}} \xrightarrow{{\color{aqua}{a}}} {\color{lightcoral}{r}}$$

Data una stringa $w$ lunga $|w| = n$ (con $n > 1$) in input ad un DFA, per <u>eseguire le transizioni</u> (spostarsi nel grafo) viene "***consumato***" <u>1 simbolo di</u> $w$ <u>per mossa</u>; ciò comporta $n$ <u>transizioni</u> passanti per $n + 1$ (da $q_{0}$ a $q_{n}$) <u>stati</u>.

Fissando quindi uno <u>stato iniziale</u> ${\color{lightcoral}{r_{0}}} \in Q$ ed avendo una <u>stringa</u> ${\color{lightgreen}{w}} = a_{1}\,\ldots\,a_{n} \in \Sigma^{*}$, esiste <u>1 sola sequenza possibile di mosse</u> nel grafo, definita così:

$$\rightarrow{\color{lightcoral}{r_{0}}} \xrightarrow{{\color{aqua}{a_{0}}}} {\color{lightcoral}{r_{1}}}  \,\ldots\, \xrightarrow{{\color{aqua}{a_{n}}}} {\color{lightcoral}{r_{n}}}$$

(Con $\rightarrow$ iniziale per indicare lo stato iniziale).

> [!example] Esempio
> Nello schema dell'automa di prima:
> ![](https://i.imgur.com/qHxYrd7.png)
> La sequenza di mosse che parte da $q_{0}$ e definita da $w = 11$ è la seguente:
> ![](https://i.imgur.com/M1VODHd.png)

###### Stringa accettata

Dati un **DFA** $A = \langle Q, \Sigma, \delta, q_{0}, F \rangle$ ed una **stringa** $w \in \Sigma^{*}$ (con $(|w| = n) > 1$), $\color{lightgreen}{A\; \text{accetta} \;w}$ se esiste una **sequenza di stati** $\color{lightcoral}{r_{0},\,\ldots\,r_{n} \in Q}$ tale che:

- ${} {\color{lightcoral}{r_{0}}} = q_{0}\;$ (${\color{lightcoral}{r_{0}}}$ è lo stato iniziale di $A$),
- $\forall i \in \{1\,\ldots\,n\} \;\rightarrow\; {\color{lightcoral}{r_{i}}} = \delta({\color{lightcoral}{r_{i-1}}}, {\color{aqua}{a_{i}}})\;$ (${\color{lightcoral}{r_{i}}}$ è ottenuto "*consumando*" ${\color{aqua}{a_{i}}}$ quando si è allo stato ${\color{lightcoral}{r_{i-1}}}$),
- ${\color{lightcoral}{r_{n}}} \in F\;$ (${\color{lightcoral}{r_{n}}}$ corrisponde ad uno stato finale in $F$).

> [!important] Nota
> Se $w = \epsilon$ (quindi $n = 0$), la stringa può essere **accettata** solo se $q_{0} \in F$ (ovvero se lo <u>stato iniziale è anche uno stato finale</u>).

###### Linguaggio accettato

Dato un DFA $A$, il suo **linguaggio accettato** $\color{lightgreen}{L(A)}$ è l'<u>insieme delle stringhe accettate</u> da $A$. 

###### Esempi accettazione

##### Funzione di transizione estesa

Dato un **DFA** $A = \langle Q, \Sigma, \delta, q_{0}, F \rangle$ si definisce la **funzione di transizione estesa** $\color{lightgreen}{\hat{\delta}}$ così:

$$\hat{\delta} : Q \times \Sigma^{*} \to Q$$

Questa restituisce lo stato di $A$ partendo da $q_{0}$ dopo aver letto l'intera stringa $w$ in input. Essa si definisce per **induzione** sulla <u>lunghezza</u> di $w$:

- **Passo base** ($|w| = 0$): siccome $w = \epsilon$, si ha che $\;\color{yellow}{\hat{\delta}(q,\epsilon) = q}\;$,
- **Passo induttivo** ($|w| > 0$): $\;\;$siccome $w = xa$ (con $x \in \Sigma^{*}$ e $a \in \Sigma$), si ha che $\;\color{yellow}{\hat{\delta}(q,xa) = \delta(\hat{\delta}(q,x),a)}\;$,

> [!important] Stringhe e linguaggi accettati
> Dati un **DFA** $A = \langle Q, \Sigma, \delta, q_{0}, F \rangle$ ed una **stringa** $w \in \Sigma^{*}$, $\color{lightgreen}{A\; \text{accetta} \;w}$ se:
> $$\color{yellow}{\hat{\delta}(q,w) \in F}$$
> Allo stesso modo, il <u>linguaggio accettato</u> da $A$ ($\color{lightgreen}{L(A)}$) è:
> $$\color{yellow}{L(A) = \{\,w \in \Sigma^{*} \;|\; \hat{\delta}(q_{0},w) \in F\,\}}$$

###### Esempi induzione

##### Linguaggio regolare

Un linguaggio ${\color{lightgreen}{L}} \subseteq \Sigma^{*}$ si dice **regolare** se esiste un **DFA** $A = \langle Q, \Sigma, \delta, q_{0}, F \rangle$ tale che $\color{yellow}{L(A) = L}$ (ovvero se è accettato da un DFA $A$ qualsiasi).

> [!example] Nota
> Si considerino i seguenti DFA:
> ![](https://i.imgur.com/fVoEuQ8.png)
> Se ne deduce che i rispettivi linguaggi accettati sono: $L(A) = \{\epsilon\}, \;\;\; L(B) = \varnothing, \;\;\; L(C) = \{0,1\}^{*}$; perciò tali sono <u>linguaggi regolari</u>.

---

Prossima lezione: [[3 - NFA]]

