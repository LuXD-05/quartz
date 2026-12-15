# Lezione 1

### Intro

Una **rete di telecomunicazioni** è un insieme di dispositivi che trasportano informazioni attraverso delle procedure che suddividono le informazioni in <u>unità informative</u> (**UI**).

#### Servizi

Tali procedure sono dette **servizi di telecomunicazioni**, caratterizzati da:

![401](https://i.imgur.com/vZFfffD.png)

Di questi: 

- **Tipo di informazioni**: dati di tipo monomediale o multimediale,
- **Configurazione**: *unicast*, *multicast* e *broadcast*,
- **Direzione**: <u>unidirezionale</u> (solo da mittente a destinatario) o <u>bidirezionale</u> (entrambi inviano/ricevono dati, simmetrico e asimmetrico),
- **Inizializzazione**: <u>a chiamata</u> (attivata su richiesta, utilizzata e poi rilasciata) o <u>a contratto</u> (disponibilità permanente o semi-permanente).

###### Tipologie di servizi

I servizi si distinguono come segue:

![](https://i.imgur.com/hTXBFzh.png)

Dove:

- **Interattivi**: consentono interazione tra mittente e destinatario,
  - **Conversazioni**: interazione ***real-time*** (tipo telefonate),
  - **Messaggistica**: interazione in <u>tempo differito</u> (tipo email),
  - **Consultazione**: per reperire dati attraverso <u>interrogazioni</u> (tipo siti web),
- **Distributivi**: mittente agisce indipendentemente dal comportamento del destinatario,
  - <u>Senza</u> **controllo presentazione**: l'utente riceve il flusso di dati <u>senza poterlo alterare</u>,
  - <u>Con</u> **controllo presentazione**: l'utente può <u>controllare l'ordine o le modalità</u> di invio dei dati ricevuti.

###### Requisiti di qualità

La **QoS** (*Quality of Service*) si valuta in base ai seguenti parametri:

- **Probabilità di blocco**: probabilità che la richiesta di accesso al servizio sia rifiutata dalla rete,
- **Ritardo** (*delay*): tempo necessario a trasportare le **UI** dal mittente al destinatario,
- **Velocità media**: *bitrate* (frequenza media di bit inviati per unità di tempo) del trasferimento,
- **Probabilità di errore**: parte dei bit non recapitati o recapitati con errore al destinatario.

#### Reti

Le reti possono essere rappresentate con **grafi** costituiti da <u>nodi</u> (punti in smistamento delle UI verso la destinazione) e <u>rami</u> (sistemi di trasmissione per il trasporto delle UI da nodo a nodo). In più i **rami** possono essere:

- ***Simplex***: unidirezionale,
- ***Half-duplex***: bidirezionale alternato,
- ***Full-duplex***: bidirezionale contemporaneo.

> [!important] Topologie
> Le reti possono essere organizzate in diverse **topologie** (disposizioni di nodi e rami):
> ![](https://i.imgur.com/ad6SLPC.png)

###### Tipologie di reti

Le reti si distinguono in diversi **tipi** in base alla loro <u>area di copertura</u>:

![](https://i.imgur.com/3nfGdqE.png)

###### Modalità di trasferimento

Le reti hanno risorse finite, perciò bisogna considerare i seguenti aspetti che permettono di rendere più efficiente l'erogazione dei servizi agli utenti:

- Tecnica di **multiplazione**: stabilisce come debba essere condivisa la banda di un canale tra le UI (FDM, TDM, WDM, CDM),
- Modalità di **commutazione**: specifica come le UI entranti sui canali debbano essere instradate sui canali di uscita,
- Architettura dei **protocolli**: descrive le regole (protocolli) che governano lo scambio tra i nodi.

##### Commutazione

Ci sono 2 modalità di commutazione in cui le reti si dividono:

###### Circuit switching

Queste <u>riservano</u> esclusivamente la <u>banda</u> necessaria <u>lungo l'intero percorso</u> <u>prima della trasmissione</u>. Una chiamata in queste avviene in 3 step: **instaurazione** (ricerca del percorso e prenotazione della banda dei nodi), **comunicazione** (dei dati) e **svincolo** (chiusura del circuito con liberazione della banda riservata).

> [!info] Caratteristiche
> **Vantaggio**: non si fa uso di ***buffer*** nei nodi quindi si hanno <u>ritardi praticamente nulli</u>,
> **Svantaggio**: utilizzo inefficiente delle risorse dato che quelle prenotate se non usate rimangono inattive (soprattutto in reti ***bursty***, a *bitrate* variabile).

###### Packet switching

Queste invece dividono i dati in <u>pacchetti</u> senza riservare banda e permettono l'***overbooking***, ovvero quando la somme delle bande delle sorgenti può eccedere la capacità effettiva (totale) del canale. Presentano un uso delle risorse più elevato.

> [!info] Caratteristiche
> Funzionano secondo il paradigma ***store-&-forward***: quando un nodo riceve un pacchetto, lo salva in un ***buffer*** e lo inoltra quando il canale si libera; cosa che introduce <u>ritardi non nulli e variabili</u>. In più supporta entrambi i [[#Connessione dei servizi|tipi di servizio]] (*connection-oriented* e *connectionless*).

##### Connessione dei servizi

I servizi che operano sulle reti si distinguono in 2 categorie:

###### Connection-oriented

Questi creano un collegamento <u>logico</u> detto **circuito virtuale** tra mittente e destinatario prima di inviare i dati; ancora con 3 fasi: **apertura** (della connessione tra i 2 punti), **comunicazione** (dei dati) e **chiusura** (della connessione).

Questi servizi garantiscono che i <u>dati</u> arrivino nello <u>stesso ordine con cui sono stati spediti</u> (accetta sia stream di messaggi e stream di byte).

###### Connectionless

Questi non creano alcuna connessione virtuale tra gli estremi, bensì inviano i dati impacchettandoli in **messaggi**, ognuno dei quali contiene l'indirizzo del destinatario (ad ogni nodo vengono smistati verso il successivo che porta al destinatario in base a certi protocolli).

Questi servizi <u>non</u> garantiscono che i <u>dati</u> arrivino al destinatario nello <u>stesso ordine di invio</u> (perché dipendenti dai ritardi della rete).

##### Qualità

La qualità di un servizio è data da altri 4 parametri:

- **Ordine di consegna:** garantito solo dai servizi ***connection-oriented***,
- **Ricezione garantita:** assicurata tramite <u>messaggi di riscontro</u> (`ACK`) inviati dal ricevitore, usabile con <u>entrambi</u> i tipi di connessione ma <u>introduce ritardo</u>.
- **Consegna corretta:** <u>assenza di errori</u> nei dati consegnati.
- **Tempi di consegna:** rispetto di soglie massime di <u>latenza</u> (essenziale per applicazioni *real-time*).

---

Prossima lezione: [[]]

