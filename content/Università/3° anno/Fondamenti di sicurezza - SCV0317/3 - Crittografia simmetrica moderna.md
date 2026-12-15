# Lezione 3

### Crittografia simmetrica moderna

##### SPN

*Shannon* introdusse le ***S-P Networks*** (reti di sostituzioni-permutazioni) che combinano **[[#Monoalfabetiche|sostituzioni]]** e **[[#Trasposizioni|trasposizioni]]** per eliminare le proprietà statistiche dei messaggi:

![](https://i.imgur.com/k6Wg5cF.png)

Tutto ciò si formalizza con 2 proprietà:

- **Confusione** (per sostituzione con $S$-Box): rendere la <u>relazione</u> tra $c$ e $K$ quanto più <u>complessa e scorrelata possibile</u> (cambia 1 bit di $K$ = cambiano tutti i bit di $c$).
- **Diffusione** (per trasposizione tramite strati $P$): rendere la <u>frequenza delle lettere omogenea</u> in $c$ (cambia 1 bit di $p$ = effetto valanga di cambi nei bit di $c$).

##### Rete di Feistel

*Feistel* propose un modello di cifratura basato sulle SPN chiamato **rete di *Feistel***, che esegue una cifratura a **più *round*** (*fasi*) ciascuno dei quali applica le <u>stesse operazioni</u> (di sostituzione e trasposizione) con delle $K$ diverse chiamate **sottochiavi di fase** (non necessariamente fornite tutte, bensì <u>ricavate da una unica in input</u>).

Caratteristica di questo modello è che <u>cifratura e decifratura sono identiche</u> (cambia solo l'ordine di utilizzo delle sottochiavi), cosa che permette di usare la stessa implementazione per entrambe le operazioni.

![587](https://i.imgur.com/kUOMxWc.png)

> [!important] Proprietà
> Le reti di Feistel presentano diverse proprietà:
> - <u>Dimensione</u> di $p$ e $K$: blocco $p$ / chiave $K$ più grandi $\;\rightarrow\;$ + sicurezza ma - prestazioni,
> - <u>Numero di fasi</u>: aumentare il n° di fasi $\;\rightarrow\;$ + sicurezza ma - prestazioni,
> - <u>Sottochiavi e funzione</u> $F$: algoritmi di generazione sottochiavi e di funzioni $F$ più complessi $\;\rightarrow\;$ + resistenza a crittoanalisi.

###### Cifratura Feistel

In input alla rete vengono dati: il *plaintext* $p$ (che deve avere un <u>n° pari di bit</u>), una chiave $K$ e si divide $p$ in 2 parti <u>sinistra</u> ($L$) e <u>destra</u> ($R$), poi ad ogni fase (indicata con $i$):

1) L'input destro $R_{i}$ diventa il sinistro della prossima fase (${} L_{i+1}$),
2) $R_{i}$ insieme alla sottochiave $K_{i}$ va in input ad una funzione $F$,
3) L'output di $F$ si mette in `XOR` con l'input sinistro $L_{i}$ ed il risultato diventa l'input destro della prossima fase ($R_{i+1}$),
4) Si ripetono gli step precedenti $n$ volte per poi ri-scambiare $L_{n}$ ed $R_{n}$ e comporre infine il *ciphertext* $c$.

> [!info] Nota
> Complessivamente, l'output dell'$i$-esima fase è:
> $$\begin{align*} L_i &= R_{i-1} \\ R_i &= L_{i-1} \oplus F(R_{i-1}, K_i) \end{align*}$$

###### Decifratura Feistel

Per la decifratura l'algoritmo è **identico**, solo che le sottochiavi vengono usate in **ordine inverso**; infatti gli output della $i$-esima fase della <u>decifratura</u> ($D$) sono uguali a quelli della $(n-i)$-esima fase della <u>cifratura</u> ($E$), quindi vale quanto segue (e viceversa):

$$\begin{align*} LD_{i} &= LE_{n-i} \\ RD_{i} &= RE_{n-i} \end{align*}$$

#### DES

Il **DES** (*Data Encryption Standard*) è un algoritmo di cifratura standardizzato dall'NBS (oggi NIST) che la cui struttura è caratterizzata da:

- **IP** (*initial permutation*): <u>trasposizione iniziale</u> dei bit del blocco prima che esso sia dato in input alla rete di Feistel (in decifratura si riapplica <u>al contrario</u>: IP$^{-1}$),
- **Rete di Feistel**: classica da <u>16 round</u> con <u>scambio finale delle metà</u> (con una funzione $F$ specifica) ,
- Algoritmo di ***key scheduling***: per la generazione delle sottochiavi (con $K$ iniziale di <u>56 bit</u> + <u>8 bit di parità</u> per controllo degli errori in trasmissione).

##### Funzione $F$ DES

La funzione *round* $F$ nella rete di Feistel del DES (al round $i$) riceve in input sempre l'<u>input destro</u> del blocco (${} R_{i-1} {}$ da 32 bit) e <u>48 bit della sottochiave</u> $K_{i}$. Per far combaciare gli input e far sì che l'output della funzione $F$ sia lungo <u>32 bit</u> (per poterlo mettere in `XOR` con $L_{i-1}$), la struttura è la seguente:

![578](https://i.imgur.com/J3tdXpY.png)

Mentre gli step sono:

1) $R_{i-1}$ viene <u>espanso a 48 bit</u> tramite un'operazione di **trasposizione ed espansione**, per mezzo di una <u>tabella</u> $E$,
2) Si esegue lo `XOR` tra $R_{i-1}$ a 48 bit e la sottochiave di *round*: $\;R_{i-1} \oplus K_{i}\;$,
3) Il risultato si passa quindi a delle **funzioni di sostituzione** (le 8 $S$-box in foto) che ritorna un'output a 32 bit,
4) Si esegue una <u>permutazione finale</u> $P$ su tale output a 32 bit prima di darli in input allo `XOR` con $L_{i-1}$ (se no i 4 bit di ogni $S$-box passerebbero sempre dalle stesse).

