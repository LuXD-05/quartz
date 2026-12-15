# Lezione 1

### Conoscenze preliminari

Serve sta merda per l'ennesimo esame di matematica nel corso di informatica:

##### Insiemi

##### Relazioni

##### Funzioni

##### Induzione

##### Logica

##### Alfabeti

Un **alfabeto** ${} \Sigma {}$ è un insieme <u>finito e non vuoto</u> di simboli (caratteri), mentre una **stringa** su $\Sigma$ è una qualsiasi sequenza finita di simboli di ${} \Sigma {}$ (anche <u>stringa vuota</u> $\epsilon$).

La **lunghezza** $|w|$ di una stringa $w$ è il n° di simboli da cui la stringa è composta ($|\epsilon| = 0$).

###### Concatenazione

Date 2 stringhe $\alpha$ e $\beta$ su ${} \Sigma {}$, la **concatenazione** di $\alpha$ con $\beta$ si indica con $\color{lightgreen}{\alpha\beta}$ e la stringa risultante è composta dai <u>simboli di</u> $\alpha$ <u>seguiti da quelli di</u> $\beta$ (nota: $\epsilon\alpha = \alpha\epsilon = \alpha$).

###### Prefissi e postfissi

Date $\alpha$ e $\beta$ su ${} \Sigma {}$, $\beta$ è un:

- **Prefisso** di $\alpha$: se esiste una stringa $\gamma \;\rightarrow\; \alpha = \beta\gamma$,
- **Postfisso** di $\alpha$: se esiste una stringa $\gamma \;\rightarrow\; \alpha = \gamma\beta$.

###### Potenza di un alfabeto

La **potenza** $n$-esima dell'alfabeto ${} \Sigma {}$ (con $n \geq 0$) indicata con ${} \Sigma^{n} {}$, è l'<u>insieme delle stringhe</u> su ${} \Sigma {}$ di <u>lunghezza</u> $n$.

> [!info] Altri insiemi
> L'insieme di tutte le stringhe su $\Sigma$ è definito come segue:
> $$\Sigma^{*} = \bigcup_{n \geq 0} \Sigma^{n}$$
> L'insieme di tutte le stringhe <u>non vuote</u> su $\Sigma$ è definito come segue:
> $$\Sigma^{+} = \bigcup_{n \geq 1} \Sigma^{n}$$

###### Linguaggio

Un linguaggio su $\Sigma$ è un qualunque insieme di stringhe $L \subseteq \Sigma^{*}$.

---

Prossima lezione: [[2 - DFA]]

