# Lezione 4

### Equivalenza

Obiettivo: dimostrare che DFA e NFA riconoscono la stessa classe di linguaggi (regolari); per farlo si seguono 2 direzioni:

- Dato un **DFA** $\color{aqua}{D}$, esiste un **NFA** $\color{lightcoral}{N_{D}}$ tale che $L({\color{lightcoral}{N_{D}}}) = L({\color{aqua}{D}})$.
- Dato un **NFA** $\color{lightcoral}{N}$, esiste un **DFA** $\color{aqua}{D_{N}}$ tale che $L({\color{aqua}{D_{N}}}) = L({\color{lightcoral}{N}})$.

#### Da DFA a NFA

Un **DFA** può essere visto come un caso particolare di NFA in cui ogni transizione restituisce un <u>insieme di 1 elemento</u>. Dato quindi un DFA $\color{aqua}{D = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$, l'<u>NFA equivalente</u> è $\color{lightcoral}{N_{D} = \langle Q, \Sigma, \delta_{N}, q_{0}, F \rangle}$ dove l'unica cosa che cambia è $\color{yellow}{\delta}$ che diventa:

$${\color{lightcoral}{\delta_{N}}}(q,a) = \{{\color{aqua}{\delta}}(q,a)\}$$

> [!example] Esempio
> Il seguente DFA $D$:
> ![](https://i.imgur.com/VvRy3M4.png)
> Corrisponde all'NFA $N_{D}$ definito dalla seguente funzione di transizione:
> ![](https://i.imgur.com/5FKVnb6.png)

##### Dimostrazione DFA-NFA

Dimostrare che l'NFA $N_{D}$ è **equivalente** al DFA $D$ significa dimostrare che tali <u>riconoscono lo stesso linguaggio</u>.

###### Lemma

Si introduce il seguente **lemma**: dato un DFA $\color{aqua}{D = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$, sia $\color{lightcoral}{N_{D} = \langle Q, \Sigma, \delta_{N}, q_{0}, F \rangle}$ l'NFA equivalente; allora:

$$\forall w \in \Sigma^{*} : {\color{aqua}{\hat{\delta}_{N}(q_{0},w)}} = \{{\color{lightcoral}{\hat{\delta}(q_{0},w)}}\}$$

Si può dimostrare questo per induzione:

- **Passo base** ($w = \epsilon$): (per definizione di entrambe le funzioni $\hat\delta$) si ha che:

  ![187](https://i.imgur.com/O8a2nQI.png)

  Quindi ${\color{aqua}{\hat{\delta}_{N}(q_{0},\epsilon)}} = \{{\color{lightcoral}{\hat{\delta}(q_{0},\epsilon)}}\}$ confermato.

- **Passo induttivo** ($|w| > 0$): dato che $w = xa$ (con $x \in \Sigma^{*}$ e $a \in \Sigma$), l'<u>ipotesi induttiva</u> è $\;{\color{aqua}{\hat{\delta}_{N}(q_{0},x)}} = \{{\color{lightcoral}{\hat{\delta}(q_{0},x)}}\}\;$, 

###### Teorema

##### Da NFA a DFA

---

Prossima lezione: [[]]