###### Tabella $E$

L'operazione di trasposizione/espansione tramite la <u>tabella</u> $E$ avviene in questo modo:

1\) Si pongono i 32 bit di $R_{i-1}$ in 8 righe da 4 bit (dove questi **quartetti** sono i<u> bit centrali delle nuove righe</u> che si creeranno)

![](https://i.imgur.com/tx3nSvF.png)

2\) Per ogni riga, il <u>6° bit</u> si prende dal <u>1° del quartetto successivo</u>, mentre il <u>1° bit</u> su prende dall'<u>ultimo del quartetto precedente</u>

![](https://i.imgur.com/jfdqsVO.png)

Si ottiene quindi un'espansione rappresentabile così:

![](https://i.imgur.com/h5z5M0t.png)

###### $S$-box di sostituzione

Dopo lo `XOR` con $K_{i}$, ci sono 8 $S$**-box** di sostituzione che prendono ognuna 6 bit e li trasforma in 4 bit con una sostituzione che avviene in questo modo:

1\) Si ha un gruppo di 6 bit $\;B = b_{1}b_{2}b_{3}b_{4}b_{5}b_{6}\;$ e lo si divide in $\;x = (b_{1}b_{6})\;$ e $\;y = (b_{2}b_{3}b_{4}b_{5})\;$ e li si porta in base 10

![415](https://i.imgur.com/nDdmuo4.png)

2\) In una tabella fissa (per fase?) con **4 righe** (per i <u>2 bit</u> di $x$) e **16 colonne** (per i <u>4 bit</u> di $y$) si prende il numero alla <u>riga</u> $x$ e alla <u>colonna</u> $y$ che è da 4 bit e lo si porta in base 2:

![](https://i.imgur.com/T9vYz7Y.png)

##### Key scheduling DES

L'algoritmo di ***key scheduling*** permette di generare le sottochiavi $K_{i}$ per ogni *round*:

![302](https://i.imgur.com/cnaLfaw.png)

E funziona così:

1) Viene presa $K$ e vengono rimossi i bit di parità (***parity drop***),
2) Si suddivide la $K_{i}$ da 56 bit in 2 metà da 28 bit alle quali si applica uno `shift` circolare a sinistra (di 1 o 2 bit in base al *round*),
3) Le 2 metà shiftate sono date in input ad una $P$-box (tabella sempre uguale) che ne seleziona 48 bit (tra entrambe), quella è la $K_{i}$ del *round* $i$.

