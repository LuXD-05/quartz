# Lezione 1

### Intro

Enti:

![469](https://i.imgur.com/0h0ffuF.png)

#### X.800

X.800 è uno standard ITU che definisce un'architettura di sicurezza per OSI, offrendo un sistema per definire e soddisfare requisiti di sicurezza.

Si focalizza su 3 aspetti:

##### Attacchi alla sicurezza

Gli attacchi (**minacce**) alla sicurezza sono azioni che compromettono la sicurezza delle informazioni; e l'obiettivo è prevenirli o perlomeno identificarli velocemente.

![561](https://i.imgur.com/vMtHO7W.png)

###### CVE

Esiste un database di **CVE** (*Common Vulnerabilities & Exposures*) che fornisce informazioni standard su vulnerabilità ed esposizioni di sicurezza informatica.

###### Tipi di attacchi

Gli attacchi possono essere:

- **Passivi**: accessi ai dati di un sistema (senza modifica) o intercettazione di comunicazioni e messaggi.
- **Attivi**: modifiche ai dati di un sistema o modifica del flusso di dati stessi (furti d'identità, manomissione/riproduzione di messaggi, DOS e DDOS).

##### Meccanismi di sicurezza

I **meccanismi** di sicurezza sono tecniche sviluppate per prevenire/scoprire/ripristinare un sistema dopo un attacco (come cifratura, autenticazione, *auditing*, procedure di *recovery*...). Un [[#Requisiti di sicurezza|servizio]] di sicurezza adotta 1 o più [[#Meccanismi di sicurezza|meccanismi]] di sicurezza (tipo **firma digitale** con <u>cifratura asimmetrica</u> + <u>hash</u>).

##### Requisiti di sicurezza

I **requisiti** (o servizi) di sicurezza sono misure adottate al fine di migliorare la sicurezza delle informazioni contrastando gli attacchi ai sistemi. X.800 definisce i più importanti:

- **Autenticità**: assicurare che una comunicazione sia autentica verificando o l'identità delle entità comunicanti (***peers***) o i dati ricevuti (con firma digitale e autenticazione).
- **Segretezza**: proteggere i dati durante le trasmissioni (tramite cifratura).
- **Confidenzialità**: assicurare la protezione dei dati da letture non autorizzate (con meccanismi di *access control*).
- **Integrità**: assicurare la protezione dei dati da modifiche non autorizzate e garantire che i dati ricevuti corrispondano a quelli inviati da un *peer* (con meccanismi di *access control*, vincoli di integrità e cifratura).
- **Non ripudiabilità**: garantire che nessun *peer* coinvolto nella comunicazione neghi di aver inviato dei dati (tramite firma digitale e autenticazione).
- **Disponibilità**: assicurare ai soggetti autorizzati l'accesso ai dati (tramite tecniche di *recovery* e sistemi anti-DOS).

###### Privacy

Trattando dati personali si parla di ***privacy*** (quando si parla di **confidenzialità**) ma per garantirla non basta rendere confidenziali i dati personali (casi AOL e Massachusetts).

![307](https://i.imgur.com/1qJ0WBQ.png)

![357](https://i.imgur.com/jcjgqUC.png)

### Cifratura

La cifratura consiste nel <u>trasformare</u> il contenuto <u>in chiaro</u> (visibile/comprensibile) di un messaggio (***plaintext*** - ${} \color{lightgreen}{P} {}$), attraverso un <u>algoritmo di cifratura</u> (***cipher*** - $\color{lightgreen}{E_{K}}$), in testo cifrato (***ciphertext*** - $\color{lightgreen}{C}$) al fine di impedire la comprensione/manomissione del messaggio ad eventuali intercettatori.

Il messaggio viene quindi ricevuto in sicurezza in quanto solo il ricevitore può <u>decifrarlo</u> attraverso un <u>algoritmo di decifratura</u> ($\color{lightgreen}{D_{K}}$). Il sistema funziona in quanto mittente e ricevitore hanno una <u>chiave segreta</u> (***key*** - $\color{lightgreen}{K}$) che danno in input agli algoritmi per cifrare e decifrare i messaggi.

![](https://i.imgur.com/5pivslk.png)

##### Tipi di cifratura

###### Numero di chiavi

La cifratura si distingue in base al numero di chiavi utilizzate:

- **Simmetrica**: (a chiave <u>privata</u>) dove la chiave $K$ è la stessa sia per la cifratura che per la decifratura (fino anni 70).
- **Asimmetrica**: (a chiave <u>pubblica</u>) dove ogni utente genera una <u>coppia</u> di chiavi, una **pubblica** e una **privata**.

###### Sistemi crittografici

Le tecniche di cifratura si distinguono anche in base ai **sistemi crittografici** (modo con cui vengono cifrati i messaggi), che possono essere:

- **A blocchi**: il *plaintext* è suddiviso in <u>blocchi</u> di bit ed ognuno viene cifrato (*mapping* univoco).
- **A flusso** (***stream***): elaborazione di uno *stream* (flusso) continuo di dati *plain*, cifrato a gruppi per volta.

##### Sicurezza della cifratura

Uno **schema crittografico** è:

- **Incondizionatamente sicuro**: il *ciphertext* <u>non contiene informazioni sufficienti</u> per risalire al *plaintext* (indipendentemente dalla potenza computazionale).
- **Computazionalmente sicuro**: non è possibile risalire alla chiave <u>in tempo utile</u> per l'attacco (esempio: tempo di attacco > tempo di utilizzo della chiave).

#### Attacchi

Lo scopo di un attacco è quello di ricostruire la chiave usata per decifrare i messaggi e ce ne sono di 2 tipi:

##### Crittoanalisi

Questi sfruttano le caratteristiche dell'algoritmo (e la conoscenza dei *plaintext*/*ciphertext*) per provare a individuare la chiave. Ci sono diversi casi:

- ***Ciphertext only***: si conoscono solo l'**algoritmo** ed il ***ciphertext***.
- ***Known plaintext***: si conoscono **coppie** di ***plaintext***/***ciphertext***.
- ***Chosen plaintext***: si conoscono **coppie** di ***plaintext***/***ciphertext*** col <u>plaintext scelto dall'attaccante</u>.
- ***Chosen ciphertext***: si conoscono **coppie** di ***plaintext***/***ciphertext*** col <u>ciphertext scelto dall'attaccante</u>.

##### Brute force

Gli attacchi di ***bruteforce*** invece consistono nel <u>tentare ogni possibile chiave</u> per decifrare un *ciphertext* finché non si ottiene il *plaintext* (assumendo che l'attaccante sia in grado di riconoscere il testo decifrato). Questi tipi di attacchi sono <u>sempre possibili</u> ma il <u>tempo necessario</u> è **proporzionale** alla <u>dimensione della chiave</u>:

![616](https://i.imgur.com/ROAh9rW.png)

---

Prossima lezione: [[2 - Crittografia simmetrica classica]]

