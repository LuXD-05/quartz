# Lezione 10

### IPSec

Nello stack TCP/IP i meccanismi di sicurezza sono distribuiti su più livelli: a **livello Applicazione** (*S/MIME*, *PGP*, *SSH*, *FTPS*, *SFTP*, *SET*, *Kerberos*), a **livello Trasporto** (**SSL/TLS**, sopra TCP) e a **livello Network** (**IP/IPSec**).

In una rete IP standard i pacchetti viaggiano tra gli *End System* come `IP header` + `TCP/UDP header + data`, dove l'header **IPv4** (minimo **20 byte**) contiene i campi di controllo (`Version`, `IHL`, `ToS`, `Total Length`, `Identification`, `Flags`, `Fragment Offset`, `TTL`, `Protocol`, `Header Checksum`) e gli indirizzi IP a 32 bit, mentre **IPv6** usa un header base **fisso a 40 byte** delegando le opzioni agli ***Extension Header*** concatenati prima del trasporto (es. *Hop-by-Hop Options*, *Routing*, *Fragment*, *Destination Options*).

> [!important] Vulnerabilità a livello Network
> Il protocollo IP base non offre alcuna protezione ed espone il traffico a **lettura** (*sniffing*) e **modifica** dei pacchetti in transito, **contraffazione del *payload*** e ***IP spoofing*** (alterando l'<u>IP sorgente</u> per impersonificazione o l'<u>IP destinatario</u> per attacchi DoS).

**IPSec** (*IP Security*, definito da **RFC 4301**, **4302**, **4303**) è un ***framework* per comunicazioni sicure su IPv4 e IPv6** che copre **3 aree**: **autenticazione**, **riservatezza** e **gestione delle chiavi**.

Implementa i propri servizi tramite **intestazioni di estensione** poste subito dopo l'header IP (e dopo gli eventuali *Extension Header* in IPv6), risultando <u>completamente trasparente alle applicazioni e agli utenti finali</u>. Si basa su due protocolli, utilizzabili **separatamente o insieme**: **AH** (*Authentication Header*) ed **ESP** (*Encapsulating Security Payload*).

##### Modalità operative

Sia **AH** che **ESP** possono operare secondo **2 modalità**:

###### Modalità Trasporto

Protegge <u>solo il *payload* IP</u> (`TCP/UDP header + data` in IPv4; in IPv6 include anche eventuali *Extension Header*), lasciando <u>invariata l'intestazione IP originale</u> (`IP header (real dest)` | `IPSec header` | `TCP/UDP header + data`). È utilizzata per comunicazioni ***end-to-end*** tra due host (es. client-server) e richiede che **entrambi gli host** implementino IPSec.

###### Modalità Tunnel

Protegge l'<u>intero pacchetto IP originale</u> incapsulandolo come *payload* di un nuovo pacchetto IP "esterno" (`IP header (gateway)` | `IPSec header` | `IP header (real dest)` | `TCP/UDP header + data`).

In uno scenario *gateway-to-gateway* tra due *Local Intranet* collegate su Internet tramite i *Security Gateway* $GA$ e $GB$, $GA$ incapsula il pacchetto `(A, B)` dentro `(GA, GB)` + header IPSec: lungo Internet (con ESP) nessun router può ispezionare il pacchetto interno, finché $GB$ lo decapsula e inoltra l'originale a $B$.

> [!info] Applicazione tipica: VPN
> La modalità *Tunnel* è lo standard per le **VPN** (*Virtual Private Network*) ***gateway-to-gateway*** su reti insicure: **solo i *gateway*** devono implementare IPSec, mentre il traffico nelle reti private interne resta in chiaro ma invisibile dall'esterno.

##### Security Association (SA)

