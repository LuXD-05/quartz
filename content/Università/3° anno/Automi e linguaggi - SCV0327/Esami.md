# Esami

## Teoria

### Parte A - Nozioni e definizioni

##### (5) Definizione di espressione regolare e relativa semantica

Si fornisca la definizione di espressione regolare con la relativa semantica (linguaggio generato).

###### Risposta

Un'**espressione regolare** (**ER**) $E$ su un alfabeto $\Sigma$ e il relativo **linguaggio generato** $L(E)$ sono definiti induttivamente:

- **Casi base**: $L(\epsilon) = \{\epsilon\}$, $L(\varnothing) = \varnothing$, e $\forall a \in \Sigma : L(a) = \{a\}$.
- **Casi induttivi** (date due ER $R$ e $S$):
  - **Unione**: $L(R + S) = L(R) \cup L(S)$,
  - **Concatenazione**: $L(RS) = L(R) \cdot L(S)$,
  - **Star (Kleene)**: $L(R^{*}) = (L(R))^{*}$,
  - **Parentesi**: $L((R)) = L(R)$.

##### (3) Derivazione in 0 o più passi per le grammatiche libere dal contesto (CFG)

Si fornisca la definizione di derivazione in 0 o più passi per le grammatiche libere dal contesto (CFG).

###### Risposta

Data una CFG $G = \langle V, T, P, S \rangle$ e due stringhe $\alpha, \beta \in (V \cup T)^{*}$, la relazione di **derivazione in 0 o più passi** $\alpha \Rightarrow^{*}_{G} \beta$ è definita induttivamente:

- **Base** (0 passi): $\alpha \Rightarrow^{*}_{G} \alpha$ per ogni $\alpha \in (V \cup T)^{*}$.
- **Induzione** ($n \ge 1$ passi): se $\alpha \Rightarrow^{*}_{G} \gamma$ e $\gamma \Rightarrow_{G} \beta$, allora $\alpha \Rightarrow^{*}_{G} \beta$.

##### (3) Linguaggio ricorsivamente enumerabile e linguaggio decidibile

Si forniscano le definizioni di linguaggio ricorsivamente enumerabile e di linguaggio decidibile.

###### Risposta

Dato un alfabeto $\Sigma$ e un linguaggio $L \subseteq \Sigma^{*}$:

- **Linguaggio ricorsivamente enumerabile (RE)**: $L$ è ricorsivamente enumerabile se esiste una Macchina di Turing $M$ tale che $L = L(M)$ (cioè $M$ accetta ogni $w \in L$, mentre su $w \notin L$ può rifiutare o non terminare mai).
- **Linguaggio decidibile (ricorsivo)**: $L$ è decidibile se esiste una Macchina di Turing $M$ che <u>termina sempre su ogni input</u> $w \in \Sigma^{*}$ e tale che $L = L(M)$ (accetta se $w \in L$, rifiuta arrestandosi se $w \notin L$).

##### (2) Definizione di NFA e funzione di transizione estesa

Si fornisca la definizione di NFA e la definizione di funzione di transizione estesa per gli NFA.

###### Risposta

Un **NFA** è una 5-upla $N = \langle Q, \Sigma, \delta, q_{0}, F \rangle$ dove $Q$ è l'insieme finito degli stati, $\Sigma$ è l'alfabeto di input, $\delta : Q \times \Sigma \to 2^{Q}$ è la funzione di transizione, $q_{0} \in Q$ è lo stato iniziale e $F \subseteq Q$ è l'insieme degli stati finali.

La **funzione di transizione estesa** $\hat{\delta} : Q \times \Sigma^{*} \to 2^{Q}$ è definita per induzione su $|w|$:

- **Base** ($w = \epsilon$): $\hat{\delta}(q, \epsilon) = \{q\}$.
- **Induzione** ($w = xa$, con $x \in \Sigma^{*}$ e $a \in \Sigma$): $\hat{\delta}(q, xa) = \bigcup_{p \in \hat{\delta}(q, x)} \delta(p, a)$.

##### (2) Definizione di Macchina di Turing e linguaggio accettato

Si fornisca la definizione di Macchina di Turing e di linguaggio accettato da una macchina di Turing.

###### Risposta

Una **Macchina di Turing** (**MdT**) è una 7-upla $M = \langle Q, \Sigma, \Gamma, \delta, q_{0}, B, F \rangle$ dove $Q$ è l'insieme finito degli stati, $\Sigma \subset \Gamma$ è l'alfabeto di input, $\Gamma$ è l'alfabeto del nastro, $\delta : Q \times \Gamma \to Q \times \Gamma \times \{L, R\}$ è la funzione di transizione, $q_{0} \in Q$ è lo stato iniziale, $B \in \Gamma \setminus \Sigma$ è il simbolo blank e $F \subseteq Q$ è l'insieme degli stati finali.

