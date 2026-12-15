# Lezione 5

### $\epsilon$-NFA

Un $\epsilon$-**NFA** è un'NFA che <u>ammette transizioni su</u> $\epsilon$ permettendo <u>cambi di stato spontanei</u> senza leggere alcun simbolo; il suo **alfabeto** è indicato con $\Sigma_{\epsilon} = \Sigma \cup \{\epsilon\}$.

> [!example] Esempio
> Il seguente è un $\epsilon$-NFA che permette di scrivere numeri decimali positivi e negativi:
> ![](https://i.imgur.com/t9Hk3k2.png)
> Infatti dato l'alfabeto rappresentato, si ha nella tabella il risultato delle transizioni ammesse da ogni stato:
> ![](https://i.imgur.com/tYDzyUc.png)

#### $\epsilon$-chiusura

La $\epsilon$-**chiusura** di 1 <u>stato</u> $\color{yellow}{q}$ ($\;\color{lightgreen}{\text{ECLOSE}(q)}\;$) è l'<u>insieme di tutti gli stati raggiungibili</u> partendo da $\color{yellow}{q}$ eseguendo solamente $\epsilon$**-mosse** (0 o più); e si definisce per **induzione** come segue:

 - **Base**: ogni stato è <u>raggiungibile da sé stesso con 0</u> $\epsilon$<u>-mosse</u> ($\;\color{yellow}{q \in \text{ECLOSE}(q)}\;$),

 - **Induzione**: se $\;{\color{lightcoral}{p}} \in \text{ECLOSE}(q)\;$ ed esiste una transizione $\;{\color{lightcoral}{p}} \xrightarrow{{\color{aqua}{\epsilon}}} {\color{lightcoral}{r}}\;$, allora $\;{\color{lightcoral}{r}} \in \text{ECLOSE}(q)\;$.

###### $\epsilon$-chiusura di insiemi

Dato un sottoinsieme di stati $\;S \subseteq Q\;$, la $\epsilon$-**chiusura** di esso ($\;\color{lightgreen}{\text{ECLOSE}(S)}\;$) è l'<u>unione delle</u> $\epsilon$<u>-chiusure</u> di tutti i singoli stati $\in S$:

$$\text{ECLOSE}(S) = \bigcup_{q \,\in\, S}\text{ECLOSE}(q)$$

##### Accettazione

Dati un $\epsilon$-**NFA** $A = \langle Q, \Sigma, \delta, q_{0}, F \rangle$ ed una **stringa** $w \in \Sigma^{*}$, $\color{lightgreen}{A\; \text{accetta} \;w}$ se <u>almeno 1 degli stati</u> risultanti dalle computazioni è **finale**, quindi se:

$$\color{yellow}{\hat{\delta}(q_{0},w) \cap F} \neq \varnothing$$

Allo stesso modo, il <u>linguaggio accettato</u> da $A$ ($\color{lightgreen}{L(A)}$) è:

$$\color{yellow}{L(A) = \{\,w \in \Sigma^{*} \;|\; \hat{\delta}(q_{0},w) \cap F \neq \varnothing\,\}}$$

###### Funzione di transizione estesa

Dato un $\epsilon$-**NFA** $A = \langle Q, \Sigma, \delta, q_{0}, F \rangle$ si definisce la **funzione di transizione estesa** $\color{lightgreen}{\hat{\delta}}$ così:

$$\hat{\delta} : Q \times \Sigma^{*}_{\epsilon} \to 2^{Q}$$

Si ricorda che $\;\hat\delta(q,w)\;$ è ritorna un <u>insieme di stati</u> dopo aver letto l'intera stringa $w$; ed è sempre definita per **induzione** su $|w|$:

- **Base** ($|w| = 0$): siccome $w = \epsilon$, si ha che ${} \;\color{yellow}{\hat{\delta}(q,\epsilon) = \text{ECLOSE}(q)}\; {}$,
- **Induzione** ($|w| > 0$): siccome $w = xa$ (con $x \in \Sigma^{*}$ e $a \in \Sigma$), si ha che:

  $$\;\displaystyle\color{yellow}{\hat{\delta}(q,xa) = \text{ECLOSE}\left(\bigcup_{p \,\in\, \hat{\delta}(q, x)} \delta(p, a)\right)}\;$$

> [!example] Esempio
> Esempio di computazione di $w = 125.$ partendo da $q_{0}$ nell'esempio di prima:
> ![](https://i.imgur.com/c4NdBQi.png)
> Si ha:
> $$\begin{aligned} 
> {\color{gold}\hat{\delta}(q_{0}, \epsilon)} &= \text{ECLOSE}(q_{0}) &&= {\color{gold}\{q_{0}, q_{1}\}} \\ 
> {\color{gold}\hat{\delta}(q_{0}, 1)} &= \text{ECLOSE}(\delta(q_{0}, 1) \cup \delta(q_{1}, 1)) = \text{ECLOSE}(\varnothing \cup \{q_{1}, q_{4}\}) &&= {\color{gold}\{q_{1}, q_{4}\}} \\ 
> {\color{gold}\hat{\delta}(q_{0}, 12)} &= \text{ECLOSE}(\delta(q_{1}, 2) \cup \delta(q_{4}, 2)) = \text{ECLOSE}(\{q_{1}, q_{4}\} \cup \varnothing) &&= {\color{gold}\{q_{1}, q_{4}\}} \\ 
> {\color{gold}\hat{\delta}(q_{0}, 125)} &= \text{ECLOSE}(\delta(q_{1}, 5) \cup \delta(q_{4}, 5)) = \text{ECLOSE}(\{q_{1}, q_{4}\} \cup \{q_{4}\}) &&= {\color{gold}\{q_{1}, q_{4}\}} \\ 
> {\color{gold}\hat{\delta}(q_{0}, 125.)} &= \text{ECLOSE}(\delta(q_{1}, .) \cup \delta(q_{4}, .)) = \text{ECLOSE}(\{q_{2}\} \cup \{q_{3}\}) &&= {\color{gold}\{q_{2}, q_{3}, q_{5}\}} 
> \end{aligned}$$

#### Equivalenza con NFA

Si vuole dimostrare che **[[3 - NFA|NFA]]** ed $\epsilon$-**NFA** riconoscono la stessa classe di linguaggi. Si seguono 2 direzioni:

- Dato un **NFA** ${} \color{aqua}{N = \langle Q, \Sigma, \delta, q_{0}, F \rangle} {}$, esiste un **$\epsilon$-NFA** ${} \color{orchid}{E_{N} = \langle Q, \Sigma, \delta_{E}, q_{0}, F \rangle} {}$ tale che $L({\color{orchid}{E_{N}}}) = L({\color{aqua}{N}})$.
- Dato un **$\epsilon$-NFA** ${} \color{orchid}{E = \langle Q, \Sigma, \delta, q_{0}, F \rangle} {}$, esiste un **NFA** $\color{aqua}{N_{E} = \langle Q, \Sigma, \delta_{N}, q_{0}, F_{N} \rangle}$ tale che $L({\color{aqua}{N_{E}}}) = L({\color{orchid}{E}})$.

##### Dimostrazione NFA - $\epsilon$-NFA

Dato l'NFA $\color{aqua}{N}$, l'$\epsilon$-NFA equivalente $\color{orchid}{E_{N}}$ è identico tranne per $\color{yellow}{\delta_{E}}$, che viene estesa a ${\color{lightgreen}{\Sigma_{\epsilon}}} = \Sigma \cup \{\epsilon\}$ secondo le seguenti regole: 

- $\;\forall q \in Q\;$ si ha che la transizione su $\color{yellow}{\epsilon}$ non porta a nessun altro stato: ${\color{orchid}{\delta_{E}}}(q,\epsilon) = \varnothing$
- $\;\forall q \in Q\;$ e $\;\forall a \in \Sigma\;$ si ha che le transizione su $\color{yellow}{a}$ porta allo stesso stato (tra i 2 automi equivalenti): $\;{\color{orchid}{\delta_{E}}}(q,a) = {\color{aqua}{\delta}}(q,a)$

> [!important] Importante
> Notare che:
> - ${\color{orchid}{\delta_{E}}}(q,\epsilon)$: calcola **solo** le <u>transizioni uscenti</u> da $q$ <u>corrispondenti a 1</u> $\epsilon$-<u>mossa</u>,
> - ${\color{orchid}{\hat\delta_{E}}}(q,\epsilon)$: calcola $\text{ECLOSE}(q)$, quindi le transizioni fatte da <u>0, 1 o più</u> $\epsilon$-<u>mosse</u>.

###### Lemma NFA - $\epsilon$-NFA

Dati $\color{aqua}{N}$ e l'$\epsilon$-NFA equivalente $\color{orchid}{E_{N}}$ (che <u>non ha</u> $\epsilon$-<u>mosse, essendo equivalente ad</u> ${} \color{aqua}{N}$), vale:

$$\forall w \in \Sigma^{*} : {\color{orchid}{\hat{\delta}_{E}(q_{0},w)}} = {\color{aqua}{\hat\delta(q_{0},w)}}$$

Si può dimostrare questo per induzione su $|w|$ (<u>senza</u> $\epsilon$-<u>mosse</u>, $\;\color{yellow}{\text{ECLOSE}(S) = S}\;$):

- **Passo base** ($w = \epsilon$): $\;{\color{orchid}{\hat{\delta}_{E}(q_{0},\epsilon)}} = \text{ECLOSE}(q_{0}) = \{q_{0}\} = {\color{aqua}{\hat{\delta}(q_{0},\epsilon)}}\;$; quindi uguaglianza confermata,
- **Passo induttivo** ($|w| > 0$, $w = xa$): l'<u>ipotesi</u> è: $\;{\color{orchid}{\hat{\delta}_{E}(q_{0},x)}} = {\color{aqua}{\hat{\delta}(q_{0},x)}}\;$; quindi si procede così:

  $${\color{yellow}{\hat\delta_{E}(q_{0},xa)}} = \text{ECLOSE}\left(\bigcup_{p \,\in\, {\color{orchid}{\hat{\delta}_{E}(q_{0},x)}}} \delta_{E}(p, a)\right) = \bigcup_{p \,\in\, {\color{orchid}{\hat{\delta}_{E}(q_{0},x)}}} {\color{orchid}{\delta_{E}}}(p, a) = \bigcup_{p \,\in\, {\color{aqua}{\hat{\delta}(q_{0},x)}}} {\color{aqua}{\delta}}(p, a) = {\color{yellow}{\hat\delta(q_{0},xa)}}$$

> [!info] Spiegazione passo induttivo
> Si sta cercando di provare l'uguaglianza ${\color{orchid}{\hat{\delta}_{E}(q_{0},w)}} = {\color{aqua}{\hat{\delta}(q_{0},w)}}$ tra le $\hat\delta$ di $\epsilon$-NFA ed NFA; perciò dalla base si fissa l'ipotesi:
> $${\color{orchid}{\hat{\delta}_{E}(q_{0},x)}} = {\color{aqua}{\hat{\delta}(q_{0},x)}}$$
> Sulla quale ci si basa per i seguenti passi:
> 1) Per [[#Funzione di transizione estesa|definizione]] di ${\color{orchid}{\hat\delta_{E}}}$, si uniscono le transizioni su $a$ dagli stati di $\color{orchid}{\hat\delta_{E}(q_{0},x)}$ e si applica $\text{ECLOSE}$,
> 2) Siccome $\color{orchid}{E_{N}}$ ha 0 $\epsilon$-transizioni (equivalente a ${\color{aqua}{N}}$), si ha che $\color{yellow}{\text{ECLOSE}(S) = S}$ (per ogni stato $q$ con 0 $\epsilon$-mosse si ha $\{q\}$),
> 3) Per ipotesi induttiva e definizione di ${\color{orchid}{\delta_{E}}}$, si sostituiscono ${} {\color{orchid}{\hat\delta_{E}}}$ con ${} \color{aqua}{\hat\delta} {}$ e ${} {\color{orchid}{\delta_{E}}}$ con $\color{aqua}{\delta}$.
> 4) Per [[3 - NFA#Funzione di transizione estesa|definizione]] di ${} \color{aqua}{\hat\delta}$ negli NFA si sostituisce l'espressione con $\color{aqua}{\hat\delta(q_{0},xa)}$, confermando il lemma.

###### Teorema NFA - $\epsilon$-NFA

Dato $\color{aqua}{N = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$ e $\color{orchid}{E_{N} = \langle Q, \Sigma, \delta_{E}, q_{0}, F \rangle}$, allora:

$$L({\color{orchid}{E_{N}}}) = L({\color{aqua}{N}})$$

Ciò si dimostra ($\forall w \in \Sigma^{*}$) come segue:

$${\color{aqua}{w \in L(N)}} \iff {\color{aqua}{\hat\delta}}(q_{0},w) \cap F \neq \varnothing \iff {\color{orchid}{\hat\delta_{E}}}(q_{0},w) \cap F \neq \varnothing \iff {\color{orchid}{w \in L(E_{N})}}$$

> [!info] Spiegazione teorema
> Per dimostrare che $\color{aqua}{N}$ e ${} \color{orchid}{E_{N}} {}$ accettano lo stesso linguaggio ($L$), bisogna dimostrare che $w$ è accettata da $\color{aqua}{N}$ e anche da $\color{orchid}{E_{N}}$ (con $\iff$):
> 1) Per [[3 - NFA#Accettazione|definizione]] di **stringa accettata** in NFA, dire $\color{aqua}{w \in L(N)}$ = l'insieme degli stati raggiunti leggendo $w$ ne contiene almeno 1 finale ($\hat\delta(q_{0},w) \cap F \neq \varnothing$),
> 2) Per il [[#Lemma NFA - $ epsilon$-NFA|lemma]] si sostituisce $\hat\delta(q_{0},w)$ con $\hat\delta_{E}(q_{0},w)$,
> 3) Per [[#Accettazione|definizione]] di **stringa accettata** in $\epsilon$-NFA, dire $\hat\delta_{E}(q_{0},w) \cap F \neq \varnothing$ = la computazione di $w$ (insieme di stati raggiunti) porta ad almeno 1 stato finale = $\color{aqua}{w \in L(N)}$.

##### Dimostrazione $\epsilon$-NFA - NFA

Dato l'$\epsilon$-NFA $\color{orchid}{E}$, l'NFA equivalente $\color{aqua}{N_{E}}$ è identico tranne per:

- $\color{yellow}{\delta_{N}}$: partendo da $q$, ritorna <u>tutti gli stati raggiungibili con 1 transizione su</u> $\color{lightgreen}{a}$ <u>dopo</u> $\,\color{lightgreen}{n \geq 0}\,$ $\epsilon$**-mosse** da $q$: $\;\displaystyle{\color{yellow}{\delta_{N}(q,a)} = \bigcup_{p \,\in\, \text{ECLOSE}(q)} \delta(p,a)}\;$,
- $\color{yellow}{F_{N}}$: tutti gli stati di $\color{orchid}{E}$ da cui con $\,\color{lightgreen}{n \geq 0}\,$ $\epsilon$**-mosse** si raggiunge <u>almeno 1 stato finale</u> di $\color{orchid}{E}$: $\;\color{yellow}{\{q \in Q \mid \text{ECLOSE}(q) \cap F \neq \varnothing\}}\;$.

> [!tip] Nota
> Logicamente, siccome si sta cercando di ottenere un NFA da un $\epsilon$-NFA, bisogna <u>ignorare le transizioni per</u> $\epsilon$:
> - $\delta_{N}$: immaginando l'automa, è come $\delta$ degli NFA <u>ignorando le transizioni per</u> $\epsilon$ (quindi quelle che portano a stati in $\text{ECLOSE}(q)$).
> - $F_{N}$: immaginando l'automa, sono <u>finali</u> tutti gli stati dell'NFA che <u>raggiungono stati finali attraverso 0 o più</u> $\epsilon$-<u>mosse</u> sull'$\epsilon$-**NFA**.

###### Semplificazione delle unioni

Nel seguente paragrafo verranno fatte unioni di unioni, risolvibili attraverso la **proprietà di semplificazione delle unioni**. 

Dato un **insieme di stati** $S \subseteq Q$ ed un'***espressione*** $I(r)$ che <u>determina un'insieme</u> e <u>dipende da</u> $r$ (come una funzione con parametro $r$ che ritorna un'insieme), vale:

$$\bigcup_{{\color{lightcoral}{p}} \,\in\, S} \left( \bigcup_{{\color{lightcoral}{r}} \,\in\, \text{ECLOSE}({\color{lightcoral}{p}})} I({\color{lightcoral}{r}}) \right) = \bigcup_{{\color{lightcoral}{r}} \,\in\, \text{ECLOSE}(S)} I({\color{lightcoral}{r}})$$

In pratica, dato che si stanno scorrendo gli stati ($p$) di $S$, unire espressioni ($I(r)$) su ogni elemento ($r$) della $\epsilon$**-chiusura** di 1 stato ($\text{ECLOSE}(p)$) è come unire le espressioni su ogni elemento della $\epsilon$**-chiusura** dell'intero sottoinsieme $S$.

> [!info] Nota
> Questo torna utile di seguito dove $\;S = {\color{aqua}{\hat\delta_{N}(q_{0},x)}}\;$ e $\;I(r) = {\color{orchid}{\delta}}({\color{lightcoral}{r}},a)\;$.

###### Lemma $\epsilon$-NFA - NFA

Dati $\color{orchid}{E}$ e l'NFA equivalente $\color{aqua}{N}$ (che essendo equivalente ad $\color{aqua}{N}$, deve <u>trascurare le transizioni su</u> $\epsilon$ di $\color{orchid}{E}$), vale:

$$\forall w \in \Sigma^{*} : \text{ECLOSE}({\color{aqua}{\hat{\delta}_{N}(q_{0},w)}}) = {\color{orchid}{\hat{\delta}(q_{0},w)}}$$

Si dimostra per induzione su $|w|$:

- **Passo base** ($w = \epsilon$): $\;\text{ECLOSE}({\color{aqua}{\hat{\delta}_{N}(q_{0},\epsilon)}}) = \text{ECLOSE}(\{q_{0}\}) = \text{ECLOSE}(q_{0}) = {\color{orchid}{\hat{\delta}(q_{0},\epsilon)}}\;$; quindi uguaglianza confermata,
- **Passo induttivo** ($|w| > 0$, $w = xa$): l'<u>ipotesi</u> è: $\;\text{ECLOSE}({\color{aqua}{\hat{\delta}_{N}(q_{0},x)}}) = {\color{orchid}{\hat{\delta}(q_{0},x)}}\;$; quindi si procede così:

  $${\color{yellow}{\text{ECLOSE}(\hat\delta_{N}(q_{0},xa))}} = \text{ECLOSE}\left( \bigcup_{p \,\in\, {\color{aqua}{\hat{\delta}_{N}(q_{0},x)}}} {\color{aqua}{\delta_{N}}}(p, a) \right) = \text{ECLOSE}\left( \bigcup_{p \,\in\, {\color{aqua}{\hat{\delta}_{N}(q_{0},x)}}} \left( \bigcup_{r \,\in\, \text{ECLOSE}(p)} {\color{orchid}{\delta}}(r, a) \right) \right) = \text{ECLOSE}\left( \bigcup_{r \,\in\, \text{ECLOSE}({\color{aqua}{\hat{\delta}_{N}(q_{0},x)}})} {\color{orchid}{\delta}}(r, a) \right) = \text{ECLOSE}\left( \bigcup_{r \,\in\, {\color{orchid}{\hat{\delta}(q_{0},x)}}} {\color{orchid}{\delta}}(r, a) \right) = {\color{yellow}{\hat\delta(q_{0},xa)}}$$

> [!info] Spiegazione passo induttivo
> Si sta cercando di provare l'uguaglianza $\text{ECLOSE}({\color{aqua}{\hat{\delta}_{N}(q_{0},w)}}) = {\color{orchid}{\hat{\delta}(q_{0},w)}}$ tra le $\hat\delta$ di NFA ed $\epsilon$-NFA; perciò dalla base si fissa l'ipotesi:
> $$\text{ECLOSE}({\color{aqua}{\hat{\delta}_{N}(q_{0},x)}}) = {\color{orchid}{\hat{\delta}(q_{0},x)}}$$
> Sulla quale ci si basa per i seguenti passi:
> 1) Per [[3 - NFA#Funzione di transizione estesa|definizione]] di ${\color{aqua}{\hat\delta_{N}}}$ negli NFA, si fa l'unione tra gli stati raggiunti da ${\color{aqua}{\hat\delta_{N}(q_{0},x)}}$ e le transizioni su $a$ (${} {\color{aqua}{\delta_{N}}}(p,a) {}$),
> 2) Per [[#Dimostrazione $ epsilon$-NFA - NFA|definizione]] di ${\color{aqua}{\delta_{N}}}$, la si sostituisce con l'unione delle transizioni ${\color{orchid}{\delta}}(r,a)$ per ogni stato $r \in \text{ECLOSE}(p)$,
> 3) Con la [[#Semplificazione delle unioni|proprietà di semplificazione delle unioni]], le due unioni annidate collassano in 1 sola,
> 4) Per l'<u>ipotesi induttiva</u>, si sostituisce $\text{ECLOSE}({\color{aqua}{\hat{\delta}_{N}(q_{0},x)}})$ dell'unione con ${\color{orchid}{\hat{\delta}(q_{0},x)}}$,
> 5) Per [[#Funzione di transizione estesa|definizione]] di ${\color{orchid}{\hat\delta}}$ negli $\epsilon$-NFA si sostituisce l'espressione con ${\color{orchid}{\hat\delta(q_{0},xa)}}$, confermando il lemma.

###### Teorema $\epsilon$-NFA - NFA

Dato $\color{orchid}{E = \langle Q, \Sigma, \delta, q_{0}, F \rangle}$ e $\color{aqua}{N_{E} = \langle Q, \Sigma, \delta_{N}, q_{0}, F_{N} \rangle}$, allora:

$$L({\color{aqua}{N_{E}}}) = L({\color{orchid}{E}})$$

Ciò si dimostra ($\forall w \in \Sigma^{*}$) come segue:

$${\color{aqua}{w \in L(N_{E})}} \iff {\color{aqua}{\hat\delta_{N}}}(q_{0},w) \cap {\color{aqua}{F_{N}}} \neq \varnothing \iff \text{ECLOSE}({\color{aqua}{\hat\delta_{N}}}(q_{0},w)) \cap {\color{orchid}{F}} \neq \varnothing \iff {\color{orchid}{\hat\delta}}(q_{0},w) \cap {\color{orchid}{F}} \neq \varnothing \iff {\color{orchid}{w \in L(E)}}$$

> [!info] Spiegazione teorema
> Per dimostrare che $\color{aqua}{N_{E}}$ e $\color{orchid}{E}$ accettano lo stesso linguaggio ($L$), bisogna dimostrare che $w$ è accettata da $\color{aqua}{N_{E}}$ e anche da $\color{orchid}{E}$ (con $\iff$):
> 1) Per [[3 - NFA#Accettazione|definizione]] di **stringa accettata** in NFA, dire ${\color{aqua}{w \in L(N_{E})}}$ = l'insieme degli stati raggiunti leggendo $w$ ne contiene almeno 1 finale (${\color{aqua}{\hat\delta_{N}}}(q_{0},w) \cap {\color{aqua}{F_{N}}} \neq \varnothing$),
> 2) Per [[#Dimostrazione $ epsilon$-NFA - NFA|definizione]] di ${\color{aqua}{F_{N}}}$, dire che ${\color{aqua}{\hat\delta_{N}}}(q_{0},w)$ contiene uno stato $q \in {\color{aqua}{F_{N}}}$ equivale a dire che $\text{ECLOSE}(q)$ interseca ${\color{orchid}{F}}$, ovvero che $\text{ECLOSE}({\color{aqua}{\hat\delta_{N}}}(q_{0},w)) \cap {\color{orchid}{F}} \neq \varnothing$,
> 3) Per il [[#Lemma $ epsilon$-NFA - NFA|lemma]] si sostituisce $\text{ECLOSE}({\color{aqua}{\hat\delta_{N}}}(q_{0},w))$ con ${\color{orchid}{\hat\delta}}(q_{0},w)$,
> 4) Per [[#Accettazione|definizione]] di **stringa accettata** in $\epsilon$-NFA, dire ${\color{orchid}{\hat\delta}}(q_{0},w) \cap {\color{orchid}{F}} \neq \varnothing$ = la computazione di $w$ porta ad almeno 1 stato finale di $\color{orchid}{E}$ ($\;{\color{orchid}{w \in L(E)}}\;$).

#### Riepilogo gerarchia

Dalle equivalenze ne esce che i 3 modelli riconoscono tutti i **linguaggi regolari**:

$$\text{DFA} \approx \text{NFA} \approx \epsilon\text{-NFA}$$

> [!important] Costo strutturale
> - **$\epsilon$-NFA $\to$ NFA**: numero di stati **invariato** ($|Q_{N_{E}}| = |Q_{E}|$).
> - **NFA $\to$ DFA**: numero di stati fino a **esponenziale** ($|Q_{D_{N}}| = 2^{|Q_{N}|}$).

---

Prossima lezione: [[]]

