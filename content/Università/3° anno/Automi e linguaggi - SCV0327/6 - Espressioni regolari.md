# Lezione 6

### Linguaggi ed espressioni regolari

###### Operazioni sui linguaggi

Dati 2 **linguaggi** $L_{1}$ e $L_{2}$ su un alfabeto $\Sigma$, si definiscono delle operazioni fondamentali:

- **Unione**: (insiemistica) linguaggio con $w$ che appartengono ad <u>1 linguaggio o all'altro</u> $\to {\color{yellow}{L_{1} \cup L_{2}}}$
- **Concatenazione**: linguaggio con $w$ concatenate tra $L_{1}$ ed $L_{2}$ $\to \color{yellow}{L_{1} \cdot L_{2}}$ (generalmente <u>eliso</u> così: $\color{yellow}{L_{1}L_{2}}$)
- **Elevamento a potenza** ($\color{yellow}{L^{i}}$ con $i \geq 0$): ovvero $\to\;\color{yellow}{L^{0} = \{\epsilon\}}\;$ e $\;\color{yellow}{L^{i} = L^{i-1} \cdot L}\;$ (tipo $L^{3} = LLL$).
- **Chiusura di Kleene**: unione delle concatenazioni di $L$ <u>zero o più volte</u>, $\displaystyle \;\to\; {\color{yellow}{L^{*}}} = \bigcup_{i \,\ge\, 0} L^{i} = \{\epsilon\} \cup L \cup L^{2} \cup \dots \cup L^{i}$.
- **Chiusura positiva**: unione delle concatenazioni di $L$ <u>una o più volte</u>, $\displaystyle \;\to\; {\color{yellow}{L^{+}}} = \bigcup_{i \,\ge\, 1} L^{i} = L \cup L^{2} \cup \dots \cup L^{i}$.

##### Espressioni regolari

Un'**espressione regolare** $E$ su $\Sigma$ e il relativo **linguaggio generato** $L(E)$ sono definiti <u>induttivamente</u> (date 2 espressioni $\color{aqua}{R}$ e $\color{lightgreen}{S}$ e simboli $a \in \Sigma$):

| Tipo          | Operazione                     |                 $E$                 | $L(E)$                                                                |
| :------------ | :----------------------------- | :---------------------------------: | :-------------------------------------------------------------------- |
| **Base**      | Stringa vuota                  |   $\color{lightcoral}{\epsilon}$    | $L({\color{lightcoral}{\epsilon}}) = \{\epsilon\}$                    |
| **Base**      | Linguaggio vuoto               |  $\color{lightcoral}{\varnothing}$  | $L({\color{lightcoral}{\varnothing}}) = \varnothing$                  |
| **Base**      | Simbolo $\forall a \in \Sigma$ |       $\color{lightcoral}{a}$       | $L({\color{lightcoral}{a}}) = \{a\}$                                  |
| **Induttivo** | Unione                         | $\color{lightcoral}{E_{1} + E_{2}}$ | $L({\color{lightcoral}{E_{1} + E_{2}}}) = L(E_{1}) \cup L(E_{2})$     |
| **Induttivo** | Concatenazione                 |  $\color{lightcoral}{E_{1}E_{2}}$   | $L({\color{lightcoral}{E_{1}E_{2}}}) = L(E_{1}) \cdot L(E_{2})$ |
| **Induttivo** | Star (*Kleene*)                |  $\color{lightcoral}{E^{*}}$  | ${} L({\color{lightcoral}{E^{*}}}) = (L(E))^{*} {}$                   |
| **Induttivo** | Parentesi                      |   ${} \color{lightcoral}{(E)} {}$   | $L({\color{lightcoral}{(E)}}) = L(E)$                                 |

> [!important] Precedenze
> La **precedenza** delle operazioni è la seguente in ordine: $()$, $*$, $\cdot$ e $+$.

###### Esempi

