# Lezione 2

### Crittografia simmetrica

La **crittografia simmetrica** (o a chiave privata) prevede che mittente e ricevente condividano una medesima chiave $K$.

![484](https://i.imgur.com/5GiCtJM.png)

###### Requisiti

Affinché sia utilizzabile, la crittografia simmetrica prevede certi requisiti:

- La **chiave** $K$ deve essere conosciuta <u>solo</u> dal mittente e dal ricevente ($\;C = E_{K}(P)\;$ e $\;P = D_{K}(C)\;$).
- L'**algoritmo di cifratura** <u>deve</u> essere **pubblico**: (vedi [*security through obfuscation*](https://en.wikipedia.org/wiki/Security_through_obscurity)) in quanto la **robustezza** <u>non</u> deve dipendere dalla **segretezza** dell'algoritmo.
- L'**algoritmo di cifratura** <u>deve</u> essere **forte**: ovvero <u>resistente agli attacchi noti</u> (se pubblico è più forte in quanto più testato).
- La chiave va distribuita attraverso un **canale sicuro**.

#### Classiche

##### Monoalfabetiche

Le cifrature **monoalfabetiche** (o a sostituzioni) prevedono che <u>ogni simbolo</u> (o sequenza di bit) del *plaintext* sia <u>sostituito con un altro simbolo</u> (o sequenza di bit).

###### Cifratura di Cesare

La prima ideata da Giulio Cesare usava le **sostituzioni** e prevedeva di sostituire ogni lettera del messaggio con la lettera 3 posizioni più avanti:

![](https://i.imgur.com/IlPWjdM.png)

Quindi avendo $p$ una <u>lettera in chiaro</u>, $c$ una <u>lettera cifrata</u> e la <u>chiave</u> $K$ = <u>numero tra 1 e 25</u>, gli algoritmi sono:

\- **Cifratura**: $c = E_{K}(p) = (p + K) \;\%\; 26$.

\- **Decifratura**: $p = D_{K}(c) = (c - K) \;\%\; 26$.

Questa è di tipo **monoalfabetico**, ovvero la funzione di cifratura $E_{K}$ è da alfabeto in chiaro ad alfabeto cifrato (mapping unico per le sostituzioni):

![305](https://i.imgur.com/FlmRfnS.png)

> [!info] Sostituzione arbitraria
> Siccome ogni lettera è mappabile solo su altre 25 lettere diverse, se la dimensione di $K$ (qui il n° di "salti" nell'alfabeto) è fissa, è semplice determinare il *plaintext* con un attacco di *bruteforce*. 
> Per aumentare la robustezza si potrebbe scegliere una $K$ **arbitraria** per mappare ogni lettera $p$ su una $c$ casuale:
> ![](https://i.imgur.com/Lg7tWwD.png)
> Qui $K$ diventa l'intera mappatura tra il *plaintext* e il *ciphertext*:
> ![](https://i.imgur.com/IKMCcxB.png)
> Ed in questo caso la **dimensione** di $K = 26!$; si ha quindi aumentato la sicurezza contro gli attacchi di *bruteforce*.

###### Vulnerabilità monoalfabetiche

Le cifrature monoalfabetiche presentano delle vulnerabilità riguardo alla crittoanalisi indipendentemente dalla dimensione di $K$; infatti è possibile eseguire un'**analisi delle frequenze** del *ciphertext* per risalire al *plaintext* (conoscendo il linguaggio in cui è scritto).

Nella lingua inglese ogni lettera appare con una certa **frequenza** come riportato dalla tabella:

![438](https://i.imgur.com/92Zxtr8.png)

Basta quindi sostituire le lettere di $c$ in base alla frequenza della lingua in cui $p$ è scritto e, facendo delle ipotesi sui gruppi di lettere (consecutivi) presenti in $c$, diventa molto semplice risalire al *plaintext* iniziale.

##### Poligrammi

Nelle cifrature a <u>poligrammi</u> si sostituisce 1 lettera con <u>più sostituti</u> (**omofoni**) <u>a rotazione o casualmente</u>, rendendo così la frequenza relativa di ogni lettera più omogenea (tuttavia certi attacchi basati sulle frequenze di digrammi e trigrammi funzionano ancora).

###### Playfair

Il **cifrario di *Playfair*** fa uso di una matrice $5 \times 5$ di lettere dove la parola è inserita (<u>senza doppie</u>) da sinistra a destra e dall'alto al basso, mentre il resto della matrice contiene le restanti lettere dell'alfabeto (con $I$ e $J$ intercambiabili per starci nei 25 posti della matrice). 

Le parole si cifrano e decifrano a digrammi in modo sequenziale; infatti per quelle con <u>doppie nei digrammi</u> (`ball` = `ba-lx` / `balloon` = `ba-lx-lo-on`) o con <u>lettere dispari</u> (`notes` = `no-te-sx`) si usa una lettera di sostituzione (la `x` negli esempi precedenti).

Quindi per una parola tipo `monarchy` si avrebbe:

![](https://i.imgur.com/432r2SZ.png)

Ci sono poi altre regole:

\- 2 lettere nella <u>stessa riga</u> sono sostituite con le <u>seguenti alla loro destra</u> (esempio: `MO` = `ON` oppure `KG` = `EI/J`),

\- 2 lettere nella <u>stessa colonna</u> sono sostituite con le <u>seguenti sotto di esse</u> (esempio: `MC` = `CE` oppure `PH` = `VF`),

\- 2 lettere <u>non sulla stessa riga/colonna</u> sono sostituite con i <u>vertici della sottomatrice</u> che creano (esempio: `HS` = `BP` o `KN` = `GR`).

> [!info] Nota
> Siccome qui ad ogni lettera può corrisponderne un'altra qualsiasi nella matrice, si definiscono $26 \times 26 = 676$ digrammi (più sicuro). 

###### Cifrario di Hill

Il **cifrario di *Hill*** funziona assegnando ad ogni lettera un <u>valore numerico distinto</u> e lavora su $n$-grammi ($p$) modellati come **vettori** di elementi. Data come chiave $K$ una <u>matrice invertibile</u> di dimensione $n \times n$, il **testo cifrato** ($c$) è il <u>prodotto matriciale</u> di ${} \,(K \times p) \;\text{mod}\; n\, {}$, mentre la **decifratura** si fa col prodotto matriciale di $K^{-1} \times c$.

Esempio con parola (trigramma) $p$ = `cat`:

![658](https://i.imgur.com/p8g667i.png)

> [!info] Nota
> Sembra che di solito si usi $c$ direttamente per la decifratura ma qua ha fatto sto casino per i moduli di frazione e di numeri negativi quindi 🤷.

##### Polialfabetiche

Le cifrature **polialfabetiche** fanno appunto uso di **più alfabeti di sostituzione dinamicamente** per risolvere le vulnerabilità legate alla <u>frequenza relativa</u> delle lettere.

###### Macchine a rotazione

Nella WW2 erano diffuse le **macchine a rotazione**, macchine da scrivere contenenti dei <u>cilindri</u> che mappavano ogni lettera in input ad una sostituita in output in base ad un certo alfabeto. Per renderle polialfabetiche, basta aggiungere dei cilindri in modo che ad ogni rotazione completa del 1°, il 2° ruota di 1 posizione e così via. Esempio:

![](https://i.imgur.com/xBk8qbj.png)

Con 3 cilindri si hanno quindi ${} 26^{3} = 17576 {}$ alfabeti.

###### Cifratura di Vigenère

La **cifratura di *Vigenère*** considera 26 cifrari di Cesare in origine <u>ognuno shiftato dal precedente di 1 lettera</u> (ovvero con $K = 0, 1, \;\ldots\; 25$) e cifra il *plaintext* con una chiave $K$ che va ripetuta finché essa non è lunga quanto il *plaintext*, per esempio con $p$ = `meetmeafterthetogaparty` e $K$ = `test`:

![677](https://i.imgur.com/f4ehkdI.png)

La cifratura prevede la sostituzione di ogni lettera di $p$ con quella nel cifrario in riga con la rispettiva lettera di $K$ e in colonna con quella di $p$ stesso.

![680](https://i.imgur.com/NUafyak.png)

La decifratura invece ricompone $p$ cercando nella riga di ogni lettera di $K$ la lettera indice della colonna in cui si trova la rispettiva lettera di $c$.

> [!warning] Attenzione
> Seppur ogni lettera ha 26 omofoni e la frequenza è nascosta, $K$ è ripetuta fino ad essere lunga come il messaggio, quindi comunque suscettibile ad analisi delle frequenze:
> ![](https://i.imgur.com/Tq1M86l.png)

###### One Time Pad

Il cifrario perfetto è il ***one-time pad*** di *Vernam* in quanto ne è provata la sicurezza incondizionata e si basa sull'operatore XOR:

![197](https://i.imgur.com/IPLrSXK.png)

E in particolare sulla seguente proprietà:

$$(A \oplus B) \oplus B = A$$

Questo permette (supponendo che $\;A = p/c\;$ e $\;B = K\;$) di **cifrare** il *plaintext* $p$ e **decifrare** il *ciphertext* $c$ data una *key* casuale $K$ <u>lunga quanto il messaggio</u>:

- **Cifratura**: $\;p \oplus K = c$
- **Decifratura**: $\;c \oplus K = p$

> [!error] Problemi
> Seppur inviolabile grazie a $K$ totalmente casuale e *one-time*, questa tecnica non è usata per 2 limiti:
> - **Generazione di** $K$ **casuale**: più è grande il messaggio, più ci vuole tempo per generare $K$ e gli algoritmi software sono *[pseudo-casuali](https://en.wikipedia.org/wiki/Pseudorandom_number_generator#:~:text=%5B3%5D-,Potential%20issues)* (e non *true random*).
> - **Distribuzione di** $K$ **lunga quanto** ${} p$: se devo inviare 1GB di dati devo dare anche una $K$ da 1GB su un canale 100% sicuro; ma se ho già quello, $K$ non serve.

##### Trasposizioni

La cifratura per **trasposizioni** si basa sulla permutazione delle lettere di $p$ cambiandone l'ordine ma senza sostituirle in $c$.

###### Rail Fence

La tecnica ***rail fence*** prevede di porre $p$ come una sequenza di diagonali per poi riscriverlo come una sequenza di righe (in base alla profondità):

![](https://i.imgur.com/gyqx8dC.png)

Uno schema più complesso consiste nello scrivere il messaggio riga per riga in una matrice permutandone l'ordine delle colonne (definito da $K$) per poi leggerlo riga per riga:

![](https://i.imgur.com/KoYlNGv.png)

> [!error] Problemi
> La crittografia per trasposizioni è comunque suscettibile ad attacchi di *brute force* in quanto basta controllare tutte le ${} n!$ permutazioni di $K$ (lunga $n$); tuttavia si può aumentare la sicurezza ri-trasponendo $c$ con una $K$ diversa.
> Ciò però non cambia nulla per quanto riguarda la crittoanalisi siccome la frequenza delle singole lettere non cambia.

---

Prossima lezione: [[3 - Crittografia simmetrica moderna]]

