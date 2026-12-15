# Lezione 7

## Gestione delle chiavi

Rimane comunque il problema della <u>distribuzione</u> delle chiavi pubbliche e private; di seguito vengono spiegati vari metodi:

### Distribuzione $K_{r}$

Le $K_{r}$ sono solitamente associate ad un canale (o sessione) di comunicazione tra 2 utenti; quindi il n° di chiavi da generare per tutte le possibili le sessioni tra $n$ utenti sono:

$$\binom{n}{2} = \dfrac{n!}{2! \cdot (n-2)!} = \dfrac{n \cdot (n-1)}{2}$$

Una gestione più semplice prevede di affidare ad un **admin** la distribuzione delle $K_{r}$, tuttavia tale metodo <u>non è scalabile</u> in quanto: 1) con un numero $n$ di utenti troppo grande le ${} K_{r}$ da distribuire e sostituire periodicamente sono troppe (per prevenire *bruteforce*) e 2) ad ogni cambiamento della rete (inserimento o rimozione di utenti) bisogna generare o ritirare una $K_{r}$ per ciascuno degli altri utenti.

Sono quindi nate <u>2 famiglie di protocolli sicuri</u> per la gestione delle chiavi simmetriche:

- ***Key transport***: la $K_{r}$ viene <u>generata da 1 delle 2 entità</u> o da <u>una esterna</u> (**KDC**) per poi usare un protocollo per il <u>trasporto sicuro della chiave</u> alle entità interessate.
- ***Key agreement***: entrambe le parti operano (scambiandosi info pubbliche) e <u>computano localmente la stessa chiave</u> senza doverla trasportare.

> [!info] KDC
> Un **KDC** (*Key Distribution Center*) è un'autorità fidata all'interno della rete che ha il compito di distribuire le chiavi agli utenti nella rete.

#### Key transport

##### Needham-Schroeder (con $K_{p}$)

Questo protocollo si basa sulle chiavi pubbliche delle entità comunicanti (distribuite da un **KDC**, $S$) per la cifratura e decifratura di una ${} K_{r}$ di sessione generata da 1 delle 2 entità comunicanti.

###### Funzionamento

Schematicamente:

![460](https://i.imgur.com/z9m52i2.png)

In step:

1) `A` richiede ad `S` la $K_{p}$ di `B` (mandandogli il suo id e quello di `B`),
2) `S` gli rimanda indietro la $K_{p}$ di `B` (col suo id) cifrata con la propria $K_{p}$ per garantirne l'autenticità,
3) `A` genera un ***nonce*** $N_{A}$ e lo invia a `B` col suo id, cifrando il tutto con la $K_{p}$ di `B` per garantire segretezza,
4) `B` riceve il messaggio (decifrandolo con la sua ${} K_{r} {}$) e chiede ad `S` la $K_{p}$ di `A` (mandandogli il suo id e quello di `A`),
5) `S` gli rimanda indietro la $K_{p}$ di `A` (col suo id) cifrata con la propria $K_{p}$ per garantirne l'autenticità,
6) `B` genera un ***nonce*** $N_{B}$ e invia quello ed $N_{A}$ (come prova di decifratura) ad `A`, cifrando il tutto con la $K_{p}$ di `A` per garantire segretezza,
7) `A` riceve il messaggio (decifrandolo con la sua $K_{r}$) e rimanda $N_{B}$ a `B` cifrandolo con la $K_{p}$ di `B` completando la mutua autenticazione; da qui una delle parti invierà la $K$ simmetrica di sessione finale protetta dal canale asimmetrico verificato.

###### Vulnerabilità

Questo protocollo è vulnerabile ad attacchi **MITM** (*man-in-the-middle*), in cui l'attaccante (`E`) si inserisce in una sessione tra 2 entità ed è capace di leggere e modificare tutti i messaggi che si scambiano:

