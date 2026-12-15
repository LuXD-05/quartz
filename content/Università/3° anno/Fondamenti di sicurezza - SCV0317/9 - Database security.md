# Lezione 9

### Controllo degli accessi in SQL

Il **controllo degli accessi** regola le <u>operazioni</u> eseguibili sui dati con lo scopo di limitare le azioni effettuate su di essi per prevenirne compromissioni a <u>correttezza e sicurezza</u>.

###### Componenti

Si definiscono dei componenti:

![396](https://i.imgur.com/rTY4v7M.png)

- **Politiche di sicurezza**: regole/principi secondo cui l'organizzazione vuole proteggere i propri dati,
- **Autorizzazioni**: traduzione delle politiche in diritti specifici che abilitano certe azioni delle entità sui dati formalizzate come `(soggetto, oggetto, privilegio)`,
- ***Reference monitor***: meccanismo che intercetta ogni comando e decide, in base alle autorizzazioni, se concedere o negare l'accesso ai dati.

##### Sistemi

Esistono 2 tipi di sistemi:

- **Chiusi**: in cui le autorizzazioni indicano cosa ogni entità <u>può</u> fare sui dati,
- **Aperti**: in cui le autorizzazioni indicano cosa ogni entità <u>non può</u> fare sui dati.

#### Politiche

##### DAC

**DAC** (*Discretionary Access Control*, <u>politiche discrezionali</u>) attua i controlli in base all'identità del soggetto e concede l'accesso solo se si trova almeno 1 autorizzazione esplicita per esso. "Discrezionali" in quanto permettono agli utenti di concedere/revocare autorizzazioni a propria discrezione.

##### RBAC

**RBAC** (*Role-Based Access Control*, <u>politiche basate sui ruoli</u>) assegna privilegi a dei **ruoli**: funzioni all'interno dell'organizzazione. I soggetti a cui vengono assegnati 1 o più ruoli ne ottengono i privilegi.

![](https://i.imgur.com/4Oiqv3S.png)

> [!info] Gerarchie di ruoli
> Si possono stabilire delle **gerarchie** tra i ruoli legandoli con una <u>relazione di ereditarietà</u> (simbolo $\geq$) tale per cui, dati 2 ruoli $r_{1}$ ed $r_{2}$, $r_{1} \geq r_{2}$ implica che:
> - $r_{1}$ eredita tutti i privilegi assegnati ad $r_{2}$,
> - Tutti gli utenti con ruolo $r_{1}$ sono anche utenti associati ad $r_{2}$.

###### Vantaggi

Il RBAC ha dei vantaggi:

- Un ruolo può comprendere un certo <u>numero di privilegi</u> (non necessario specificare ogni autorizzazione per fare un'azione, basta assegnare il ruolo),
- Un ruolo è più <u>stabile degli utenti</u> che possono cambiare mansione più frequentemente (basta cambiare ruolo, non eliminare e reinserire tutte le autorizzazioni).

#### Modello

In SQL, il modello di riferimento per il controllo degli accessi si basa su quello di ***IBM System R*** (1° in un DBMS relazionale SQL), rispetto a cui il modello attuale di SQL standard (sistema chiuso) aggiunge: ruoli, diversa semantica di revoca e nuovi privilegi/oggetti di autorizzazione.

###### Ownership

La gestione dei privilegi è decentralizzata mediante ***ownership***: l'utente che crea un oggetto ne è <u>proprietario</u> (ha tutti i privilegi) e può <u>delegarli ad altri utenti</u> (questi riguardano operazioni come `CREATE`, `SELECT`, `INSERT`, `DELETE`, `UPDATE`, `REFERENCES`, `TRIGGER`, `UNDER`, `USAGE`, `EXECUTE`...).

##### GRANT

Le autorizzazioni sono concesse attraverso il comando `GRANT` (eseguibile solo dal proprietario) che permette di <u>impostare i privilegi dei ruoli</u> e di <u>assegnare i ruoli ad altri utenti</u>.

###### Sintassi

La sintassi del comando è la seguente:

```sql
-- ASSEGNAZIONE PRIVILEGI
GRANT { <privilegi> | ALL PRIVILEGES }  -- Lista dei privilegi da concedere (ALL = tutti)
ON [ <qualificatore> ] <oggetto>        -- Nome o qualificatore dell'oggetto di cui concedere i privilegi
TO { <utenti> | <ruoli> | PUBLIC }      -- Utenti/ruoli a cui concedere i privilegi (PUBLIC = tutti utenti/ruoli)
[ WITH GRANT OPTION ] | [ WITH HIERARCHY OPTION ];
-- WITH GRANT OPTION     --> Consente la delega dei privilegi dell'oggetto a terzi
-- WITH HIERARCHY OPTION --> (Solo per SELECT) propaga i privilegi a tutte le sotto-tabelle della tabella oggetto

-- ASSEGNAZIONE RUOLI
GRANT <ruoli>                       -- Lista dei ruoli da assegnare
TO { <utenti> | <ruoli> | PUBLIC }  -- Lista degli utenti/ruoli a cui assegnare i ruoli (PUBLIC = tutti)
[ WITH ADMIN OPTION ];              -- Consente al destinatario di assegnare tali ruoli a terzi
```

> [!info] Nota
> `GRANT` applica privilegi ad intere relazioni eccetto per `SELECT`, `INSERT` e `UPDATE`, per cui è possibile specificare le <u>colonne</u> a cui si applicano i privilegi.
> In più, abilitando dei ruoli a ricoprirne altri, si implementa implicitamente la **gerarchia dei ruoli**.

##### REVOKE

I privilegi vengono revocati col comando `REVOKE` (eseguibile solo da chi li ha concessi) che permette di revocare <u>sia privilegi sia ruoli</u>.

###### Sintassi

La sintassi del comando è la seguente:

```sql
-- REVOCA PRIVILEGI
REVOKE [ { GRANT OPTION FOR | HIERARCHY OPTION FOR } ] <privilegi>  -- Lista privilegi da revocare
ON [ <qualificatore> ] <oggetto>  -- Nome o qualificatore dell'oggetto a cui revocare i privilegi
FROM { <utenti> | <ruoli> }       -- Utenti/ruoli a cui revocare i privilegi
{ RESTRICT | CASCADE };           -- Blocca revoca se si propaga ad altri privilegi ereditati | Revoca a cascata di tutti i privilegi
-- GRANT OPTION FOR     --> Per revocare GRANT OPTION da privilegi/ruoli
-- HIERARCHY OPTION FOR --> Per revocare HIERARCHY OPTION da privilegi/ruoli

-- REVOCA RUOLI
REVOKE [ ADMIN OPTION FOR ] <ruoli>  -- Lista di ruoli da revocare
FROM { <utenti> | <ruoli> }          -- Lista di utenti/ruoli a cui revocare i ruoli
{ RESTRICT | CASCADE };
-- ADMIN OPTION FOR                  --> Per revocare ADMIN OPTION da utenti/ruoli
```

> [!info] Nota
> In caso un utente abbia ricevuto un privilegio/ruolo da <u>multiple fonti diverse</u> (indipendenti dall'utente che revoca), esso lo <u>manterrà</u> affinché <u>tutte le fonti</u> che glielo hanno assegnato non glielo revochino.

---

