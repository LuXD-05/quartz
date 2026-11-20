# Lezione 3

### NFA

Un **NFA** (automa a stati finiti non-deterministico) è un DFA che ammette 2 nuovi comportamenti:

- **Scelte multiple**: da 1 stesso stato $q$ possono esistere <u>più transizioni diverse</u> etichettate con lo <u>stesso simbolo</u>, permettendo più modi di proseguire la computazione,
- **Blocchi**: è possibile che da 1 stato <u>manchino le transizioni</u> per dei simboli, casi in cui si dice che la computazione <u>si blocca</u>.

> [!example] Esempio
> Per esempio, dato il seguente NFA:
> ![](https://i.imgur.com/oTpbaj0.png)
> Si nota che:
> - Ci sono più modi proseguire la computazione da $q_{0}$: ${} \color{yellow}{q_{0} \xrightarrow{1} q_{0}} {}$ e ${} \color{yellow}{q_{0} \xrightarrow{1} q_{1}}$,
> - Da $q_{1}$ e $q_{3}$ alcuni modi di procedere nella computazione sono **bloccati** (rispettivamente $\color{yellow}{\{1\}}$ e $\color{yellow}{\{0,1\}}$)

###### Albero di computazione

Sviluppando tutte le possibili mosse di un NFA su una stringa $w$ in input, si ottiene un **albero di computazioni** dove ogni percorso dalla radice ad una foglia è una **computazione**:

![360](https://i.imgur.com/baU0SZH.png)

##### Funzione di transizione

Un **NFA** è una quintupla $\color{lightgreen}{A = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$ identica ad un [[2 - DFA#DFA|DFA]] eccetto per ${\color{lightcoral}{\delta}}$, definito così:

$${\color{yellow}{\delta : Q \times \Sigma \to 2^{Q}}}$$

Qui $\color{lightgreen}{2^{Q}}$ è l'**insieme delle parti** di $Q$, ovvero <u>tutti i possibili sottoinsiemi</u> ($\color{lightgreen}{S}$) di $Q$; perciò $\delta$ associa ad ogni coppia $(q,a)$ un <u>insieme</u> $S \subseteq Q$ degli stati di $A$.

Le **tabelle di transizione** contengono quindi degli <u>insiemi</u> al posto di singoli valori nelle celle di intersezione tra $q$ ed $a$ (esempio sull'NFA di prima):

![](https://i.imgur.com/zOwABUv.png)

> [!info] Mosse
> La notazione ${\color{lightcoral}{p}} \xrightarrow{{\color{aqua}{a}}} {\color{lightcoral}{r}}$ viene mantenuta anche qui, ma indica che $\color{yellow}{r \in \delta(p,a)}$ (invece di $r = \delta(p,a)$).

##### Accettazione

Dati un **DFA** $A = \langle Q, \Sigma, \delta, q_{0}, F \rangle$ ed una **stringa** $w \in \Sigma^{*}$, $\color{lightgreen}{A\; \text{accetta} \;w}$ se <u>almeno 1 degli stati</u> risultanti dalle computazioni è **finale**, quindi se:

$$\color{yellow}{\hat{\delta}(q_{0},w) \cap F} \neq \varnothing$$

Allo stesso modo, il <u>linguaggio accettato</u> da $A$ ($\color{lightgreen}{L(A)}$) è:

$$\color{yellow}{L(A) = \{\,w \in \Sigma^{*} \;|\; \hat{\delta}(q_{0},w) \cap F \neq \varnothing\,\}}$$

###### Funzione di transizione estesa

Dato un **NFA** $A = \langle Q, \Sigma, \delta, q_{0}, F \rangle$ si definisce la **funzione di transizione estesa** $\color{lightgreen}{\hat{\delta}}$ così:

$$\hat{\delta} : Q \times \Sigma^{*} \to 2^{Q}$$

Questa restituisce lo stato di $A$ partendo da $q_{0}$ dopo aver letto l'intera stringa $w$ in input. Anch'essa si definisce per **induzione** sulla <u>lunghezza</u> di $w$:

- **Passo base** ($|w| = 0$): siccome $w = \epsilon$, si ha che $\;\color{yellow}{\hat{\delta}(q,\epsilon) = \{q\}}\;$,
- **Passo induttivo** ($|w| > 0$): siccome $w = xa$ (con $x \in \Sigma^{*}$ e $a \in \Sigma$), si ha che $\;\displaystyle\color{yellow}{\hat{\delta}(q,xa) = \bigcup_{p \,\in\, \hat{\delta}(q, x)} \delta(p, a)}\;$.

> [!example] Esempio
> Il seguente è l'esempio di calcolo di $\hat{\delta}(q_{0},11101)$ sull'automa nella foto precedente:
> ![](https://i.imgur.com/GMgUEiZ.png)

##### Dimostrare il linguaggio di NFA

"*Dimostrare il linguaggio di un automa*" significa <u>scrivere matematicamente il pattern che caratterizza l'insieme delle stringhe accettate da tale automa</u>. Ciò si fa in step:

1) Per ogni stato ${} q_{i} {}$ dell'automa, delineare una **congettura** $\color{lightgreen}{C_{i}}$: guardando le <u>transizioni entranti</u> in ogni stato $q_{i}$, si impone che $q_{i} \in \hat{\delta}(q_{0},w)$ è <u>vero</u> **se e solo se** ($\iff$) è rispettata una certa `condizione` (scritta dopo il $\iff$ e basata sullo stato precedente a $q_{i}$).
2) Dimostrare ogni congettura per **induzione** su $|w|$:

   ![](https://i.imgur.com/CnCvpRH.png)

3) Si prendono in considerazione le congetture dimostrate per gli stati finali ($q \in F$) per metterle in `OR` ($\lor$), il linguaggio dell'automa è dato quindi da:$$L(A) = \{w \in \{0,1\}^{*} \;|\; C_{0} \lor C_{1} \,\ldots\, \lor C_{n}\}$$

###### Esempio dimostrazione $L(A)$

Dato il seguente automa:

![](https://i.imgur.com/jRPJD0F.png)

![444](https://i.imgur.com/LVckqza.png)

![444](https://i.imgur.com/aL5KzFm.png)

![444](https://i.imgur.com/LwGEsnz.png)

---

Prossima lezione: [[]]