![600](https://i.imgur.com/2hpx0sQ.png)

> [!important] Soluzione
> La soluzione per prevenire attacchi **MITM** è inserire l'identità di $B$ all'interno del messaggio 6, cosicché in caso di attacco, `E` non ha l'id di `B` da mandare ad `A` e quest'ultimo può interrompere il protocollo se manca:
> ![](https://i.imgur.com/05HL3Qh.png)

##### Needham-Schroeder (con $K_{r}$)

Questo protocollo è simile al precedente ma si appoggia su canali crittografati simmetricamente tra le entità e un **KDC** (`S`) con cui le entità <u>pre-condividono chiavi simmetriche master permanenti</u> (`A` invia $K_{AS}$ e `B` invia $K_{BS}$ ad `S` prima) con le quali il KDC stesso dovrà generare le $K_{r}$ temporanee di sessione per far comunicare gli utenti.

###### Funzionamento

Schematicamente:

![616](https://i.imgur.com/QpYk2eW.png)

In step:

1) `A` invia in chiaro ad `S` il suo id, quello di `B` ed un *nonce* $N_{A}$ (dicendogli che vuole connettersi a `B`),
2) `S` invia ad `A` $N_{A}$, la chiave $K_{AB}$ e l'id di `B` + un pacchetto per `B` cifrato con $K_{BS}$ contenente $K_{AB}$ e l'id di `A` (il tutto cifrato con $K_{AS}$),
3) `A` riceve tutto ed invia a `B` il pacchetto cifrato con $K_{BS}$,
4) `B` decifra il pacchetto con la sua $K_{BS}$, ottiene $K_{AB}$ ed invia un *nonce* $N_{B}$ ad `A` cifrandolo con $K_{AB}$,
5) `A` decifra il messaggio e modifica $N_{B}$ in $\{N_{B}-1\}$ (come prova di decifratura) per poi rispedirlo a `B` cifrato con $K_{AB}$ ed il canale è ora sicuro con $K_{AB}$.

###### Vulnerabilità

Questo protocollo è vulnerabile ai ***replay attacks***: attacchi in cui l'attaccante (`E`) riutilizza un messaggio di una sessione vecchia per gestire la sessione o invalidare il protocollo.

Se `E` conosce una vecchia chiave $K_{AB}'$, può replicare il messaggio 3 fingendosi `A` ed inviandolo a `B` che accetta la chiave non sapendo che è compromessa.

> [!important] Soluzione
> Per prevenire gli attacchi ***replay*** basta aggiungere un ***timestamp*** (indicatore temporale) all'interno dei messaggi del KDC cosicché le entità possano scartare messaggi compromessi sapendo che il *timestamp* in essi è obsoleto.

#### Key agreement

##### Diffie-Hellman

***Diffie-Hellman*** è un algoritmo di crittografia <u>asimmetrica</u> per lo scambio di <u>chiavi simmetriche</u> che consiste nello scambio di <u>informazioni pubbliche</u> da parte degli utenti che poi fanno delle <u>computazioni locali</u> che portano entrambi alla generazione di una $K$ simmetrica. La sicurezza è garantita dal costo di calcolo dei **logaritmi discreti**.

###### Logaritmo discreto

Dato un <u>numero primo</u> $q$ (molto grande, ~600 cifre), un numero $g$ si dice **radice primitiva** di $q$ se per ogni ${} y \in \{1,\,\ldots\,q-1\} {}$ esiste un <u>numero</u> $i$ tale che:

$$y = g^{i} \bmod q$$

Si dice quindi che $i$ è il **logaritmo discreto** in base $g$ (di $y$) modulo $q$:

$$i = \log_{g}(y) \bmod q$$

La sicurezza si basa sul fatto che avendo $i$, $g$ e $q$ sia molto facile trovare $y$ per esponenziazione modulare, mentre se invece di $i$ si ha $y$, per un pc è molto complesso calcolare il logaritmo discreto per trovare $i$.

###### Funzionamento

Date 2 entità `A` e `B`, esse procedono secondo i seguenti step:

1) `A` e `B` concordano all'inizio i parametri $g$ e $q$ <u>pubblicamente</u>,
2) Entrambi generano quindi 2 <u>parametri privati</u> $X_{A}$ e $X_{B}$ tali che siano in $\{1,\,\ldots\,q-1\}$,
3) `A` computa ${} \;\color{lightgreen}{Y_{A} = g^{X_{A}} \bmod q}\; {}$, mentre `B` computa $\;\color{lightblue}{Y_{B} = g^{X_{B}} \bmod q}\;$,
4) Entrambi si inviano rispettivamente $Y_{A}$ e $Y_{B}$ (sempre <u>in chiaro</u>),
5) `A` computa ${} \;K_{r} = (Y_{B})^{X_{A}} \bmod q\; {}$, mentre `B` computa ${} \;K_{r} = (Y_{A})^{X_{B}} \bmod q\; {}$,
6) $K_{r}$ (corrispondente a $i$) è quindi uguale per entrambi.

