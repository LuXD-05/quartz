# Lezione 5

### Crittografia asimmetrica

La **crittografia asimmetrica** (o a chiave pubblica) fu inventata per colmare gli svantaggi di quella simmetrica: la <u>distribuzione delle chiavi</u> e l'<u>autenticazione dei messaggi</u>. 

Essa fa uso di 2 tipi di chiavi che ogni entità comunicante genera: una <u>chiave pubblica</u> $K_{p}$ (distribuita pubblicamente) ed una <u>privata</u> $K_{r}$ (tenuta segreta).

##### Funzionamento

Supponiamo degli scenari in cui venga fatta una comunicazione tra 2 entità: Alice e Bob (quindi coppie di chiavi già generate).

###### Segretezza

Bob vuole inviare un messaggio **riservato** ad Alice, perciò <u>Bob cifra il messaggio con la</u> $K_{p}$ <u>di Alice</u> e (quando lo riceve) <u>Alice decifra il messaggio con la sua</u> $K_{r}$.

![](https://i.imgur.com/sCaPD82.png)

###### Autenticazione

Bob vuole inviare un messaggio **autenticato** ad Alice, perciò <u>Bob cifra il messaggio con la sua</u> $K_{r}$ e (quando lo riceve) <u>Alice decifra il messaggio con la</u> $K_{p}$ <u>di Bob</u>.

![](https://i.imgur.com/C0QSbHo.png)

###### Entrambi

Per garantire sia **segretezza** che **autenticazione**, è necessario che Bob cifri il messaggio prima con la sua $K_{r}$ e poi anche con la $K_{p}$ di Alice; cosicché (alla ricezione) Alice possa decifrarlo prima con la sua $K_{r}$ e poi con la $K_{p}$ di Bob.

![704](https://i.imgur.com/2sHfonA.png)

#### Applicazioni

<u>Cifratura e decifratura</u> negli algoritmi di crittografia **asimmetrica** hanno <u>costi computazionali elevati</u>, tanto che <u>non</u> sono <u>adatti a cifrare/decifrare messaggi lunghi</u> come gli algoritmi di crittografia **simmetrica**. Nonostante ciò se ne hanno comunque 2 applicazioni:

> [!info] Nota
> Le seguenti sono codificate secondo i **PKCS** (*Public Key Cryptography Standards*), in particolare **PKCS#7** "*Cryptographic Message Syntax*" (file con estensione `.p7m`) ma anche *XML encryption* e *XML digital signature*.

##### Digital envelope

La ***digital envelope*** (busta digitale) fa uso della crittografia simmetrica per cifrare/decifrare i messaggi, mentre usa quella asimmetrica per la gestione della chiave segreta.

![](https://i.imgur.com/C1Z15Sk.png)

In pratica (se non si usano protocolli tipo *Diffie-Hellman*):

1) Il mittente genera la $K$ segreta detta ***session key*** (chiave di sessione),
2) Egli cifra poi il messaggio $p$ da inviare con un algoritmo simmetrico e $K$: $\;c = E_{K}(p)\;$,
3) Poi cifra $K$ con la $K_{p}$ del destinatario ottenendo la cifratura $E_{K_{P}}(K)$ (che è la ***digital envelope***),
4) Infine invia il *ciphertext* e la *digital envelope* al destinatario (quindi la coppia $\;(c, E_{K_{P}}(K))\;$),
5) Il destinatario decifra la *digital envelope* con la sua $K_{r}$ ottenendo quindi $K$: $\;D_{K_{R}}(E_{K_{P}}(K)) = K\;$,
6) Questo decifra $c$ con $K$ e ottiene il messaggio $p$: $\;p = D_{K}(c)\;$.

> [!warning] Nota
> Questo schema presenta un grande **svantaggio**: non è possibile determinare se ci sono stati <u>errori di trasmissione</u> senza prima eseguire <u>entrambe le operazioni di decifratura</u> (passi 5 e 6) siccome $K$ è casuale e si capisce che è corretta solo se decifra correttamente $c$ in $p$.

##### Digital signature

La ***digital signature*** (firma digitale) è un meccanismo che permette di autenticare i messaggi cifrandone solo un'impronta hash detta ***digest*** (di solito poi accodato al messaggio), ottenibile tramite una **funzione *hash***.

###### Funzione hash

Una **funzione *hash*** è una funzione $H$ che mappa una stringa di bit di una <u>qualsiasi lunghezza</u> ad una di <u>lunghezza fissa</u> (tipo MD5), definita in modo che sia:

- ***one-way*** (non reversibile): (computazionalmente) impossibile tornare alla stringa in input data quella di output (dato $y$, impossibile trovare $x$ tale che $y = H(x)$),
- **resistente alle collisioni**: (computazionalmente) impossibile trovare 2 input diversi che diano lo stesso output (difficile trovare una coppia $x$ e $x'$, tali che $H(x) = H(x')$). 

###### Generazione e verifica della firma

Per **generare** la firma (di un messaggio $m$) il mittente calcola il *digest* del messaggio con $H$ e lo cifra con la propria $K_{r}$ ottenendo la <u>firma digitale</u> ($\,E_{K_{r}}(H(m))\,$), così da poterla infine allegare al messaggio ed inviare il tutto.

Per **verificare** la firma invece, il destinatario calcola il *digest* del messaggio con la stessa $H$ e se esso corrisponde al *digest* allegato al messaggio dopo aver decodificato la firma con la $K_{p}$ del mittente, allora l'identità del mittente è verificata ($\,D_{K_{p}}(\text{firma}) = H(m)\,$).

![777](https://i.imgur.com/VHlqllu.png)

---

Prossima lezione: [[6 - Algoritmi asimmetrici]]

