# Lezione 8

###### Autenticazione in ambito distribuito

Si consideri uno scenario con utenti che devono accedere a <u>servizi forniti da server distribuiti</u> nella rete e questi ultimi devono erogare i servizi solo agli utenti autorizzati.

Soluzioni possibili:

- **Autenticazione tra pc e server**: <u>insicuro</u> in quanto non si può sapere da quale utente sia usato un certo pc,
- **Autenticazione tra utenti e server**: <u>inefficiente</u> siccome bisogna replicare su ogni server le credenziali di ogni utente e <u>insicura</u> perché così si hanno più punti di attacco.

### Kerberos

Per risolvere il problema nasce ***Kerberos***: un protocollo che fornisce un servizio di <u>autenticazione centralizzato</u> per ambienti <u>distribuiti</u>, si basa sul protocollo [[7 - Gestione chiavi#Needham-Schroeder (con $K_{r}$)|Needham-Schroeder con chiave segreta]] ed utilizza solamente la crittografia simmetrica.

![491](https://i.imgur.com/wnZKPHl.png)

#### Funzionamento

Di seguito vengono presentate le varie versioni di Kerberos fino alla V5 corrente, con di seguito una legenda:

![](https://i.imgur.com/0RYaEeG.png)

##### Autenticazione semplice

Si introduce nella rete un **AS** (*Authentication Server* o KDC) fidato che conosce tutte le password e le policy di autorizzazione degli utenti. 

![543](https://i.imgur.com/CCfkXLQ.png)

Da qui:

1) L'utente `C` richiede all'AS un ***ticket*** per un dato server `V` fornendo le sue credenziali (*username* e *password*) in chiaro,
2) Se le credenziali sono corrette e `C` è autorizzato ad accedere a `V`, l'AS gli fornisce il *ticket*,
3) `C` esibisce il *ticket* come <u>prova di autenticazione/autorizzazione</u> a `V`.

###### Ticket

Per garantire che un ***ticket*** sia stato effettivamente generato dall'**AS**, questo viene cifrato con una <u>chiave simmetrica</u> $K_{V}$ condivisa solo tra l'`AS` e `V` (per ogni server `V` diverso, l'`AS` condivide una $K_{V}$ diversa) in modo tale che solo `V` sia in grado di decifrare e verificare le informazioni nel *ticket*.

Inoltre il *ticket* <u>contiene</u>: `IDc`, `IDv`, `ADc` (cosicché un attaccante non possa rubare il ticket e usarlo su un altro pc).

###### Problemi

Questa versione presenta 2 problemi:

- `C` passa all'`AS` la sua `Pc` in chiaro,
- I *tickets* sono utilizzabili 1 sola volta (ogni volta che serve accedere a un server `V` bisogna richiedere di nuovo un *ticket* e rimandare credenziali).

##### Autenticazione in 2 fasi

Per risolvere i problemi precedenti: 1) basta usare uno schema che permetta di non passare la password in chiaro e 2) si introduce un server detto **TGS** (*Ticket Granting Server*) che rilascia *ticket* di <u>autorizzazione</u> per accedere ai vari server, mentre l'**AS** rilascia *tickets* di <u>autenticazione</u> (1 per sessione) per richiedere *ticket* al TGS.

![](https://i.imgur.com/XXe7x6v.png)

Quindi:

1) `C` richiede un *ticket* di <u>autenticazione</u> all'`AS` inviandogli `IDc` e l'`ID` del server `TGS` che vuole usare (senza password, ce l'ha già `AS`),
2) L'`AS` gli ritorna un *ticket*${} _{TGS}$ cifrato prima con $\color{lightgrey}{K_{TGS}}$ (nota solo a `TGS` e `AS`) e poi con una $\color{lightgreen}{K_{C}}$ derivata dalla password di `C` (nota solo a `C` e `AS`),
3) `C` decifra il messaggio con $\color{lightgreen}{K_{C}}$ e invia al TGS: il *ticket* ancora cifrato con $\color{lightgrey}{K_{TGS}}$, `IDc` e `IDv`,
4) Il `TGS` decifra il *ticket*${} _{TGS}$ con $\color{lightgrey}{K_{TGS}}$ e, se è corretto, genera un *ticket*${} _{V}$ per il server `V` richiesto (cifrandolo con $\color{yellow}{K_{V}}$ nota solo a `TGS` e `V`),
5) `C` invia il *ticket*$_{V}$ a `V` che lo decifra con $\color{yellow}{K_{V}}$ e, se corretto, eroga il servizio richiesto.

> [!info] Nota
> I 2 *ticket* contengono oltre ai dati descritti anche dei ***timestamp*** `TS` e dei ***lifetime*** per limitarne l'uso nel tempo:
> $$\begin{aligned} &\text{ticket}_{TGS}=E_{K_{tgs}}[ID_{c}\parallel AD_{c}\parallel ID_{tgs}\parallel TS_{1}\parallel \text{lifetime}_{1}] \\ &\text{ticket}_{V}=E_{K_{v}}[ID_{c}\parallel AD_{c}\parallel TS_{2}\parallel \text{lifetime}_{2}]\end{aligned}$$