> [!info] Espansione $K_{r}$
> $K_{r}$ è uguale per entrambi alla fine in quanto:
> - $K_{r} = (Y_{B})^{X_{A}} \bmod q$
> - $K_{r} = ({\color{lightblue}{g^{X_{B}} \bmod q}})^{X_{A}} \bmod q$
> - $K_{r} = ({\color{lightblue}{g^{X_{B}}}})^{X_{A}} \bmod q$
> - $K_{r} = g^{X_{B} \cdot X_{A}} \bmod q$
> - $K_{r} = ({\color{lightgreen}{g^{X_{A}}}})^{X_{B}} \bmod q$
> - $K_{r} = ({\color{lightgreen}{g^{X_{A}} \bmod q}})^{X_{B}} \bmod q$
> - ${} K_{r} = (Y_{A})^{X_{B}} \bmod q {}$

### Distribuzione $K_{p}$

Per distribuire le chiavi pubbliche ci sono diverse strade:

###### Annuncio pubblico

La via più semplice prevede l'**annuncio pubblico** (in *multicast* o *broadcast*) della $K_{p}$ da parte di un'entità alle altre con cui vuole comunicare. 

> [!error] Problema
> Sorge però il problema della **contraffazione**: una qualsiasi entità malevola $E$ può distribuire la sua $K_{p}$ <u>impersonando</u> un utente $A$; così $E$ è in grado di <u>leggere tutti i messaggi</u> diretti ad $A$ e <u>falsificare le firme</u> di quest'ultimo.

###### *Directory* pubblica

Per contrastare la contraffazione, si può pensare di avere un'<u>autorità fidata</u> che gestisca le $K_{p}$ degli utenti, salvate in una ***directory* pubblica** (tipo **LDAP**). 

Ogni utente quindi si <u>registra</u> (di persona o con modalità di autenticazione sicure) nella ***directory*** inserendovi una coppia contenente un proprio <u>identificatore</u> e la sua $K_{p}$.

Inoltre:

- La *directory* deve essere <u>accessibile digitalmente</u> attraverso un protocollo di comunicazione sicuro (con autenticazione) per prevenire manomissioni dall'esterno,
- L'autorità fidata deve essere in grado di <u>verificare</u> sempre l'identità degli utenti per garantirne l'associazione con la rispettiva $K_{p}$.

> [!warning] Attenzione
> Questa è un'alternativa valida ma è una soluzione **locale**, per contesti come intranet aziendali.

###### Autorità di distribuzione

Un utente potrebbe avere anche una $K_{p}$ personale <u>non legata ad un singolo ambiente</u>, perciò esistono entità dette **KDA** o **KDC** (*Key Distribution Authorities/Center*) che operano in internet ad un livello più ampio; perciò applicano controlli più rigidi sulla distribuzione delle chiavi.

![](https://i.imgur.com/31N9h9J.png)

Il protocollo di distribuzione avviene come di seguito:

1) `A` richiede alla KDA la $K_{p}$ di `B` inviandole l'id di quest'ultima e un *timestamp* (per prevenire attacchi ***replay***),
2) La KDA risponde ad `A` con un messaggio cifrato con la sua $K_{r}$ (per autenticità) contenente la richiesta originale e la $K_{p}$ di `B`.

> [!error] Problema
> Il problema di questa soluzione è che <u>ogni volta</u> che un'entità deve comunicare con un'altra, deve richiedere la $K_{p}$ alla KDA, rendendo quest'ultima un <u>collo di bottiglia</u> che rischia di rallentare l'intero sistema.

#### Certificati e CA

Per evitare il *bottleneck* con la KDA sono nati i **certificati**, che contengono: l'identità di un utente, la sua $K_{p}$, il *timestamp* di emissione, il periodo di validità... Per garantirne la correttezza, i certificati sono firmati con la $K_{r}$ dell'autorità che li rilascia, che prende il nome di **CA** (*Certification Authority*).

Le CA emettono certificati secondo certi protocolli (tipo mostrare documenti di identità) e tali sono validi solo per chi <u>riconosce la CA</u>; quindi chi ha la $K_{p}$ di una CA (si fida di essa) può verificare l'autenticità delle $K_{p}$ degli utenti in autonomia.

![](https://i.imgur.com/GHnYmwj.png)

La sicurezza sta nel fatto che anche se un attaccante producesse un certificato contraffatto, se gli utenti <u>non si fidano di questo</u>, egli non ha modo di fare nulla.

###### Standard X.509

**X.509** è lo standard di fatto per la gestione dei certificati a chiave pubblica che ne definisce struttura e protocolli di autenticazione. Struttura:

![](https://i.imgur.com/Kwq65H2.png)

###### Revoca dei certificati

I certificato possono essere **revocati** prima ancora della fine del loro periodo di validità se: 1) la $K_{r}$ del possessore è compromessa, 2) l'utente non è più certificato dalla CA o 3) perché la $K_{r}$ della CA è compromessa... Perciò le CA fanno uso di:

