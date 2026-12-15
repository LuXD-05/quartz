# Lezione 4

### Equivalenza

Obiettivo: dimostrare che DFA e NFA riconoscono la stessa classe di linguaggi (regolari); per farlo si seguono 2 direzioni:

- Dato un **DFA** $\color{lightcoral}{D}$, esiste un **NFA** ${} \color{aqua}{N_{D}} {}$ tale che ${} L({\color{aqua}{N_{D}}}) = L({\color{lightcoral}{D}}) {}$.
- Dato un **NFA** $\color{aqua}{N}$, esiste un **DFA** ${} \color{lightcoral}{D_{N}} {}$ tale che $L({\color{lightcoral}{D_{N}}}) = L({\color{aqua}{N}})$.

#### Da DFA a NFA

Un **DFA** può essere visto come un caso particolare di NFA in cui ogni transizione restituisce un <u>insieme di 1 elemento</u>. Dato quindi un DFA $\color{lightcoral}{D = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$, l'<u>NFA equivalente</u> è ${} \color{aqua}{N_{D} = \langle Q, \Sigma, \delta_{N}, q_{0}, F \rangle} {}$ dove l'unica cosa che cambia è $\color{yellow}{\delta}$ che diventa:

$${\color{aqua}{\delta_{N}}}(q,a) = \{{\color{lightcoral}{\delta}}(q,a)\}$$

> [!example] Esempio
> Il seguente DFA $D$:
> ![](https://i.imgur.com/VvRy3M4.png)
> Corrisponde all'NFA $N_{D}$ definito dalla seguente funzione di transizione:
> ![](https://i.imgur.com/5FKVnb6.png)

##### Dimostrazione DFA-NFA

Dimostrare che l'NFA $N_{D}$ è **equivalente** al DFA $D$ significa dimostrare che tali <u>riconoscono lo stesso linguaggio</u>.

###### Lemma DFA-NFA

Si introduce il seguente **lemma**: dato un DFA $\color{lightcoral}{D = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$, sia $\color{aqua}{N_{D} = \langle Q, \Sigma, \delta_{N}, q_{0}, F \rangle}$ l'NFA equivalente; allora:

$$\forall w \in \Sigma^{*} : {\color{aqua}{\hat{\delta}_{N}(q_{0},w)}} = \{{\color{lightcoral}{\hat{\delta}(q_{0},w)}}\}$$

Si può dimostrare questo per induzione:

- **Passo base** ($w = \epsilon$): (per definizione di entrambe le funzioni $\hat\delta$) si ha che:

  ![187](https://i.imgur.com/O8a2nQI.png)

  Quindi ${\color{aqua}{\hat{\delta}_{N}(q_{0},\epsilon)}} = \{{\color{lightcoral}{\hat{\delta}(q_{0},\epsilon)}}\}$ confermato.

- **Passo induttivo** ($|w| > 0$): si ha $w = xa$ (con $x \in \Sigma^{*}$ e $a \in \Sigma$) e, per la <u>base</u>, l'ipotesi è $\;{\color{aqua}{\hat{\delta}_{N}(q_{0},x)}} = \{{\color{lightcoral}{\hat{\delta}(q_{0},x)}}\}\;$; si procede così:

  $$\displaystyle {\color{yellow}{\hat\delta_{N}(q_{0},xa)}} = \bigcup_{p \,\in\, {\color{aqua}{\hat{\delta}_{N}(q_{0},x)}}} \delta_{N}(p, a) = \bigcup_{p \,\in\, {\color{yellow}{\{}}{\color{lightcoral}{\hat{\delta}(q_{0},w)}}{\color{yellow}{\}}}} \delta_{N}(p, a) = {\color{aqua}{\delta_{N}}}(\hat\delta(q_{0},x),a) = \{{\color{lightcoral}{\delta}}(\,\hat\delta(q_{0},x)\,,a)\} = {\color{yellow}{\{\hat\delta(q_{0},xa)\}}}$$

> [!info] Spiegazione passo induttivo
> Si sta cercando di capire a cosa corrisponde $\hat\delta_{N}(q_{0},xa)$ dell'NFA cercando di trovarne il corrispettivo in DFA; perciò dalla base si fissa l'ipotesi:
> $$\;{\color{aqua}{\hat{\delta}_{N}(q_{0},x)}} = \{{\color{lightcoral}{\hat{\delta}(q_{0},x)}}\}\;$$
> Sulla quale ci si basa per i seguenti passi:
> 1) Per [[3 - NFA#Funzione di transizione estesa|definizione]] di $\hat\delta_{N}$, si fa l'<u>unione delle transizioni</u> su $a$ con ${} \color{lightgreen}{p} {}$ = ogni singolo stato dato da $\hat\delta_{N}(q_{0},x)$ in precedenza,
> 2) Data l'ipotesi induttiva, si sostituisce ${\color{aqua}{\hat{\delta}_{N}(q_{0},x)}}$ con $\{{\color{lightcoral}{\hat{\delta}(q_{0},x)}}\}$,
> 3) Dato che l'insieme $\{{\color{lightcoral}{\hat{\delta}(q_{0},x)}}\}$ ha <u>1 solo elemento</u>, si fa ${} \color{aqua}{\hat{\delta}_{N}} {}$ solo sulla $p = {\color{lightcoral}{\hat{\delta}(q_{0},x)}}$ (sostituendola in $\delta_{N}(p,a)$),
> 4) Per [[#Da DFA a NFA|definizione]] di $\delta_{N}$ si riscrive la transizione come **insieme** <u>composto dal singolo stato del DFA</u> ($\{{\color{lightcoral}{\delta}}(\,\hat\delta(q_{0},x)\,,a)\}$),
> 5) Per [[2 - DFA#Funzione di transizione estesa|definizione]] (passo induttivo) di $\hat\delta$ fare le transizioni con la stringa $x$ per poi fare quella con $a$ corrisponde a farle tutte direttamente ($\{\hat\delta(q_{0},xa)\}$),
> 6) Dato che sia per il passo base sia per il passo induttivo la relazione tra $\hat\delta$ e $\hat\delta_{N}$ corrisponde, il lemma è dimostrato.

###### Teorema DFA-NFA

Dato un DFA $\color{lightcoral}{D = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$, sia $\color{aqua}{N_{D} = \langle Q, \Sigma, \delta_{N}, q_{0}, F \rangle}$ l'automa costruito a partire da $D$; allora:

$$L({\color{aqua}{N_{D}}}) = L({\color{lightcoral}{D}})$$

Ciò si dimostra facendo vedere che $\;\forall w \in \Sigma^{*} \;\;\to\;\; {\color{lightcoral}{w \in L(D)}} \iff {\color{aqua}{w \in L(N_{D})}}\;$ (ovvero che <u>qualsiasi</u> $\color{lightgreen}{w}$ è <u>accettata da entrambi</u> $\color{lightcoral}{D}$ e $\color{aqua}{N_{D}}$):

$${\color{lightcoral}{w \in L(D)}} \iff \hat\delta(q_{0},w) \in F \iff \{\hat\delta(q_{0},w)\} \cap F \neq \varnothing \iff \hat\delta_{N}(q_{0},w) \cap F \neq \varnothing \iff {\color{aqua}{w \in L(N_{D})}}$$

> [!info] Spiegazione teorema
> Bisogna dimostrare $\color{lightcoral}{D}$ e $\color{aqua}{N_{D}}$ accettano lo stesso linguaggio ($L$); e ciò si fa dimostrando che se una $w$ è accettata da $\color{lightcoral}{D}$ allora deve essere anche accettata da $\color{aqua}{N_{D}}$ (con $\iff$):
> 1) Per [[2 - DFA#Stringa accettata|definizione]] di **stringa accettata** in DFA, dire che ${} \color{lightcoral}{w \in L(D)} {}$ = dire che è accettata = dire che se letta tutta porta ad uno stato finale $\in F$,
> 2) Si riscrive la formula in forma insiemistica (se un elemento $x$ appartiene all'insieme $F$, l'intersezione tra $\{x\}$ ed $F$ non può essere vuota),
> 3) Per il [[#Lemma DFA-NFA|lemma]] precedente, si sostituisce $\{\hat\delta(q_{0},w)\}$ per avere $\hat\delta_{N}(q_{0},w) \cap F \neq \varnothing$ (riscritto in forma con $\hat\delta_{N}$),
> 4) Per [[3 - NFA#Accettazione|definizione]] di **stringa accettata** in NFA, dire $\hat\delta_{N}(q_{0},w) \cap F \neq \varnothing$ = dire che $w$ è accettata = dire ${\color{aqua}{w \in L(N_{D})}}$,
> 5) Dato che i "*se e solo se*" ($\iff$) sono validi, il teorema è dimostrato.

#### Da NFA a DFA

Dato un **NFA** $\color{aqua}{N = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$ è possibile costruire un **DFA** $\color{lightcoral}{D_{N} = \langle Q_{D}, \Sigma, \delta_{D}, \{q_{0}\}, F_{D} \rangle}$ che simula in parallelo tutte le possibili computazioni di $\color{aqua}{N}$. $\color{lightcoral}{D_{N}}$ invece ha:

- ${} \color{lightcoral}{Q_{D}} {}$: <u>tutti i possibili sottoinsiemi degli stati</u> di $\color{aqua}{N}$ ($2^{Q}$),
- $\color{lightcoral}{\Sigma}$: (uguale a $\color{aqua}{\Sigma}$),
- $\color{lightcoral}{\delta_{D}}$: **funzione di transizione** ($Q_{D} \times \Sigma \to Q_{D}$),
- $\color{lightcoral}{\{q_{0}\}}$: è lo **stato iniziale** (insieme),
- $\color{lightcoral}{F_{D}}$: <u>tutti i possibili sottoinsiemi</u> ($S$) che <u>contengono</u> almeno <u>1 stato finale</u> dell'NFA ($S \cap F \neq \varnothing)$.

> [!info] Nota
> Un esempio visuale della trasformazione in DFA è il seguente (data $w = 11101$):
> ![](https://i.imgur.com/fPN9e5C.png)
> Si tratta quindi non più di mappare ogni singolo possibile percorso ottenibile leggendo la stringa $w$ 1 simbolo alla volta, bensì di raggruppare, per ogni simbolo di $w$, in un insieme tutti i possibili stati raggiungibili leggendolo, ottenendo tanti insiemi di stati quanti i simboli in $w$.
> Infatti la funzione di transizione $\color{lightcoral}{\delta_{D}}$ è così ridefinita, dato un sottoinsieme $S$ ed un simbolo ${} a$:
> $$\displaystyle\color{yellow}{\delta_{D}(S,a) = \bigcup_{p \,\in\, S} \delta(p,a)}$$
> Ovvero ogni transizione (da $S$ leggendo il simbolo $a$) ritorna l'unione di <u>tutti gli stati raggiungibili dopo aver letto</u> $a$ <u>partendo da ogni stato</u> $p \in S$.

##### Costruzione

Ci sono 2 modi per costruire $\color{lightcoral}{D_{N}}$:

###### Costruzione per sottoinsiemi

Un modo per costruire $\color{lightcoral}{D_{N}}$ si chiama **costruzione per sottoinsiemi** e prevede vari step:

![](https://i.imgur.com/mk5CErm.png)

1\) Costruzione della **tabella di transizione**: si crea la tabella di transizione dell'automa con <u>1 colonna di stato ed 1 per ogni simbolo</u> in $\Sigma$, poi nella colonna **stato** le righe si riempiono in <u>ordine di grandezza</u> con **insiemi** contenenti <u>permutazioni degli stati</u> dell'NFA (partendo da $\varnothing$); e per ognuno di questi in ogni colonna di simbolo $a$ si mettono (dentro 1 insieme) tutti gli stati raggiungibili partendo da ogni stato di $S$ con il simbolo $a$:

![](https://i.imgur.com/cqCYzxn.png)

2\) Si rinominano gli stati uguali nella tabella di transizione appena costruita (per comodità):

![](https://i.imgur.com/8NSlfFh.png)

3\) Si disegnano degli automi con le transizioni corrispondenti alla tabella appena rinominata:

![](https://i.imgur.com/9hIwvyY.png)

4\) Si eliminano gli stati non raggiungibili dallo stato iniziale (qui A, C, D, G, H) e si ritorna alla nomenclatura insiemistica:

![](https://i.imgur.com/37ih6xz.png)

> [!error] Problema
> Questo metodo richiede ogni volta la costruzione di $2^{|Q|}$ righe di tabella per mappare ogni permutazione di stati, perciò di solito si usa un altro metodo.

###### Valutazione differita

Questo metodo è più efficiente del precedente e si basa su un <u>algoritmo</u> che itera sugli **stati raggiungibili** salvati in una struttura $\mathcal{R}$ ed è:

![](https://i.imgur.com/8wc9o8D.png)

Sullo stesso NFA precedente:

![](https://i.imgur.com/mk5CErm.png)

Si ottiene quindi subito una tabella di transizione ottimizzata e contenente solo gli insiemi di stati raggiungibili da $q_{0}$:

![](https://i.imgur.com/bDxTHDy.png)

Coi quali poi si procede normalmente come per sottoinsiemi.

> [!example] Esempio algoritmo
> L'applicazione dell'algoritmo all'automa precedente si sviluppa cosi:
> ![](https://i.imgur.com/mGJG6A1.png)

###### Costruzione alternativa formalizzata

via

![](https://i.imgur.com/0fNZdgG.png)

##### Dimostrazione NFA-DFA

Dimostrare che il DFA $D_{N}$ è **equivalente** all'NFA $N$ significa dimostrare che tali <u>riconoscono lo stesso linguaggio</u>.

###### Lemma NFA-DFA

Si introduce il seguente **lemma**: dato un NFA $\color{aqua}{N = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$, sia $\color{lightcoral}{D_{N} = \langle Q_{D}, \Sigma, \delta_{D}, \{q_{0}\}, F_{D} \rangle}$ il DFA equivalente; allora:

$$\forall w \in \Sigma^{*} : {\color{lightcoral}{\hat{\delta}_{D}(\{q_{0}\},w)}} = {\color{aqua}{\hat{\delta}(q_{0},w)}}$$

Questo è dimostrabile per induzione:

- **Passo base** ($w = \epsilon$): (per definizione di entrambe le funzioni $\hat\delta$) si ha che:

  ![187](https://i.imgur.com/392daOa.png)

  Quindi ${\color{lightcoral}{\hat{\delta}_{D}(\{q_{0}\},w)}} = {\color{aqua}{\hat{\delta}(q_{0},w)}}$ confermato.

- **Passo induttivo** ($|w| > 0$): si ha $w = xa$ (con $x \in \Sigma^{*}$ e $a \in \Sigma$) e, per la <u>base</u>, l'ipotesi è $\;{\color{lightcoral}{\hat{\delta}_{D}(\{q_{0}\},x)}} = {\color{aqua}{\hat{\delta}(q_{0},x)}}\;$; si procede così:

  $$\displaystyle {\color{yellow}{\hat\delta_{D}(\{q_{0}\},xa)}} = {\color{lightcoral}{\delta_{D}}}({\color{lightcoral}{\hat\delta_{D}}}(\{q_{0}\},x),a) = \bigcup_{p \,\in\, {\color{lightcoral}{\hat{\delta}_{D}(\{q_{0}\},x)}}} \delta(p, a) = \bigcup_{p \,\in\, {\color{aqua}{\hat{\delta}(q_{0},x)}}} \delta(p, a) = {\color{yellow}{\hat\delta(q_{0},xa)}}$$

> [!info] Spiegazione passo induttivo
> Si sta cercando di capire a cosa corrisponde $\hat\delta_{D}(\{q_{0}\},xa)$ del DFA cercando di trovarne il corrispettivo in NFA; perciò dalla base si fissa l'ipotesi:
> $$\;{\color{lightcoral}{\hat{\delta}_{D}(\{q_{0}\},x)}} = {\color{aqua}{\hat{\delta}(q_{0},x)}}\;$$
> Sulla quale ci si basa per i seguenti passi:
> 1) Per [[2 - DFA#Funzione di transizione estesa|definizione]] di ${} {\color{lightcoral}{\hat\delta_{D}}} {}$, leggere $xa$ equivale a leggere $x$ partendo da $\{q_{0}\}$ (il che ritorna un <u>insieme</u>) e poi applicare la transizione ${\color{lightcoral}{\delta_{D}}}$ su $a$,
> 2) Per [[2 - DFA#Funzione di transizione|definizione]] di ${\color{lightcoral}{\delta_{D}}}$, applicarlo a un <u>insieme di stati</u> equivale a fare l'<u>unione delle transizioni</u> $\delta(p,a)$ dell'NFA per ogni stato $\color{lightgreen}{p}$ appartenente a <u>tale insieme</u> (${\color{lightcoral}{\hat\delta_{D}(\{q_{0}\},x)}}$),
> 3) Per l'ipotesi induttiva, si sostituisce ${\color{lightcoral}{\hat{\delta}_{D}(\{q_{0}\},x)}}$ con ${\color{aqua}{\hat{\delta}(q_{0},x)}}$,
> 4) Per [[3 - NFA#Funzione di transizione estesa|definizione]] di ${} {\color{aqua}{\hat{\delta}}}$, fare l'unione delle transizioni su $a$ partendo dagli stati raggiunti con $x$ corrisponde a leggere direttamente tutta la stringa $xa$ ($\hat\delta(q_{0},xa)$).

###### Teorema NFA-DFA

Dato un NFA $\color{aqua}{N = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$, sia $\color{lightcoral}{D_{N} = \langle Q_{D}, \Sigma, \delta_{D}, \{q_{0}\}, F_{D} \rangle}$ l'automa costruito a partire da $D$; allora:

$$L({\color{lightcoral}{D_{N}}}) = L({\color{aqua}{N}})$$

Ciò si dimostra (ricordando che ${\color{lightcoral}{F_{D}}} = \{S \in Q_{D} \;|\; S \cap F \neq \varnothing\}$) facendo vedere che $\;\forall w \in \Sigma^{*} \;\;\to\;\; {\color{aqua}{w \in L(N)}} \iff {\color{lightcoral}{w \in L(D_{N})}}\;$ (<u>qualsiasi</u> $\color{lightgreen}{w}$ è <u>accettata sia da</u> $\color{aqua}{N}$ <u>che da</u> $\color{lightcoral}{D_{N}}$):

$${\color{aqua}{w \in L(N)}} \iff \hat\delta(q_{0},w) \cap F \neq \varnothing \iff \hat\delta_{D}(\{q_{0}\},w) \cap F \neq \varnothing \iff \hat\delta_{D}(\{q_{0}\},w) \in F_{D} \iff {\color{lightcoral}{w \in L(D_{N})}}$$

> [!info] Spiegazione teorema
> Bisogna dimostrare che $\color{aqua}{N}$ e $\color{lightcoral}{D_{N}}$ accettano lo stesso linguaggio ($L$); e ciò si fa dimostrando che se una $w$ è accettata da $\color{aqua}{N}$ allora deve esserlo anche da $\color{lightcoral}{D_{N}}$ (con $\iff$):
> 1) Per [[3 - NFA#Accettazione|definizione]] di **stringa accettata** in NFA, dire che $\color{aqua}{w \in L(N)}$ = dire che l'insieme degli stati raggiunti leggendo $w$ ne contiene almeno 1 finale ($\hat\delta(q_{0},w) \cap F \neq \varnothing$),
> 2) Per il [[#Lemma NFA-DFA|lemma]] precedente, si sostituisce $\hat\delta(q_{0},w)$ con $\hat\delta_{D}(\{q_{0}\},w)$ per ottenere $\hat\delta_{D}(\{q_{0}\},w) \cap F \neq \varnothing$,
> 3) Si riscrive la formula con $\in$ (poiché l'intersezione precedente $\neq \varnothing$, l'insieme contiene almeno 1 stato finale, quindi: $\hat\delta_{D}(\{q_{0}\},w) \in F_{D}$),
> 4) Per [[2 - DFA#Stringa accettata|definizione]] di **stringa accettata** in DFA, dire $\hat\delta_{D}(\{q_{0}\},w) \in F_{D}$ = dire che $w$ porta ad uno stato finale di $D_{N}$ = dire ${\color{lightcoral}{w \in L(D_{N})}}$.

##### Sottoinsiemi: caso sfavorevole

Esistono dei linguaggi in cui la costruzione per sottoinsiemi NFA-DFA (che porta da $|Q|$ stati a $2^{|Q|}$) non è riducibile ai soli stati utili attraversati. Considerando un caso dove $w$ ha una lunghezza indeterminata e l'$n$-esimo simbolo ($a_{n}$) <u>dalla fine</u> della stringa è $1$:

$${\color{lightgreen}{L^{n}}} = \{w \in \{0,1\}^{*} \;|\; {\color{yellow}{|w| \geq n}} \,\;\text{e}\;\, {\color{yellow}{a_{n} = 1}}\}$$

Si ha che ogni $w \in L^{n}$ (dato $k \geq 0$ e $a_{i}, b_{j} \in \{0,1\}$) ha la seguente forma:

$$w = a_{1} \ldots a_{k} \,{\color{yellow}{1}}\, b_{1} \ldots b_{n-1}$$

Poi avendo anche $\color{aqua}{N^{n}}$ l'NFA così definito:

![](https://i.imgur.com/nesr6Ys.png)

Si ha che $L(N^{n}) = L^{n}$ e $|Q_{N^{n}}| = n+1$; quindi che la dimensione (n° di stati) dell'automa è **linearmente correlata** col linguaggio riconosciuto.

> [!important] Teorema
> In tale caso, **non esiste** alcun **DFA** con <u>meno di</u> $2^{n}$ stati che riconosca $L^{n}$.

###### Costruzione di $S$

Ragionando <u>per assurdo</u>, si suppone che esista effettivamente un DFA $\color{lightcoral}{D}$ equivalente a ${} \color{aqua}{N^{n}}$ con $|Q| < 2^{n}$ stati tale che $L(D) = L^{n}$. In tal caso si considera:

$$S = \{w \in \{0,1\}^{*} \;|\; |w| = n\}$$

(Insieme delle stringhe lunghe esattamente $n$, quindi non considerando i simboli da $a_{1}$ ad $a_{k}$ incluso) che ha 2 proprietà:

1) Esistono $|S| = 2^{n}$ stringhe <u>diverse</u> in $S$,
2) Dato che in $\color{lightcoral}{D}$ si ha $|Q| < 2^{n}$, devono esistere almeno 2 stringhe $w_{1},w_{2} \in S$ <u>diverse</u> tali che: $\color{yellow}{\hat\delta(q_{0},w_{1}) = \hat\delta(q_{0},w_{2})}$ (ovvero che <u>portino allo stesso stato finale</u>).

> [!info] Prima differenza
> Avendo $w_{1} = a_{1} \ldots a_{n}$ e $w_{2} = b_{1}\ldots b_{n}$ e dato che $w_{1} \neq w_{2}$, si indica con $k$ l'**indice** della <u>prima posizione</u> in cui i <u>2 bit delle stringhe sono diversi</u> ($\color{yellow}{a_{k} \neq b_{k}}$).

###### Caso $k = 1$

In caso che $\color{lightgreen}{k = 1}$ si hanno $\;w_{1} = {\color{yellow}{1}}\ldots\;$ e $\;w_{2} = {\color{yellow}{0}}\ldots\;$ (o viceversa), quindi siccome si ipotizza che $L(D) = L^{n}$, $\color{lightgreen}{D \;\text{accetta}\; w_{1}}$ e $\color{lightcoral}{D \;\text{rifiuta}\; w_{2}}$ (o viceversa). 

Questo **viola** la <u>proprietà 2</u> di $S$, in quanto 2 stringhe con $k = 1$ saranno sempre <u>una accettata e l'altra no</u>; quindi è sempre necessario che: $k \neq 1$.

###### Caso $k > 1$

In caso che $\color{lightgreen}{k > 1}$ si hanno (e il caso simmetrico in $a_{k}$ e $b_{k}$):

![](https://i.imgur.com/OyYmD6X.png)

Per la dimostrazione, si considerino le stringhe $w_{1}'$ e $w_{2}'$ che <u>aggiungono</u> $k-1$ <u>zeri in coda</u> alle rispettive $w_{1}$ e $w_{2}$ (indicato con $0^{k-1}$) come segue:

![562](https://i.imgur.com/0ZCoBtz.png)

Questo implica che i simboli $a_{k}$ e $b_{k}$ sono ad $n$ posizioni dalla fine, permettendo (dato che i simboli prima di $k$ sono ignorabili come si vede dall'automa) di tornare al caso precedente in quanto ${} \color{lightgreen}{D \;\text{accetta}\; w_{1}'}$ e $\color{lightcoral}{D \;\text{rifiuta}\; w_{2}'}$ (o viceversa) seppur terminano con lo stesso stato finale.

Questo **viola** ancora la <u>proprietà 2</u> di $S$ siccome per qualsiasi $k > 1$, le 2 stringhe saranno <u>ancora una accettata e l'altra no</u>.

> [!important] Dimostrazione
> Dato che 2 stringhe $\in S$ e differenti di 1 bit ad un qualsiasi indice $k$ non condurranno mai allo <u>stesso stato finale</u> (perché accettate alterne), l'ipotesi $|Q| < 2^{n}$ porta sempre ad una **contraddizione**, quindi il [[#Sottoinsiemi caso sfavorevole|teorema]] è dimostrato corretto.

##### Ricerca di keyword

?

![497](https://i.imgur.com/MWDdQAJ.png)

---

Prossima lezione: [[]]