##### Sicurezza DES

DES rimane tutt'oggi piuttosto <u>resistente alla crittoanalisi</u> (vari attacchi *known/chosen plaintext* di crittoanalisi lineare e differenziale richiedono uno $2^{43}$ e l'altro $2^{47}$ testi in chiaro noti per romperlo), tuttavia il suo problema principale è la lunghezza di $K$, che con soli 56 bit è piuttosto piccolo per gli standard di oggi.

Sono nate alternative come **TDES** (*Triple DES*) che esegue 3 volte DES cifrando, decifrando e ricifrando il blocco con 3 chiavi diverse ($\,c = E_{K_{1}}(D_{K_{2}}(E_{K_{3}}(p)))\,$, quindi $K$ a 168 bit totali); che però diventa sempre meno performante all'aumentare delle operazioni per le proprietà delle [[#Rete di Feistel]], quindi venne creato AES.

#### AES

Una gara indetta dal NIST per il successore di DES vide emergere l'algoritmo *[Rijndael](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)* che prese formalmente il nome di **AES** (*Advanced Encryption Standard*). I requisiti della gara erano:

- <u>Blocchi a 128 bit</u>,
- Possibilità di utilizzo di <u>chiavi a 128, 192 e 256 bit</u>,
- **Sicurezza aperta**: *no obfuscation*, ovvero scelte progettuali note e algoritmi pubblici per analizzarne la sicurezza,
- **Efficienza**: algoritmi efficienti a livello sia software che hardware e idonei a dispositivi con poca memoria.

> [!info] Punti forti
> L'algoritmo *Rijndael* vinse per vari motivi:
> - Alta resistenza ad attacchi crittoanalitici noti,
> - Implementazioni hardware/software efficienti, idoneo a varie piattaforme e con varie operazioni eseguibili in parallelo,
> - Algoritmo di ***key scheduling*** molto veloce,
> - Byte come unità di elaborazione, quindi implementabile anche su processori a 8 bit,
> - Flessibilità: possibilità di specificare la dimensione di $K$, quella del blocco e anche il numero di *round*.

###### Caratteristiche AES

AES <u>non si basa sul cifrario di Feistel</u>, infatti:

- Prevede un <u>numero variabile di fasi</u> uguali (10, 12 o 14 con $K$ a 128, 192 o 256 bit) dove solo l'ultima presenta delle differenze,
- Ogni fase (usando sempre <u>sottochiavi diverse</u> derivate da una $K$ in input) <u>elabora l'intero blocco in parallelo</u> senza dividerlo in 2 metà,
- Ogni *round* prevede <u>3 sostituzioni e 1 trasposizione</u>,
- $p$ è rappresentato con una <u>matrice</u> detta **stato** ($S$) <u>4 righe e 4 colonne</u> ($4 \times 4$) limitando il blocco a <u>128 bit</u> (ogni cella contiene 8 bit = 1 byte),
- $K$ è rappresentato con una <u>matrice</u> di <u>4 righe e 4, 6 o 8 colonne</u> in base al blocco (128, 192 o 256 bit).

> [!info] AES vs Rijndael
> La differenza principale tra AES e *Rijndael* è che nel 1° anche la dimensione di $S$ era variabile, con 4 righe e 4, 6 o 8 colonne in base ai bit del blocco.

##### Cifratura AES

La cifratura AES avviene tramite le seguenti operazioni:

1) `AddRoundKey`: fase iniziale che esegue lo `XOR` tra $S$ e una sottochiave,
2) **9/11/13 fasi uguali** che elaborano $S$ con 3 sostituzioni e 1 permutazione:

   - `SubBytes`: <u>ogni byte nelle celle</u> di $S$ è <u>sostituito</u> in base ad una $S$**-box**,

   - `ShiftRows`: si effettua uno <u>shift circolare</u> (trasposizione) delle <u>righe</u> dello stato,

   - `MixColumns`: si effettua una sostituzione sulle colonne (basata su principi matematici),

   - `AddRoundKey`: analoga alla prima ma con una nuova sottochiave,