> [!example] Esempi ed esercizi sulle ER
> 1\) Esempi svolti (su $\Sigma = \{0, 1\}$):
> \- $L(0 + 1) = L(0) \cup L(1) = \{0, 1\}$.
> \- $L((0 + 1)^{*}00) = L((0 + 1)^{*}) \cdot L(0) \cdot L(0) = \{0, 1\}^{*} \cdot \{00\} = \{w00 \mid w \in \{0, 1\}^{*}\}$.
> 2\) Determinare il linguaggio generato dalle seguenti espressioni su $\Sigma = \{0, 1\}$:
> \- $(00 + 11)^{*}$: stringhe composte da 0 o più blocchi `00` o `11` (inclusa $\epsilon$).
> \- $0^{*}10^{*}$: stringhe con **esattamente un** `1` preceduto e seguito da zero o più `0`.
> \- $(0 + 1)^{*}001(0 + 1)$: stringhe in cui `001` è seguito da **esattamente 1 simbolo** (`0` o `1`).
> \- $1^{*}(011^{*})^{*}$: stringhe in cui ogni `0` è seguito da **almeno un** `1` (nessun `0` finale, nessuna coppia `00`).
> \- $(0 + 1)^{*}00(0 + 1)^{*}$: stringhe contenenti **almeno una** sottostringa `00`.
> \- $(0 + 1)^{*}1(0 + 1)(0 + 1)(0 + 1)$: stringhe di lunghezza $\ge 4$ con un `1` in **quartultima posizione**.
> \- $(11^{*})(000 + \epsilon)(11^{*})$: stringhe che iniziano e finiscono con almeno un `1` e al centro hanno zero `0` oppure `000`.
> 3\) Determinare il linguaggio generato dalle seguenti espressioni su $\Sigma = \{a, b, c\}$:
> \- $(a + b)^{*}cc(a + b)^{*}$: stringhe con **esattamente due** `c`, e tali `c` sono adiacenti (`cc`).
> \- $(aa^{*})(bbb^{*}(cccc^{*} + \epsilon) + \epsilon)$: $\{a^{i} \mid i \ge 1\} \cup \{a^{i}b^{j} \mid i \ge 1, j \ge 2\} \cup \{a^{i}b^{j}c^{k} \mid i \ge 1, j \ge 2, k \ge 3\}$.

##### Da DFA a $R$

Possibile ma non trattato nelle slide.

> [!note] Teorema
> Se $L = L(A)$ per un DFA $A$, allora esiste un'espressione regolare $R$ tale che $L = L(R)$.

#### Da $R$ a $\epsilon$-NFA

Si vuole dimostrare che data un'**espressione regolare** $\color{lightgreen}{E}$, esiste un $\epsilon$**-NFA** $\color{orchid}{A_{E}}$ tale che $L({\color{orchid}{A_{E}}}) = L({\color{lightgreen}{E}})$; ciò si fa con l'algoritmo di ***McNaughton-Yamada-Thompson*** per <u>induzione</u>.

> [!important] Nota
> In ogni caso distinto, sono usati 2 stati $\color{gold}{i}$ (iniziale) e $\color{gold}{f}$ (finale) *nuovi* e diversi per ogni caso; più un simbolo ${\color{gold}{a}} \in \Sigma$ ($\Sigma$ contiene sempre <u>almeno 1 simbolo</u>: $\Sigma \neq \varnothing$).

###### Proprietà

Ogni automa $A$ costruito con l'algoritmo ha sempre le seguenti proprietà:

1) $A$ ha <u>1 unico stato finale</u> (${} \;F = \{f\}\; {}$),
2) $A$ <u>non ha transizioni uscenti</u> da $f$,
3) $A$ <u>non ha transizioni entranti</u> in $i$.

###### Traduzioni

I seguenti permettono la traduzione di espressioni regolari in $\epsilon$-NFA attraverso l'algoritmo di ***McNaughton-Yamada-Thompson***, in cui si sostituiscono gerarchicamente parti dell'espressione con i rispettivi automi, collegandoli con $\epsilon$-mosse, fino a realizzare l'automa finale.

