# Lezione 6

### Algoritmi di crittografia asimmetrica

#### RSA

L'algoritmo **RSA** (*Rivest-Shamir-Adleman*) è lo schema più usato per la crittografia asimmetrica e si basa sul prodotto di 2 numeri primi che fornisce il **modulo** $n$: un <u>intero</u> di grandi dimensioni (tipo 2048 bit) usato per determinare le chiavi $K_{p}$ e $K_{r}$.

La sua sicurezza risiede nel fatto che è computazionalmente impossibile <u>fattorizzare tale prodotto</u> in modo da trovarne i 2 fattori primi, che permettono di ottenere le chiavi.

###### Messaggi e vincoli

RSA interpreta la sequenza di bit che compone un messaggio con un numero <u>intero</u> $M$ e fissa il **modulo** $n$ come tale per cui:

$$0 < M < n$$

> [!info] Quindi
> Questo implica che **RSA** è un algoritmo di cifratura <u>a blocchi</u> in cui la lunghezza del blocco è delimitata da $n$ (quindi anche per RSA esistono modalità di funzionamento come **OAEP**, *Optimal Asymmetric Encryption Padding*).
> In più la <u>lunghezza delle chiavi</u> corrisponde al <u>n° di bit usati per</u> $n$.

##### Cifratura e decifratura

Per le **chiavi** sono necessari altri 2 parametri: $\color{lightcoral}{e}$ e $\color{lightcoral}{d}$ (*encryption/decryption*) che ne fanno parte come di seguito:

$$\begin{aligned} &K_{p} = \{{\color{lightcoral}{e}},n\} \\ &K_{r} = \{{\color{lightcoral}{d}},n\} \end{aligned}$$

Per l'invio di messaggi cifrati, il mittente cifra con la $K_{p}$ del destinatario e quest'ultimo decifra con la sua $K_{r}$ con le seguenti formule:

- **Cifratura**: $\;C = M^{\color{lightcoral}{e}} \bmod n\;$,
- **Decifratura**: $\;M = C^{\color{lightcoral}{d}} \bmod n\;$.

> [!important] Autenticazione
> Per garantire l'**autenticazione** basta invertire $\color{lightcoral}{e}$ e $\color{lightcoral}{d}$ nelle formule:
> - **Cifratura**: $\;C = M^{d} \bmod n\;$,
> - **Decifratura**: $\;M = C^{e} \bmod n\;$.

##### Relazione tra i parametri

Facendo delle sostituzioni nella formula di decifratura si ha che:

$$M = {\color{lightgreen}{C}}^{d} \bmod n \;\;\rightarrow\;\; M = ({\color{lightgreen}{M^{e}}})^{d} \bmod n \;\;\rightarrow\;\; M = M^{ed} \bmod n \;\;\rightarrow\;\; {\color{lightcoral}{M^{ed} = M \bmod n}}$$

Per andare avanti introduciamo diversi concetti:

###### Numeri coprimi e $\phi$

Due numeri $a$ e $b$ si dicono **coprimi** se <u>non hanno divisori in comune oltre ad 1</u> (o se $\,MCD(a,b) = 1\,$). Per calcolare il <u>n° coprimi minori di</u> $n$ si usa il **toziente di Eulero** ($\,\phi(n)\,$), che generalmente corrisponde ai <u>fattori primi</u> che compongono $n$; ma con 2 eccezioni:

- Se $n$ è **primo**: ${} \;\;\;\phi(n) = n-1\; {}$,
- Dati $p$ e $q$ **primi** tali che $\,p \cdot q = n\,$: $\;\;\;\phi(n) = \phi(pq) = \phi(p) \cdot \phi(q) = (p-1) \cdot (q-1)\;$.

###### Teorema di Eulero

Il **teorema di Eulero** dice che: dati <u>2 interi positivi</u> $m$ e $n$ <u>coprimi tra loro</u> allora:

$$m^{\phi(n)} = 1 \bmod n$$

Il **corollario** del teorema di Eulero dice poi che: dati $p$ e $q$ <u>primi</u> tali che $\,n = p \cdot q\,$ e $\,0 < m < n\,$, allora:

$${\color{lightcoral}{m^{k\phi(n)+1}}} = m^{k(p-1)(q-1)+1} = {\color{lightcoral}{m \bmod n}}$$

