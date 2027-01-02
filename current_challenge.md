# Sfida del Giorno: La Scalata della Torre (Alla scoperta del ciclo `for`)

Nello scorso esercizio hai domato il ciclo `while` alla perfezione! Spesso, però, quando sappiamo a priori quante volte dobbiamo ripetere un'azione (ad esempio "ripeti per $N$ volte"), i programmatori C preferiscono uno strumento più compatto ed elegante: il **ciclo `for`**.

Nel ciclo `while` dovevi scrivere l'inizializzazione fuori, la condizione tra le parentesi e l'incremento dentro il blocco:
```c
int i = 1;         // 1. Inizializzazione
while (i <= 5) {   // 2. Condizione
    // istruzioni...
    i++;           // 3. Incremento
}
```

Il ciclo `for` condensa tutte e tre queste fasi in un'unica riga pulita e leggibile:
```c
for (int i = 1; i <= 5; i++) {
    // istruzioni eseguite per i = 1, 2, 3, 4, 5
}
```

---

### Lo Scenario
Kevin il Guerriero si trova davanti alla temibile **Torre dei Goblin**. La torre è composta da più piani: a ogni piano superato, Kevin trova un baule contenente **15 monete d'oro**.

Vogliamo creare un programma che calcoli la scalata e il bottino totale raccolto!

---

## Obiettivi

1. **Input dell'utente:** Chiedi all'utente quanti piani ha la torre e salva il valore in una variabile `int piani`.
2. **La variabile accumulatore:** Crea una variabile per tenere il conto del bottino totale (es. `int totale_oro = 0;`). *Attenzione: è fondamentale inizializzarla a 0 prima del ciclo!*
3. **Il ciclo `for`:** Usa un ciclo `for` con una variabile contatore `i` che parte dal piano 1 e arriva fino al numero di `piani` inserito dall'utente (`i <= piani`):
   - A ogni piano, aggiungi 15 al bottino totale (`totale_oro = totale_oro + 15;` oppure l'abbreviazione `totale_oro += 15;`).
   - Stampa una riga che mostri il piano appena completato e le monete raccolte finora a quel piano (vedi esempio di output).
4. **Resoconto finale:** Fuori dal ciclo, stampa il totale complessivo dell'oro conquistato con una frase celebrativa.

#### Esempio di output desiderato (se l'utente inserisce 3 piani):
```text
Quanti piani della torre vuoi scalare? 3

=== INIZIA LA SCALATA ===
Piano 1 completato! Oro raccolto finora: 15 monete.
Piano 2 completato! Oro raccolto finora: 30 monete.
Piano 3 completato! Oro raccolto finora: 45 monete.

Kevin ha ripulito l'intera torre e torna a casa con 45 monete d'oro!
```

---

## Codice di partenza (Template)

Ecco la base pronta su cui puoi lavorare:

```c
#include <stdio.h>

int main() {
    int piani;
    int totale_oro = 0; // Il nostro accumulatore

    // 1. Chiedi all'utente il numero di piani
    

    // 2. Ciclo for per scalare i piani
    

    // 3. Stampa finale del bottino
    

    return 0;
}
```

---

## La mia soluzione e i miei dubbi
[Incolla qui il tuo codice e scrivi pure qualsiasi domanda o curiosità ti sia venuta durante la scrittura!]