Il **linguaggio accettato** da $M$ è l'insieme delle stringhe su $\Sigma$ che portano $M$ in uno stato finale:

$$L(M) = \{w \in \Sigma^{*} \mid q_{0}w \vdash^{*}_{M} \alpha p \beta \text{ con } p \in F, \; \alpha, \beta \in \Gamma^{*}\}$$

##### (1) Definizione di Grammatica Context-Free e derivazione in 1 passo

Si forniscano le definizioni di Grammatica Context-Free e di derivazione in 1 passo in una Grammatica Context-Free.

###### Risposta

Una **Grammatica Context-Free** (**CFG**) è una 4-upla $G = \langle V, T, P, S \rangle$ dove $V$ è l'insieme finito delle variabili (non terminali), $T$ è l'insieme finito dei terminali ($V \cap T = \varnothing$), $P \subseteq V \times (V \cup T)^{*}$ è l'insieme finito delle produzioni ($A \to \alpha$) e $S \in V$ è il simbolo iniziale.

La **derivazione in 1 passo** ($\Rightarrow_{G}$) si definisce come: date $\alpha, \beta \in (V \cup T)^{*}$ e una produzione $A \to \gamma \in P$, vale $\alpha A \beta \Rightarrow_{G} \alpha \gamma \beta$.

### Parte B - Teoremi e dimostrazioni

##### 1) Da NFA a DFA

Enunciare e dimostrare l'equivalenza tra NFA e DFA tramite costruzione per sottoinsiemi.

###### Lemma

###### Teorema

##### 2) Da DFA a NFA (parte solo se)

Enunciare e dimostrare che per ogni DFA esiste un NFA equivalente.

###### Lemma

###### Teorema

##### 3) Caso sfavorevole in costruzione per sottoinsiemi

Esibire e dimostrare un linguaggio riconosciuto da un NFA con $n+1$ stati il cui DFA equivalente richiede almeno $2^{n}$ stati.

###### boh

##### 4) Da espressioni regolari ad $\epsilon$-NFA

Enunciare e dimostrare che per ogni espressione regolare $E$ esiste un $\epsilon$-NFA equivalente (costruzione di McNaughton-Yamada-Thompson).

###### Teorema 3.7

##### 5) Chiusura rispetto alle operazioni booleane (solo versione con De Morgan)

Enunciare e dimostrare la chiusura dei linguaggi regolari rispetto a complemento, intersezione (tramite leggi di De Morgan) e differenza.

###### Teorema 4.4

###### Teorema 4.5

###### Chiusura su $\cap$

###### Teorema 4.10

##### 6) Pumping Lemma per i linguaggi regolari

Enunciare e dimostrare il Pumping Lemma per i linguaggi regolari.

###### Teorema 4.1

##### 7) Applicazioni del Pumping Lemma

Dimostrare tramite Pumping Lemma che il linguaggio $L = \{0^{n}1^{n} \mid n \ge 1\}$ non è regolare.

###### boh (esempio 4.2)

##### 8) Non regolarità di $L_{pr}$

Dimostrare tramite Pumping Lemma che il linguaggio $L_{pr}$ delle stringhe binarie di lunghezza prima non è regolare.

###### boh (esempio 4.3)

##### 9) Non regolarità di $L_{pal}$ su $\{0,1\}$

Dimostrare che il linguaggio $L_{pal} = \{w \in \{0,1\}^{*} \mid w = w^{R}\}$ non è regolare.

###### boh (esempio 5.1.1)

## Pratica

### NFA

##### 09-01-2019