Per condividere chiavi segrete e concordare gli algoritmi crittografici, le due parti definiscono una ***Security Association* (SA)**: una relazione logica **unidirezionale** che stabilisce <u>come elaborare i pacchetti</u> (algoritmi, chiavi, *IV*, *lifetime* e modalità *Transport*/*Tunnel*). Ogni SA implementa **un solo servizio** (**AH** *oppure* **ESP**), per cui applicarli entrambi sullo stesso traffico richiede più SA.

###### SAD e SPD

La gestione operativa delle SA e del traffico si appoggia a due database locali:

- **SAD** (*Security Association Database*): memorizza le SA attive, ciascuna identificata univocamente da **3 parametri**: lo **SPI** (*Security Parameters Index*, univoco nel SAD del destinatario e trasportato nell'header AH/ESP), l'**indirizzo IP di destinazione** e l'**identificatore del protocollo** (**AH** o **ESP**).
- **SPD** (*Security Policy Database*): contiene le *Security Policy* che filtrano il traffico tramite **selettori** (IP sorgente/destinazione, *UserID* del SO, protocollo di trasporto, porte) e applicano l'azione prevista: `protect` (rimandando alla SA nel SAD), `discard` o `allow`.

###### Generazione delle SA

La creazione e negoziazione dei parametri di una SA avviene in **2 modi**:

- **Manuale**: configurazione statica da parte dell'amministratore, utilizzabile solo per <u>reti piccole e statiche</u>.
- **Automatica**: generazione dinamica delle chiavi tramite il protocollo **IKEv2** (*Internet Key Exchange*, **RFC 7296**).

#### Protocolli di sicurezza: AH ed ESP

##### Authentication Header (AH)

**AH** garantisce **integrità e autenticazione** (del *payload* e dei campi immutabili dell'header IP) oltre al servizio ***anti-replay***, utilizzando un codice **MAC** (es. `HMAC-MD5-96`, `HMAC-SHA-1-96`, `HMAC-SHA-256`) basato su chiave segreta condivisa (<u>non cifra i dati</u>).

> [!info] Digressione: Codice MAC
> Il **MAC** (*Message Authentication Code*) è un autenticatore di dimensione fissa e ridotta $\;MAC = C_{K}(M)\;$ calcolato su messaggio $M$ e chiave segreta $K$; a differenza della cifratura è **irreversibile** (dal MAC non si risale a $M$). Il mittente invia $M$ e $MAC = C_{K}(M)$, mentre il destinatario ricalcola $C_{K}(M)$ con la chiave condivisa $K$ e verifica che i due valori coincidano:
> - ***Cipher-based MAC***: usa un cifrario simmetrico a blocchi, come il **CBC-MAC** (DES/AES in modalità CBC con $\;IV = 0\;$, inviando come MAC <u>solo l'ultimo blocco cifrato</u>).
> - **HMAC** (*Keyed-Hash MAC*, **RFC 2104**): combina una funzione hash $H$ con $K$ (concettualmente $H(M \,\|\, K)$) tramite le costanti fisse $\text{ipad}$ e $\text{opad}$:
> $$\text{HMAC}(K, m) = H\big((K \oplus \text{opad}) \,\|\, H((K \oplus \text{ipad}) \,\|\, m)\big)$$

###### Struttura e calcolo dell'ICV

L'header AH è composto dai campi `Next Header` (8 bit, protocollo successivo), `Payload Length` (8 bit, lunghezza AH), `RESERVED` (16 bit), `SPI` (32 bit), `Sequence Number` (32 bit) e `Authentication Data` (multiplo di 32 bit, es. 8 *word* con `HMAC-SHA-256`, contenente l'**ICV** - *Integrity Check Value*).

Il codice MAC (**ICV**) viene calcolato su **3 elementi**:

1) Il ***payload* IP** immutabile (es. segmento TCP/UDP),
2) L'**intestazione AH**, impostando `Authentication Data` a `0` durante il calcolo,
3) I **campi IP immutabili o prevedibili** (es. lunghezza header, indirizzi IP sorgente e destinazione), mentre i **campi mutabili** in transito (es. `TTL`, `Header Checksum`) vengono <u>azzerati</u> prima del computo.

###### Servizio Anti-Replay

Previene gli **attacchi *replay***, in cui un estraneo cattura un pacchetto autentico e lo ritrasmette per causare malfunzionamenti o DoS. Alla creazione della SA, il mittente inizializza a `0` un contatore a 32 bit inserito in `Sequence Number` e incrementato ad ogni invio (raggiunto il limite $\;2^{32}-1\;$ occorre generare una nuova SA).

Poiché IP non garantisce l'ordine di consegna, il ricevente mantiene una **finestra scorrevole** di $W$ elementi (tipicamente $\;W = 64\;$, indici da $N-W+1$ a $N$):

1) **A sinistra della finestra** ($\le N-W$) o **già contrassegnato** dentro la finestra: il pacchetto è vecchio o duplicato e viene **scartato**.
2) **Nuovo dentro la finestra**: si verifica il MAC e, se autentico, si contrassegna il relativo slot.
3) **Nuovo a destra della finestra** ($> N$): si verifica il MAC e, se autentico, **si fa avanzare la finestra** (se fallisce viene scartato senza spostarla).

###### AH in Trasporto e Tunnel

- **Modalità Trasporto**: `orig IP hdr` | `AH` | `TCP` | `Data` (in IPv6 dopo *hop-by-hop, routing, fragment* e prima di *dest*); autentica l'intero pacchetto tranne i campi mutabili dell'header IP originale.
- **Modalità Tunnel**: `New IP hdr` | `AH` | `orig IP hdr` | `TCP` | `Data` (in IPv6 con relativi *ext headers*); autentica <u>l'intero pacchetto IP originale</u>, escludendo solo i campi mutabili del nuovo header IP esterno.

##### Encapsulating Security Payload (ESP)

**ESP** fornisce **riservatezza** del contenuto, **riservatezza (limitata) del flusso** (in tunnel mode) e, **opzionalmente, autenticazione** (con *anti-replay*) di payload e campi ESP. Supporta cifrari simmetrici (**DES**, **3DES**, **AES**) in modalità **CBC** o **GCM** (*Galois/Counter Mode*).

###### Struttura pacchetto ESP

Il pacchetto ESP si suddivide in **3 parti**:

1) **Header ESP** (<u>in chiaro</u>, ma autenticato): `SPI` (32 bit) e `Sequence Number` (32 bit).
2) **Payload e Trailer ESP** (**cifrati e autenticati**): `Payload Data` (segmento trasporto o intero pacchetto IP), `Padding` (`0–255` byte per allineamento al blocco e lunghezza multipla di 32 bit), `Pad Length` (8 bit) e `Next Header` (8 bit, tipo di contenuto incapsulato).
3) **Trailer di Autenticazione** (opzionale, <u>fuori cifratura</u>): `Authentication Data` (contiene l'**ICV** calcolato da `SPI` a `Next Header`).

###### ESP in Trasporto e Tunnel

- **Modalità Trasporto**: `orig IP hdr` | `ESP hdr` | `[TCP | Data | ESP trlr]` *(cifrato)* | `ESP auth` (in IPv6 cifra anche l'header `dest`). L'intestazione IP originale resta <u>non cifrata e non autenticata</u>.
- **Modalità Tunnel**: `New IP hdr` | `ESP hdr` | `[orig IP hdr | TCP | Data | ESP trlr]` *(cifrato)* | `ESP auth` (in IPv6 cifra anche gli *ext headers* interni). Cifra e autentica l'intero pacchetto IP originale, lasciando scoperto solo `New IP hdr`.

##### Combinazione di SA (*SA Bundles*)

Poiché una singola SA realizza **solo AH o solo ESP**, per avere sia riservatezza che autenticazione (o protezioni su tratte diverse, es. auth *end-to-end* tra host e cifratura *gateway-to-gateway*) si combinano più SA in un ***SA Bundle*** mediante ***Transport adjacency*** (più header IPSec in trasporto sullo stesso pacchetto) o ***Iterated tunneling*** (più tunnel annidati).

###### Combinazioni per Riservatezza e Autenticazione

1) **ESP con opzione di autenticazione** (singola SA): applica cifratura e autenticazione (ICV calcolato sul **testo cifrato**); in modalità trasporto <u>non protegge l'header IP originale</u>, mentre in tunnel protegge l'intero pacchetto IP interno.
2) ***Bundle Transport Adjacency*** (`ESP senza auth` trasporto $\rightarrow$ `AH` trasporto): applica prima ESP senza autenticazione e poi AH in trasporto. Rispetto a ESP autenticato ha il vantaggio di **autenticare anche l'intestazione IP originale** (indirizzi sorgente e destinazione), calcolando sempre il MAC sul **testo cifrato**.
3) ***Bundle Transport-Tunnel*** (`AH` trasporto $\rightarrow$ `ESP` tunnel): applica prima AH in trasporto sul pacchetto in chiaro e poi ESP in tunnel (con o senza auth). Garantisce sia l'**autenticazione *end-to-end* dell'header IP originale** sia il calcolo del MAC direttamente sul **testo in chiaro**.

---