> [!example] Esempio
> L'espressione $((0 + 1)^{*}(0 + 1)) + 1$ si traduce nel seguente automa:
> ![](https://i.imgur.com/zM24UUi.png)

##### Basi

###### 1) $E = \epsilon$

L'automa ${\color{orchid}{A_{\epsilon}}} = \langle \{i, f\}, \{a\}, \delta, i, \{f\} \rangle$ è descritto dal seguente diagramma:

![](https://i.imgur.com/NGPiOot.png)

Le cui transizioni sono:

$$\begin{aligned} \delta(i, \epsilon) &= \{f\} & \delta(i, a) &= \varnothing \\ \delta(f, \epsilon) &= \varnothing & \delta(f, a) &= \varnothing \end{aligned}$$

${\color{orchid}{A_{\epsilon}}}$ <u>rispetta tutte le proprietà</u>, mentre $L({\color{orchid}{A_{\epsilon}}}) = \{\epsilon\} = L(\epsilon)$.

###### 2) $E = \varnothing$

L'automa ${} {\color{orchid}{A_{\varnothing}}} = \langle \{i, f\}, \{a\}, \delta, i, \{f\} \rangle$ è descritto dal seguente diagramma:

![](https://i.imgur.com/xdZgWEI.png)

Le cui transizioni sono:

$$\begin{aligned} \delta(i, \epsilon) &= \varnothing & \delta(i, a) &= \varnothing \\ \delta(f, \epsilon) &= \varnothing & \delta(f, a) &= \varnothing \end{aligned}$$

${} {\color{orchid}{A_{\varnothing}}}$ <u>rispetta tutte le proprietà</u>, mentre $L({\color{orchid}{A_{\varnothing}}}) = \varnothing = L(\varnothing)$.

###### 3) $E = a$

L'automa ${} {\color{orchid}{A_{a}}} = \langle \{i, f\}, \{a\}, \delta, i, \{f\} \rangle$ è descritto dal seguente diagramma:

![](https://i.imgur.com/N4p4xPF.png)

Le cui transizioni sono:

$$\begin{aligned} \delta(i, \epsilon) &= \varnothing & \delta(i, a) &= \{f\} \\ \delta(f, \epsilon) &= \varnothing & \delta(f, a) &= \varnothing \end{aligned}$$

${} {\color{orchid}{A_{a}}}$ <u>rispetta tutte le proprietà</u>, mentre $L({\color{orchid}{A_{a}}}) = \{a\} = L(a)$.

##### Passi induttivi

Per **ipotesi induttiva**, siano dati gli automi per le <u>sottoespressioni</u> $\color{aqua}{R}$ e $\color{lightgreen}{S}$ con <u>insiemi di stati disgiunti</u> ($\;Q_{R} \cap Q_{S} = \varnothing\;$):

$${\color{aqua}{A_{R} = \langle Q_{R}, \Sigma_{R}, \delta_{R}, i_{R}, \{f_{R}\} \rangle}} \;\to\; L({\color{aqua}{A_{R}}}) = L({\color{aqua}{R}}) \qquad \text{e} \qquad {\color{lightgreen}{A_{S} = \langle Q_{S}, \Sigma_{S}, \delta_{S}, i_{S}, \{f_{S}\} \rangle}} \;\to\; L({\color{lightgreen}{A_{S}}}) = L({\color{lightgreen}{S}})$$

###### Unione ($E = R + S$)

Nell'**unione**, l'automa $\;{\color{orchid}{A_{R+S}}} = \langle Q_{R} \cup Q_{S} \cup \{i, f\}, \Sigma_{R} \cup \Sigma_{S}, \delta, i, \{f\} \rangle\;$ si traduce nel seguente diagramma di transizione:

![](https://i.imgur.com/w2YJHgn.png)

Definizione di $\delta$:

![](https://i.imgur.com/4pJXQ9r.png)

![](https://i.imgur.com/3iqfpmz.png)

> [!info] Dimostrazione
> Per dimostrare che $L({\color{orchid}{A_{R+S}}}) = L({\color{aqua}{R}} + {\color{lightgreen}{S}})$, si prova la doppia implicazione ($\iff$) per una stringa $w = a_{1}\dots a_{n}$:
> 1) **($\implies$)** Dato $w = a_{1}\dots a_{n} \in L({\color{orchid}{A_{R+S}}})$, esiste una computazione accettante in ${\color{orchid}{A_{R+S}}}$ della forma:
>    $$i \xrightarrow{\epsilon} \underbrace{\bar{i} \xrightarrow{a_{1}} \dots \xrightarrow{a_{n}} \bar{f}}_{\pi} \xrightarrow{\epsilon} f$$
>    Poiché $Q_{R} \cap Q_{S} = \varnothing$ e non ci sono archi tra i due automi, $\pi$ contiene **solo stati in $Q_{R}$** (computazione accettante in ${\color{aqua}{A_{R}}}$) oppure **solo stati in $Q_{S}$** (computazione accettante in ${\color{lightgreen}{A_{S}}}$); per ipotesi induttiva segue:
>    $$w \in L({\color{aqua}{A_{R}}}) \text{ o } w \in L({\color{lightgreen}{A_{S}}}) \implies w \in L({\color{aqua}{A_{R}}}) \cup L({\color{lightgreen}{A_{S}}}) = L({\color{aqua}{R}}) \cup L({\color{lightgreen}{S}}) = L({\color{aqua}{R}} + {\color{lightgreen}{S}})$$
> 2) **($\Longleftarrow$)** Dato $w = a_{1}\dots a_{n} \in L({\color{aqua}{R}} + {\color{lightgreen}{S}})$, per definizione e ipotesi induttiva si ha $w \in L({\color{aqua}{R}}) \text{ o } w \in L({\color{lightgreen}{S}}) \implies w \in L({\color{aqua}{A_{R}}}) \text{ o } w \in L({\color{lightgreen}{A_{S}}})$. Supponendo $w \in L({\color{aqua}{A_{R}}})$ (il caso $w \in L({\color{lightgreen}{A_{S}}})$ è analogo), esiste una computazione accettante in ${\color{aqua}{A_{R}}}$ che si estende direttamente a una computazione accettante in ${\color{orchid}{A_{R+S}}}$:
>    $$i_{R} \xrightarrow{a_{1}} \dots \xrightarrow{a_{n}} f_{R} \quad \implies \quad i \xrightarrow{\epsilon} i_{R} \xrightarrow{a_{1}} \dots \xrightarrow{a_{n}} f_{R} \xrightarrow{\epsilon} f$$

![](https://i.imgur.com/J928ILJ.png)

![](https://i.imgur.com/UqHo7b7.png)

###### Concatenazione ($E = RS$)

Nella **concatenazione**, l'automa $\;{\color{orchid}{A_{RS}}} = \langle Q_{R} \cup Q_{S}, \Sigma_{R} \cup \Sigma_{S}, \delta, i_{R}, \{f_{S}\} \rangle\;$ si traduce nel seguente diagramma di transizione:

![](https://i.imgur.com/n4a2pYW.png)

Definizione di $\delta$:

![](https://i.imgur.com/ZcCwiz0.png)

![](https://i.imgur.com/VtiErJU.png)

> [!info] Dimostrazione
> Per dimostrare che $L({\color{orchid}{A_{RS}}}) = L({\color{aqua}{R}}{\color{lightgreen}{S}})$, si prova la doppia implicazione ($\iff$) per una stringa $w$:
> 1) **($\implies$)** Dato $w \in L({\color{orchid}{A_{RS}}})$, poiché $Q_{R} \cap Q_{S} = \varnothing$ e l'unico arco da $Q_{R}$ a $Q_{S}$ è $f_{R} \xrightarrow{\epsilon} i_{S}$ (senza archi di ritorno), ogni computazione accettante di $w$ si spezza in due tratti $\pi_{1}$ (in $Q_{R}$) e $\pi_{2}$ (in $Q_{S}$) con $w = uv$:
>    $$\underbrace{i_{R} \xrightarrow{u} f_{R}}_{\pi_{1}} \xrightarrow{\epsilon} \underbrace{i_{S} \xrightarrow{v} f_{S}}_{\pi_{2}}$$
>    Dunque $\pi_{1}$ accetta $u$ in ${\color{aqua}{A_{R}}}$ e $\pi_{2}$ accetta $v$ in ${\color{lightgreen}{A_{S}}}$; per ipotesi induttiva segue:
>    $$u \in L({\color{aqua}{A_{R}}}) = L({\color{aqua}{R}}) \;\text{ e }\; v \in L({\color{lightgreen}{A_{S}}}) = L({\color{lightgreen}{S}}) \implies w = uv \in L({\color{aqua}{R}}) \cdot L({\color{lightgreen}{S}}) = L({\color{aqua}{R}}{\color{lightgreen}{S}})$$
> 2) **($\Longleftarrow$)** Dato $w \in L({\color{aqua}{R}}{\color{lightgreen}{S}}) = L({\color{aqua}{R}}) \cdot L({\color{lightgreen}{S}})$, esistono $u \in L({\color{aqua}{R}})$ e $v \in L({\color{lightgreen}{S}})$ tali che $w = uv$. Per ipotesi induttiva esistono $i_{R} \xrightarrow{u} f_{R}$ in ${\color{aqua}{A_{R}}}$ e $i_{S} \xrightarrow{v} f_{S}$ in ${\color{lightgreen}{A_{S}}}$; unendole con $f_{R} \xrightarrow{\epsilon} i_{S}$ si ottiene la computazione accettante in ${\color{orchid}{A_{RS}}}$:
>    $$i_{R} \xrightarrow{u} f_{R} \xrightarrow{\epsilon} i_{S} \xrightarrow{v} f_{S}$$

###### Star ($E = R^{*}$)

In ***star***, l'automa $\;{\color{orchid}{A_{R^{*}}}} = \langle Q_{R} \cup \{i, f\}, \Sigma_{R}, \delta, i, \{f\} \rangle\;$ si traduce nel seguente diagramma di transizione:

![](https://i.imgur.com/DmhyI2K.png)

Definizione di $\epsilon$:

![](https://i.imgur.com/rxrNB4O.png)

> [!info] Dimostrazione
> Per dimostrare che $L({\color{orchid}{A_{R^{*}}}}) = L({\color{aqua}{R}}^{*})$, si prova la doppia implicazione ($\iff$) distinguendo i 2 possibili percorsi da $i$ a $f$:
> 1) **($\implies$)** Dato $w \in L({\color{orchid}{A_{R^{*}}}}$): se $w = \epsilon$, la computazione usa l'arco diretto $i \xrightarrow{\epsilon} f$ e vale $\epsilon \in L({\color{aqua}{R}})^{0} \subseteq L({\color{aqua}{R}}^{*})$. Se $w \neq \epsilon$, la computazione attraversa $k \ge 1$ volte ${\color{aqua}{A_{R}}}$ usando $k - 1$ volte l'arco di ritorno $f_{R} \xrightarrow{\epsilon} i_{R}$, scomponendo $w = w_{1}w_{2}\dots w_{k}$:
>    $$i \xrightarrow{\epsilon} \underbrace{i_{R} \xrightarrow{w_{1}} f_{R}}_{\pi_{1}} \xrightarrow{\epsilon} \underbrace{i_{R} \xrightarrow{w_{2}} f_{R}}_{\pi_{2}} \xrightarrow{\epsilon} \dots \xrightarrow{\epsilon} \underbrace{i_{R} \xrightarrow{w_{k}} f_{R}}_{\pi_{k}} \xrightarrow{\epsilon} f$$
>    Ogni tratto $\pi_{j}$ accetta $w_{j}$ in ${\color{aqua}{A_{R}}}$, quindi per ipotesi induttiva $w_{j} \in L({\color{aqua}{A_{R}}}) = L({\color{aqua}{R}})$ per ogni $j$, da cui $w = w_{1}\dots w_{k} \in L({\color{aqua}{R}})^{k} \subseteq L({\color{aqua}{R}}^{*})$.
> 2) **($\Longleftarrow$)** Dato $w \in L({\color{aqua}{R}}^{*})$: se $w = \epsilon$ si usa il cammino diretto $i \xrightarrow{\epsilon} f$. Se $w \in L({\color{aqua}{R}})^{k}$ con $k \ge 1$, allora $w = w_{1}\dots w_{k}$ con ogni $w_{j} \in L({\color{aqua}{R}}) = L({\color{aqua}{A_{R}}})$; concatenando $i \xrightarrow{\epsilon} i_{R}$, le $k$ computazioni accettanti di ${\color{aqua}{A_{R}}}$ separate da $f_{R} \xrightarrow{\epsilon} i_{R}$ e l'uscita $f_{R} \xrightarrow{\epsilon} f$, si ottiene la computazione accettante di $w$ in ${\color{orchid}{A_{R^{*}}}}$.

###### Parentesi ($E = (R)$)

Parentesi danno solo gerarchia, non alterano il linguaggio definito:

![](https://i.imgur.com/IUjhAFc.png)

##### Complessità

Spiegare albero che però non serve a un cazzo + dire complessità.

###### Complessità della costruzione di $A_{R}$ (con $|R|$ = dimensione dell'ER)

- Numero di stati: $n \le 2 \cdot |R|$ (ogni nodo dell'albero sintattico aggiunge al massimo 2 nuovi stati),
- Numero di transizioni: $m \le 4 \cdot |R|$ (i casi peggiori sono $+$ e $*$, che aggiungono al massimo 4 nuove transizioni),
- Dimensione totale dell'automa: $\mathcal{O}(|R|)$ (lineare nella dimensione dell'ER),
- Tempo di costruzione: $\mathcal{O}(|R|)$ (ogni nodo richiede tempo costante usando strutture dati adeguate per stati e transizioni).

##### Proprietà algebriche

Da pagina 39

(in java non serve a un cazzo)

---

Prossima lezione: [[]]