###### Problemi

Anche qui ci sono dei problemi:

- ***Replay attacks***: *ticket*$_{TGS}$ e *ticket*$_{V}$ possono essere <u>rubati</u> da estranei per essere inoltrati al `TGS` entro il ***lifetime*** (tipo dal pc `C` o modificando `ID` del suo pc),
- **Server non autenticati**: un attaccante potrebbe impersonare `V` quindi impedendo a `C` di comunicare col vero `V` e rubando dati confidenziali.

##### Kerberos V4

Le soluzioni per i problemi precedenti si basano sul protocollo [[7 - Gestione chiavi#Needham-Schroeder (con $K_{r}$)|Needham-Schroeder]] con $K_{r}$ ed introducono: 1) un blocco dati creato da `C` detto ***authenticator*** che prova che è effettivamente `C` a usare i *ticket* e 2) l'uso di **chiavi di sessione** generate da `AS` e `TGS` per fare in modo che `C` comunichi in modo sicuro (rispettivamente) con `TGS` e `V`.

![452](https://i.imgur.com/U0c4uqD.png)

Quindi:

1) `C` richiede un *ticket* di <u>autenticazione</u> all'`AS` inviandogli `IDc`, l'`ID` del `TGS` da usare e un `TSc` (*timestamp* `C`),
2) L'`AS` gli ritorna un messaggio (cifrato con $\color{lightgreen}{K_{C}}$) con: ${} \color{aqua}{K_{C,TGS}} {}$, `TS`$_{AS}$, *lifetime*, `ID`$_{TGS}$ e il *ticket*$_{TGS}$ cifrato con $\color{orange}{K_{TGS}}$ (contenente ${} \color{aqua}{K_{C,TGS}} {}$),
3) `C` decifra il messaggio con $\color{lightgreen}{K_{C}}$ e invia al TGS: il *ticket*${} _{TGS} {}$ (sempre cifrato con ${} \color{orange}{K_{TGS}}$), `IDv` e l'***authenticator*** (cifrato con $\color{aqua}{K_{C,TGS}}$) con `IDc` `ADc` e `TSc`,
4) `TGS` decifra *ticket*${} _{TGS}$ con $\color{orange}{K_{TGS}}$ e l'***authenticator*** con $\color{aqua}{K_{C,TGS}}$; se corretto, invia a `C` (cifrando tutto con $\color{aqua}{K_{C,TGS}}$): $\color{red}{K_{C,V}}$, `IDv`, `TStgs` e un *ticket*$_{V}$ (cifrato con $\color{yellow}{K_{V}}$),
5) `C` decifra il pacchetto con $\color{aqua}{K_{C,TGS}}$ ed invia a `V`: il *ticket*$_{V}$ ed un ***authenticator*** (cifrato con $\color{red}{K_{C,V}}$) con `IDc`, `ADc` e un nuovo `TSc` (cifrato con $\color{red}{K_{C,V}}$),
6) `V` decifra il *ticket*$_{V}$ con $\color{yellow}{K_{V}}$ e l'***authenticator*** con $\color{red}{K_{C,V}}$; se corretto, risponde a `C` con un `TSc+1` (cifrato con $\color{red}{K_{C,V}}$) ed eroga il servizio.

##### Kerberos V5

La versione 5 di ***Kerberos*** introduce varie migliorie, tra cui:

- Supporto per <u>nuovi algoritmi</u> di crittografia più moderni,
- *Tickets* con <u>lifetime flessibili</u> (invece di *lifetime* si hanno *timestamp* di <u>inizio</u> e *timestamp* di <u>fine</u>),
- Nomi multi-componente (***principal***): identificazione gerarchica con sintassi `primary/instance@realm` (dove *primary* è l'`ID` e *instance* è la classe dell'utente),
- ***[[#Realms]]***: autenticazione possibile tra vari *realms*.

###### Realms

In grandi reti 1 solo server Kerberos potrebbe non bastare, perciò nascono i ***realms***: <u>sottoreti di server e utenti gestiti dallo stesso server Kerberos</u>, il quale possiede le chiavi di tutti gli utenti, del `TGS` e dei server all'interno del *realm*.

![310](https://i.imgur.com/xfeoJqr.png)

Per accedere ai servizi di un altro *realm*, deve esistere una <u>relazione di fiducia</u> tra gli `AS` dei 2 *realms*; infatti un `C` in un *realm*$_{A}$ che vuole accedere a un `V` di un *realm*$_{B}$ deve:

1) Autenticarsi all'`AS` del proprio *realm*$_{A}$ ottenendo un *ticket*$_{TGSA}$,
2) Richiedere al `TGS`$_{A}$ un *ticket*$_{VB}$ per il server `V` nel *realm*$_{B}$ (è `TGS`$_{A}$ che richiede a `TGS`$_{B}$ un *ticket*$_{TGSB}$; scambio cifrato con $\color{orchid}{K_{TGSA,B}}$),
3) Presentare il *ticket*$_{TGSB}$ al `TGS`$_{B}$ e richiedere ad esso il *ticket*$_{V}$ per `V`$_{B}$.

---

Prossima lezione: [[9 - Database security]]