![](https://i.imgur.com/z83hHp7.png)

###### Soluzione

![](https://i.imgur.com/9EUKx53.png)

![](https://i.imgur.com/I3Seyh7.png)

![](https://i.imgur.com/Jz1R9Bn.png)

##### 28-01-2019

![](https://i.imgur.com/hdLiMTK.png)

###### Soluzione

todo

##### 13-02-2019

![](https://i.imgur.com/l1jlNAX.png)

###### Soluzione

todo

##### 10-01-2022

![](https://i.imgur.com/qzb19cs.png)

###### Soluzione

![](https://i.imgur.com/z87WKKD.png)

![](https://i.imgur.com/9CYTkep.png)

##### 25-01-2022

![](https://i.imgur.com/bvM5RiQ.png)

###### Soluzione

![](https://i.imgur.com/RcOioni.png)

##### 13-02-2024

![](https://i.imgur.com/Xe8zlYu.png)

###### Soluzione

todo

### $\epsilon$-NFA

##### 09-01-2019

![](https://i.imgur.com/1JFx2al.png)

###### Soluzione

![](https://i.imgur.com/b4m9Mo0.png)

##### 28-01-2019

![](https://i.imgur.com/i0Va8qu.png)

###### Soluzione

todo

##### 13-02-2019

![](https://i.imgur.com/xDPKqmn.png)

###### Soluzione

todo

##### 10-01-2022

![](https://i.imgur.com/mmahYI9.png)

###### Soluzione

![](https://i.imgur.com/SHePO02.png)

##### 25-01-2022

![](https://i.imgur.com/kJO4wCW.png)

###### Soluzione

![](https://i.imgur.com/SzZVCoU.png)

##### 13-02-2024

![](https://i.imgur.com/ITsh4mA.png)

###### Soluzione

todo

### Espressioni regolari

##### 09-01-2019

Con l'algoritmo di McNaughton-Yamada-Thompson disegnare l'$\epsilon$-NFA corrispondente all'espressione regolare:

$$((0+1)^{*}0(0+1))+1$$
###### Soluzione
![](https://i.imgur.com/MiL1tKV.png)
##### 28-01-2019
Con l'algoritmo di McNaughton-Yamada-Thompson disegnare l'$\epsilon$-NFA corrispondente all'espressione regolare:
$$((0+1)0(0+1)^{*})+1$$

###### Soluzione

todo

##### 13-02-2019

Con l'algoritmo di McNaughton-Yamada-Thompson disegnare l'$\epsilon$-NFA corrispondente all'espressione regolare:

$$((0+1)00^{*})+1$$
###### Soluzione
todo
##### 10-01-2022
Con l'algoritmo di McNaughton-Yamada-Thompson disegnare l'$\epsilon$-NFA corrispondente all'espressione regolare:
$$0^{*}(0+1)^{*}$$

###### Soluzione

![](https://i.imgur.com/rIzv9Ph.png)

##### 25-01-2022

Con l'algoritmo di McNaughton-Yamada-Thompson disegnare l'$\epsilon$-NFA corrispondente all'espressione regolare:

$$0(0+1)^{*}1$$
###### Soluzione
![](https://i.imgur.com/B7fuja4.png)
##### 13-02-2024
Con l'algoritmo di McNaughton-Yamada-Thompson disegnare l'$\epsilon$-NFA corrispondente all'espressione regolare:
$$(01)^{*}00^{*}1$$

###### Soluzione

todo

### CFG e PDA

##### 09-01-2019

![](https://i.imgur.com/8QQQcfc.png)

###### Soluzione

![](https://i.imgur.com/B9DCnqE.png)

##### 28-01-2019

![](https://i.imgur.com/aCjClgT.png)

###### Soluzione

todo

##### 13-02-2019

![](https://i.imgur.com/abmL1j5.png)

###### Soluzione

todo

##### 10-01-2022

![](https://i.imgur.com/fRpJP8X.png)

###### Soluzione

![](https://i.imgur.com/rMAgLSC.png)

![706](https://i.imgur.com/T280q6Z.png)

##### 25-01-2022

![](https://i.imgur.com/raGS0Oj.png)

###### Soluzione

![](https://i.imgur.com/AhYLZNY.png)

![](https://i.imgur.com/7hPkriN.png)

##### 13-02-2024

![](https://i.imgur.com/2gdZYNU.png)

###### Soluzione

todo

### Macchine di Turing

##### 09-01-2019

![](https://i.imgur.com/hZOLqHR.png)

###### Soluzione

![](https://i.imgur.com/hx9hMag.png)

##### 28-01-2019

![](https://i.imgur.com/FxwOsvF.png)

###### Soluzione

todo

##### 13-02-2019

![](https://i.imgur.com/Ie4oH8q.png)

###### Soluzione

todo

##### 10-01-2022

![](https://i.imgur.com/Vhs6WnS.png)

###### Soluzione

![](https://i.imgur.com/vsSYTCF.png)

##### 25-01-2022

![](https://i.imgur.com/yD007LP.png)

###### Soluzione

![](https://i.imgur.com/b9l4V2c.png)

##### 13-02-2024

![](https://i.imgur.com/0nCT44w.png)

###### Soluzione

todo