3) **10°/12°/14° fase** come le precedenti ma <u>senza</u> `MixColumns`.

> [!important] Parallelismi e inversioni
> Tutte le fasi precedenti sono <u>sequenziali</u>, però le operazioni atomiche all'interno di esse sono eseguibili <u>in parallelo</u> in quanto non modificano bytes che devono essere modificati dalle altre operazioni nella stessa fase.
> Inoltre ogni fase della cifratura è facilmente <u>invertibile</u> ed applicabile al contrario per decifrare i messaggi:
> ![](https://i.imgur.com/qI9E2My.png)

###### SubBytes

Questa fase prevede la <u>sostituzione di ogni byte</u> $b$ di $S$ con il suo corrispettivo in una $S$**-box** (dove ogni cella è un <u>byte in esadecimale</u>), trovandolo in essa alla <u>riga</u> corrispondente ai <u>primi 4 bit</u> di $b$ e alla <u>colonna</u> corrispondente agli <u>ultimi 4 bit</u> di $b$.

Per esempio, se il byte nello stato è `C3` (`11000011` in binario) il valore finale sarà alla <u>riga</u> `C` (`1100`) e alla <u>colonna</u> `3` (`0011`), ovvero `2E`:

 ![](https://i.imgur.com/RJ81btA.png)

 In decifratura si usa una $S$-box inversa a quella della fase (per esempio, alla posizione `2E` si troverà il valore `C3`).

> [!important] Costruzione della $S$-box
> Per ogni byte in tabella lo si tratta come campo di Galois (???) in forma polinomiale e se ne trova l'**inverso moltiplicativo** (inverso moltiplicativo di `00` è fissato a `00`). Poi si fa la **trasformazione affine** per ogni inverso, che consiste nel moltiplicare il valore x un corrispondente in una matrice binaria fissa $8 \times 8$ + una traslazione con `XOR` bit a bit + sommato al risultato 63.
> Tutto ciò è per spalmare le frequenze e rendere crittoanalisi più difficile, ma di solito le $S$-box sono <u>precomputate</u>, non si fa tutta sta merda nell'algoritmo.

###### ShiftRows

Questa fase applica semplicemente degli `shift` circolari ad $S$ in questo modo: 2a riga scorre di 1 posizione a sinistra, la 3a di 2 posizioni e la 4a di 3 posizioni:

![](https://i.imgur.com/8J3mwpe.png)

In decifratura `ShiftRows` è semplicemente eseguito al contrario.

###### MixColumns

Questa fase viene fatta per ridistribuite gli `shift` della fase precedente su ogni byte di $S$ lavorando su ogni singola colonna (indipendentemente l'una dall'altra): in pratica viene eseguito il **prodotto matriciale** (con $\oplus$ invece di $+$ per evitare *overflow*) tra una <u>matrice sempre costante</u> $C$ e lo <u>stato</u> $S$:

![](https://i.imgur.com/8Dkn0gx.png)

Ciò funziona perché ogni elemento $S'_{C,S}$ della matrice risultante è dato dal prodotto matriciale tra la <u>riga</u> in $C$ e la <u>colonna</u> in $S$; quindi si avrebbe per esempio:

$$S'_{0,0} = (C_{0,0} \times S_{0,0}) \oplus (C_{0,1} \times S_{1,0}) \oplus (C_{0,2} \times S_{2,0}) \oplus (C_{0,3} \times S_{3,0}) = ({\color{red}{02}} \times S_{0,0}) \oplus ({\color{red}{03}} \times S_{1,0}) \oplus ({\color{red}{01}} \times S_{2,0}) \oplus ({\color{red}{01}} \times S_{3,0})$$

Per la possibilità di elaborare ogni singola colonna separatamente, le elaborazioni di tali sono eseguite in parallelo. Siccome la trasformazione è <u>invertibile</u>, in decifratura se ne fa l'inverso sempre con un prodotto matriciale.

###### AddRoundKey

Questa fase esegue uno `XOR` bit a bit tra $S$ e la chiave $K$ del *round* (***RoundKey***); quest'ultima è <u>lunga quanto il blocco in chiaro</u> (e come $S$, $n$ bit) e <u>ricalcolata diversa a ogni round</u> (iniziando con la $K$ iniziale o ***CipherKey***) dalla *RoundKey* precedente in base all'algoritmo di ***key scheduling***.

Grazie alle proprietà di `XOR`, l'operazione è identica per cifratura e decifratura e completamente parallela per ogni byte di $S$ e $K$:

![620](https://i.imgur.com/ozNV1Sh.png)

##### AES key scheduling

La procedura di ***key scheduling*** in AES si divide in 2 parti:

###### CipherKey expansion

Innanzitutto bisogna **espandere la *CipherKey*** in una ***ExpandedKey***: un <u>array di</u> ***word*** (1 *word* = 4 byte) che contiene tutte le $K$ di *round* <u>una dopo l'altra</u>; avendo quindi $n_{r}$ *rounds* e $K$ lunghe quanto il blocco ($n$), si avrà che la lunghezza della *ExpandedKey* intera è: $\;n \cdot (n_{r} + 1)\;$ (questo perché si fanno [[#AddRoundKey]] 1 volta all'inizio e 1 volta ogni *round*).

![343](https://i.imgur.com/W8RlBJ1.png)

Con <u>AES a 128 bit e 10 round</u> si ha che la *ExpandedKey* deve essere di $128 \cdot 11 = 1408$ bit (176 byte o <u>44 word</u>), quindi un'implementazione dell'algoritmo è:

```c
// key[16] = CipherKey / array di 16 byte   |   w[44] = ExpandedKey (passato x riferimento)
KeyExpansion(byte key[16], word w[44]) {
	word temp;
	for (i = 0; i < 4; i++)
		w[i] = (key[4*i], key[4*i + 1], key[4*i + 2], key[4*i + 3]);
		for (i = 4; i < 44; i++) {
			temp = w[i - 1];
			if (i % 4 == 0)
				temp = SubWord(RotWord(temp)) XOR Rcon[i/4];
			w[i] = w[i - 4] XOR temp;
		}
	}
}
```

Di questo:

1) Vengono messi i 16 byte della *CipherKey* nelle prime 4 *word* della *ExpandedKey*,
2) Vengono calcolate le altre 40 *word* in base ad `i`:

   - Se `i % 4 == 1`: $\;w[i] = w[i - 4] \oplus w[i-1]\;$ ($w[i]$ = 4 word prima $\oplus$ word precedente),

   - Se `i % 4 == 0`: $\;w[i] = w[i - 4] \oplus (\,\text{SubWord}(\,\text{RotWord}(w[i-1])\,) \oplus \text{Rcon}[i/4]\,)\;$ (sempre ${} \oplus$ ma con delle operazioni in più).

> [!info] Se `i` è multiplo di 4
> Se `i` è multiplo di 4 si hanno dei componenti che modificano $w[i-1]$:
> - `RotWord()`: `shift` circolare a sinistra di 1 byte,
> - `SubWord()`: sostituzione di ogni byte della *word* con le $S$-box della cifratura,
> - `Rcon`: array contenente delle costanti di *round*; si fa quindi lo `XOR` tra $w[i-1]$ dopo `RotWord` e `SubWord` e le costanti di `Rcon`.

###### RoundKey extraction

Dopo aver ottenuto la *ExpandedKey* bisogna estrarre da essa le $n_{r} + 1$ *RoundKey*; quindi, per esempio:

\- AES a <u>128 bit</u> con <u>10 round</u>,

\- *ExpandedKey* = $128 \cdot (10 + 1) = 1408$ bit = <u>44 word</u>, 

\- Le $K$ devono essere a 16 byte = <u>4 word</u>,

\- $K_{i}$ è data quindi dall'$i$<u>-esima sequenza di 4 word</u> nella *ExpandedKey*.

![479](https://i.imgur.com/mwgzi5O.png)

---

Prossima lezione: [[4 - Modalità di funzionamento]]