Come si vede dai colori (aldilà di $m$ maiuscola e minuscola) e riprendendo le formule iniziali, si ha che:

$$M^{ed} = m^{k\phi(n)+1} = M \bmod n$$

> [!info] Nota
> Nell'esponente di $m$ ci sono:
> - $+1 \;\rightarrow\;$ permette di ottenere $m \bmod n$ (invece di $1 \bmod n$ che è inutile),
> - $k \;\rightarrow\;$ indica che la regola vale per qualsiasi valore di $\phi(n)$ moltiplicato $k$ volte.

###### Trovare $e$ e $d$

Per trovare $e$ e $d$ quindi si ha che:

$$ed = k\phi(n)+1 \;\;\;\rightarrow\;\;\; ed = 1 \bmod \phi(n)$$

Da qui vale quanto segue (solamente se $\,MCD(e,\phi(n)) = 1\,$ e $\,MCD(d,\phi(n)) = 1\,$):

$$\begin{aligned} &d = e^{-1} \bmod \phi(n) \\ &e = d^{-1} \bmod \phi(n) \end{aligned}$$

Quindi, siccome le chiavi sono $\,K_{p} = \{e,n\}\,$ e $\,K_{r} = \{d,n\}\,$ (quindi $e$ ed $n$ sono pubblici):

- Un attaccante che vuole trovare $d$ (per avere $K_{r}$) deve calcolare $e^{-1} \bmod \phi(n)$ fattorizzando $n$, cosa computazionalmente impossibile date le enormi dimensioni di $n$.
- Il destinatario che <u>ha scelto lui</u> $p$ e $q$ trova $\phi(n)$ facilmente con $(p-1) \cdot (q-1)$ e decifra il messaggio.

##### Determinazione $K_{p}$ e $K_{r}$

Si determinano $K_{p}$ e $K_{r}$ così:

1) Si scelgono 2 interi $p$ e $q$ <u>primi, casuali e molto grandi</u> (tanto da rendere impossibile la fattorizzazione di $n$),
2) Si trova $\;n = p \cdot q\;$ e $\;\phi(n) = (p-1) \cdot (q-1)\;$,
3) Si trova $e$ <u>coprimo di</u> $\phi(n)$ (ovvero: $\,MCD(e, \phi(n)) = 1\,$),
4) Si trova $d = e^{-1} \bmod \phi(n)$,
5) La $\;\color{lightgreen}{K_{p} = \{e, n\}}\;$ mentre la $\;\color{lightcoral}{K_{r} = \{d, n\}}\;$.

##### Altri aspetti computazionali

Ci sono diverse altre caratteristiche computazionali per l'algoritmo:

- **Cifratura e decifratura**:
  - Per evitare di calcolare moduli di numeri molto grandi si usa la proprietà: $(a \cdot b) \bmod n = [(a \bmod n) \cdot (b \bmod n)] \bmod n$,
  - Stessa cosa si fa per gli elevamenti a potenza con esponenti estesi dove, invece di moltiplicare la base in sequenza, la si eleva al quadrato iterativamente.
- **Generazione chiavi**:
  - Determinare $p$ e $q$: siccome molto grandi, vengono generati casualmente e testati con ***Miller-Rabin*** (test di primalità probabilistico) che, ripetuto $s$ volte, fa scendere la probabilità che un numero non sia primo sotto $(\frac{1}{4})^{s}$,
  - Determinare $e$ e $d$: si sceglie 1 dei 2 tale che $MCD(\phi(n),e) = 1$ o $MCD(\phi(n),d) = 1$ e si applica l'algoritmo esteso di Euclide che trova l'MCD e l'altro esponente.
- **Accorgimenti per** $n$:
  - $p$ e ${} q$ devono differire di poche cifre,
  - ${} (p-1)$ e $(q-1)$ devono contenere un fattore primo molto grande mentre il loro MCD deve essere un numero piccolo,
  - Si consiglia l'uso di chiavi a 2048 bit (ad oggi).
- **Costi dell'aumento di sicurezza**: raddoppiare la dimensione in bit di $n$ causa:
  - Cifratura e verifica della firma con $K_{p}$ diventano <u>4 volte più lente</u>,
  - Decifratura e generazione della firma con $K_{r}$ diventano <u>8 volte piu lente</u>.

---

Prossima lezione: [[7 - Gestione chiavi]]

