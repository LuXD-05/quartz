# Lezione 4

### Modalità di funzionamento

I messaggi da cifrare sono più grandi della dimensione standard del blocco che usano gli algoritmi, perciò esistono degli approcci detti **modalità di funzionamento** che definiscono come applicare la cifratura a messaggi di lunghezza arbitraria. Si hanno:

#### Cifratura a blocchi

Questi si usano per messaggi <u>più grandi</u> del blocco; e sono:

##### ECB

**ECB** (*Electronic CodeBook*) prevede la <u>suddivisione del messaggio in blocchi</u> da $n$ bit (in base all'algorimo, tipo per AES sono 128 bit) <u>indipendenti</u> per poi <u>cifrarli 1 per volta</u> con la <u>stessa</u> $K$ iniziale (questo per evitare lo stesso problema dell'*[[2 - Crittografia simmetrica classica#One Time Pad|one-time pad]]*) che viene usata anche per la decifratura.

![456](https://i.imgur.com/YTva6YL.png)

La formula di cifratura è quindi diretta: $\;c_{i} = E_{K}(p_{i})\;$ e inversa per la decifratura.

###### Svantaggi ECB

ECB risulta adeguato solo per cifrare messaggi non troppo più grandi della dimensione del blocco e con bassa probabilità di contenere ripetizioni, siccome ha dei problemi:

- Una volta fissata $K$, un blocco di *plaintext* viene sempre <u>cifrato allo stesso modo</u>; quindi se il messaggio presenta parti di *ciphertext* uguali, eventuali attaccanti potrebbero sfruttare ciò per ottenere informazioni utili alla decifratura (da qui deriva *codebook*),
- Se la dimensione del messaggio <u>non è multipla di quella del blocco</u>, è necessario inserire dei <u>bit di padding</u> per poter cifrare l'ultimo blocco ed il destinatario <u>deve sapere</u> quanti sono quei bit per scartarli.

##### CBC

**CBC** (*Cipher Block Chaining*) prova a risolvere i problemi di ECB aggiungendo del ***rumore*** ai blocchi prima di cifrarli (sempre reversibilmente per poter decifrare) garantendo che blocchi uguali risultino <u>diversi</u> dopo la cifratura. 

Questo viene attuato mettendo in `XOR` ogni <u>blocco di testo con il precedente dopo averlo cifrato</u> (per il 1° blocco si usa un *initialization vector* $IV$ contenente un numero casuale e non necessariamente da cifrare per la trasmissione):

![480](https://i.imgur.com/oUuYb3X.png)

La formula di cifratura (con $c_{0} = IV$) è: $\;c_{i} = E_{K}(p_{i} \oplus c_{i-1})\;$, mentre per la decifratura si ha: $\;p_{i} = D_{K}(c_{i}) \oplus c_{i-1}\;$.

###### Svantaggi CBC

Seppur <u>ogni blocco cifrato dipende dai precedenti</u> (nessun $c_{i}$ uguale come ECB), anche CBC presenta dei problemi:

- Richiede sempre un eventuale <u>padding</u> nel blocco finale,
- Un errore di trasmissione su 1 solo bit <u>altera la decifratura di 2 blocchi</u> (corrente e successivo),
- Cifratura <u>sequenziale</u> e (non parallela come la decifratura).

##### CTR

**CTR** (*Counter*) impiega un <u>contatore</u> lungo quanto la <u>dimensione dei blocchi</u> e <u>diverso</u> per ognuno di essi per cifrarli. Tale *counter* è composto da: un ***nonce*** (parte generata casualmente, fissa e segreta per ogni blocco per non avere *ciphertext* uguali) e un **valore numerico** (incrementato in base a una certa funzione).

Per cifrare il blocco $i$ viene cifrato il contenuto del *counter* con $K$, cosicché tale risultato venga messo in `XOR` con ${} p_{i} {}$ per produrre $c_{i}$ (grazie a cui è possibile decifrare mettendo in `XOR` $c_{i}$ con la cifratura del *counter* al blocco $i$).

![523](https://i.imgur.com/QqIcPYc.png)

La formula di cifratura è: ${} \;c_{i} = p_{i} \oplus E_{K}(\text{Cont}_{i})\; {}$, mentre per la decifratura si ha: $\;p_{i} = c_{i} \oplus E_{K}(\text{Cont}_{i})\;$.

###### Vantaggi CTR

CTR risolve i problemi di EBC e CBC:

- Non è richiesto *padding* (per l'uso di `XOR`),
- Cifratura/decifratura parallele una volta stabiliti $K$, *nonce* e la funzione di incremento (siccome si possono precomputare le cifrature del *counter*),
- Non si ha propagazione dell'errore ai messaggi successivi.

#### Cifratura a flussi

Questi invece sono usati dove i messaggi sono <u>più piccoli</u> del blocco (tipo 8 bit) e bisogna cifrare uno ***stream*** composto da tali messaggi:

##### CFB

**CFB** (*Cipher FeedBack*) prevede l'uso di `XOR` bit a bit per cifrare/decifrare le singole <u>unità di trasmissione</u> di lunghezza $n$ bit (8 nell'esempio). La particolarità è che il *plaintext* non viene cifrato con $K$ ma con una selezione di bit (questi cifrati con $K$ ad ogni fase) da un registro a scorrimento $R$:

![531](https://i.imgur.com/jJFOOA4.png)

La formula di cifratura (con $c_{0} = IV$) è: $\;c_{i} = p_{i} \oplus \text{HEAD}(E_{K}(R_{i}),n)\;$, mentre per la decifratura si ha: $\;p_{i} = c_{i} \oplus \text{HEAD}(E_{K}(R_{i}),n)\;$.

> [!info] Decifratura
> Si nota come non ci sia $D_{K}$ in decifratura in quanto per lo `XOR` basta riapplicarlo tra $c_{i}$ ed $\text{HEAD}(E_{K}(R_{i}),n)$ per riottenere $p_{i}$.

###### Funzionamento CFB

Quindi, in caso di **unità di trasmissione** a <u>8 bit</u> e **registro a scorrimento** a <u>64 bit</u>:

- Viene inizializzato lo ***shift register*** con $IV$ (vettore di inizializzazione casuale),
- Questo viene <u>cifrato</u> con $K$ per generare dei bit casuali,
- Si prendono dal registro i <u>primi 8 bit</u> ($\;\text{HEAD}(E_{K}(R_{i}),8)\;$) per poi metterli in `XOR` con $p_{1}$ (la prima unità di trasmissione) per ottenere $c_{1}$,
- $c_{1}$ viene spedito, il registro <u>scorre a sinistra</u> (di 8 bit) e $c_{1}$ stesso viene copiato nei primi 8 bit a destra del registro; poi ricomincia dal 2° punto.

###### Caratteristiche CFB

- Non richiede *padding* in quanto per ogni unità da trasmettere lunga $n$ bit ne vengono estratti altrettanti dal registro,
- Decifratura parallela ma cifratura sequenziale (siccome $R_{i}$ dipende da $R_{i-1}$),
- Un errore di trasmissione in un *ciphertext* $c_{i}$ si propaga a tanti step successivi finché i bit corrotti di $c_{i}$ non escono da $R$.

##### OFB

**OFB** (*Output FeedBack*) è quasi identico a [[#CFB]], con la sola eccezione che non è più $c_{i}$ ed essere inserito a destra di $R$, bensì l'***output*** della cifratura di $R$ con $K$, ovvero:

$$\text{HEAD}(E_{K}(R_{i}),n)$$
![518](https://i.imgur.com/WY7WpTV.png)
Formule di cifratura e decifratura (con $c_{0} = IV$) sono identiche a CFB.
###### Caratteristiche OFB
OFB presenta vari vantaggi rispetto a CFB:
- Dato che il feedback non dipende da $p$, con $IV$ e $K$ si possono <u>computare in anticipo gli stati</u> di $R$ in <u>cifratura</u>, permettendo di eseguire anch'essa in <u>parallelo</u>,
- Un errore di trasmissione in un *ciphertext* $c_{i}$ impatta solo il corrispondente *plaintext* $p_{i}$.

---
Prossima lezione: [[5 - Crittografia asimmetrica]]