- **CRL** (*Certificate Revocation List*): liste nere di certificati revocati aggiornati periodicamente dalle CA,
- **OCSP** (*Online Certificate Status Protocol*): protocollo per verificare in *real-time* lo stato di validità di un certificato sulle CRL.

##### Relazioni di fiducia tra CA

Se `A` e `B` hanno certificati emessi dalla stessa CA entrambi si fidano di essa e possono verificarne la firma sul certificato conoscendone la $K_{p}$; tuttavia se il certificato di `A` è emesso da `X1` mentre quello di `B` da `X2`, nessuno riesce a validare il certificato dell'altro.

Per ottenere ciò si applica il concetto di ***transitività della fiducia***, ovvero se `X1` riconosce `X2` (quindi c'è una <u>relazione di fiducia</u> tra esse), `A` potrebbe fidarsi di `X2` ed accettare il certificato di `B`. Questo si realizza facendo in modo che la CA che riconosce l'altra <u>firmi</u> (con la propria $K_{r}$) la $K_{p}$ <u>di quest'ultima</u> provando di riconoscerla.

> [!info] Nota
> Quindi se `X1` firma il certificato di `X2` vuol dire che `X1` riconosce `X2` e viceversa.
> Detto ciò, con un numero elevato di CA non si possono avere relazioni di fiducia dirette per ogni coppia di esse.

###### Gerarchie di CA

Per garantire scalabilità quindi, le CA si organizzano in **gerarchie** in cui le CA ***root*** emettono certificati a CA ***intermediate*** le quali li possono emettere ad utenti e server.

![](https://i.imgur.com/Nz6LN0R.png)

La relazione di fiducia tra le CA è solamente <u>padre-figlio</u>, infatti utenti finali che vogliono verificare certificati devono possedere tutti gli altri certificati nel percorso tra la propria CA e quella del mittente:

![287](https://i.imgur.com/ZU1gKEu.png)

#### PGP

**PGP** (*Pretty Good Privacy*) è un servizio di <u>riservatezza ed autenticazione</u> per **email** e standardizzato come **OpenPGP** che definisce cifratura e firma digitale di email e come certificare le chiavi pubbliche <u>senza CA</u> basandosi sulle regole del ***web of trust***.

##### Web of trust

Il modello ***web of trust*** ha le seguenti caratteristiche: 

- **Principio**: gli utenti PGP possono <u>firmarsi a vicenda le proprie</u> $K_{p}$ così da <u>certificarle</u> (utenti che firmano si dicono ***introducers***),
- **Fiducia**: ogni utente PGP ha una <u>lista di utenti di cui si fida e di cui possiede le</u> $K_{p}$ (tipo utenti conosciuti di persona),
- **Transitività**: data una $K_{p}$, se questa è <u>firmata da 1 o più utenti di cui ci si fida</u>, allora tale chiave è <u>valida</u>.

###### Introducer trust

In **OpenPGP** gli utenti possono anche impostare il <u>grado di fiducia</u> che hanno in altri utenti PGP (*introducers*) che impone limiti alla validazione delle chiavi sconosciute:

- ***Unknown***: utenti sconosciuti la cui <u>firma</u> viene <u>ignorata</u> direttamente nel calcolo di validità PGP,
- ***Untrusted***: utenti noti ma ritenuti inaffidabili, anche qui la <u>firma</u> viene <u>ignorata</u>,
- ***Marginal trust***: utenti fidati parzialmente, serve che una $K_{p}$ sia firmata da <u>almeno 2 introducer di questo livello</u> per considerarla <u>valida</u>, 
- ***Complete trust***: utenti fidati completamente, basta la firma di <u>1 di questi per considerare valida</u> una $K_{p}$.
- (***Ultimate trust***: l'utente stesso).

###### Signature trust

In **OpenPGP** si può anche assegnare un <u>livello di autorità</u> alle firme create (con `A` *introducer* e `B` utente certificato da `A`):

0) **Firma standard**: `B` non può fare da *introducer* per conto di `A`,
1) **Delega classica**: `B` può fungere da *introducer* nella *web of trust* (chi si fida di `A` si fida anche di `B`),
2) **Meta-delega**: `B` (oltre ai precedenti) è un ***meta-introducer*** e può certificare altri utenti per renderli *introducer* per conto di `A`.

---

Prossima lezione: [[8 - Kerberos]]

