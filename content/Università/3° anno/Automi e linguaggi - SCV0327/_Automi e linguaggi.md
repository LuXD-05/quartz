### Lezioni

- [[Università/3° anno/Automi e linguaggi - SCV0327/|]]

### Prompt

Trasforma il materiale allegato (slide, pagine di libro o appunti) in appunti per Obsidian (Markdown + LaTeX) compatibili con il rendering di Quartz. Segui RIGOROSAMENTE tutte le seguenti regole senza eccezioni:

1. OUTPUT IN BLOCCO TXT UNICO:

- Racchiudi l'intera risposta dentro un singolo blocco di codice ```txt ... ``` così l'interfaccia web non renderizza né spezza le formule e posso copiare tutto il sorgente grezzo intatto.
- Non tagliare, non riassumere e non troncare nessuna parte: copri tutto il materiale fornito dall'inizio alla fine.

2. SINTASSI LATEX E COLOR-CODING:

- Usa ESCLUSIVAMENTE `$ ... $` per la matematica inline e `$$ ... $$` per le formule su riga singola (mai `\(` o `\[` e mai formule lasciate fuori dai dollari).
- NON mettere MAI il grassetto `** ... **` attorno a testo che contiene `$ ... $` (chiudi sempre `**` prima del `$`).
- Usa `<u>...</u>` per sottolineare vincoli, condizioni chiave e parole fondamentali.
- Usa il color-coding in LaTeX in modo coerente per distinguere i diversi oggetti/automi/linguaggi (es. `\color{aqua}{...}`, `\color{lightgreen}{...}`, `\color{orchid}{...}`, `\color{lightcoral}{...}`, `\textcolor{#EF9800}{...}`, e `\color{yellow}{...}` per definizioni/risultati principali).

3. GERARCHIA DEI TITOLI E SPAZIATURA (QUARTZ):

- Inizia con un unico titolo `### Nome Argomento`.
- Usa `####` SOLO per separare pochissimi macro-argomenti principali.
- Usa `#####` per i sotto-argomenti e `######` per i singoli casi specifici.
- NON inserire righe vuote (newline extra) tra un titolo, un paragrafo, un elenco e un callout: mantieni il testo compatto.

4. ELENCHI E CALLOUT OBSIDIAN:

- NON iniziare MAI un elenco puntato o numerato senza prima una breve riga introduttiva.
- Evita elenchi annidati su troppi livelli (massimo 1 livello di indentazione): se ci sono molti dettagli, usa brevi paragrafi discorsivi o callout.
- Usa i callout Obsidian (`> [!info]`, `> [!important]`, `> [!example]`, `> [!note]`) per dimostrazioni, osservazioni ed esempi, ma mantieni il titolo del callout semplice e testuale (NON mettere formule LaTeX complesse nel titolo del callout).

5. CHIAREZZA E COMPLETEZZA PER L'ESAME:

- Stile diretto, ad alta densità informativa e zero chiacchiere introduttive o conclusive.
- Se un'ipotesi o una premessa vale per più casi, scrivila una sola volta nella sezione padre senza ripeterla in ogni sotto-caso.
- Nelle dimostrazioni e nelle costruzioni non saltare passaggi logici o formule intermedie: riporta esplicitamente tutti gli step matematici (es. doppia implicazione $\implies$ e $\Longleftarrow$, caso base e passo induttivo) spiegando chiaramente il perché di ogni passaggio in modo che gli appunti siano subito comprensibili durante lo studio.
