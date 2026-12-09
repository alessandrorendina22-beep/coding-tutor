# Sfida del Giorno

### L'Attacco Combinato di Kevin: Alla Scoperta del Ciclo `for`

Nel tuo ultimo esercizio hai domato il ciclo `while` alla perfezione! Ora facciamo un piccolo salto di qualità introducendo il **ciclo `for`**, che è in assoluto il ciclo più usato in C quando si conosce già in anticipo quante volte ripetere un'azione.

Mentre con il `while` dovevi dichiarare il contatore prima, controllarlo tra le parentesi e incrementarlo alla fine del blocco, il ciclo `for` compatta tutto comodamente su una sola riga:

```c
for (int i = 1; i <= n; i++) {
    // Istruzioni ripetute
}
```

#### Il Contesto
Il nostro guerriero Kevin deve affrontare una serie di manichini d'addestramento. Vuole calcolare non solo i colpi messi a segno, ma anche il **danno totale cumulativo** inflitto al termine dell'allenamento!

Ogni fendente andato a segno infligge un danno fisso (ad esempio **15 punti danno**). Il tuo programma chiederà all'utente quanti colpi Kevin deve sferrare, calcolerà il danno a ogni colpo con un ciclo `for` e, infine, mostrerà il riepilogo del danno totale.

---

## Obiettivi

1. **Dichiarare le variabili necessarie:** 
   * Una variabile per il numero di colpi totali che l'utente vuole sferrare.
   * Una variabile per il danno inflitto da ogni singolo colpo (es. 15 punti).
   * Una variabile "accumulatore" per tenere traccia del danno totale accumulato (ricordati di inizializzarla a `0`!).
2. **Input dell'utente:**
   * Chiedi all'utente quanti colpi vuole sferrare tramite `printf` e memorizza il valore con `scanf`.
3. **Il ciclo `for`:**
   * Usa un ciclo `for` con una variabile contatore (es. `i` da 1 fino al numero di colpi).
   * A ogni iterazione:
     - Aggiungi il danno del singolo colpo al danno totale.
     - Stampa a video il numero del colpo e il danno parziale raggiunto finora.
4. **Riepilogo finale:**
   * Al termine del ciclo, stampa un messaggio di completamento con il danno totale definitivo.

#### Esempio di esecuzione atteso:
```text
=== SESSIONE DI ATTACCO COMBINATO ===
Quanti fendenti deve sferrare Kevin? 3

Colpo 1! Danno accumulato: 15
Colpo 2! Danno accumulato: 30
Colpo 3! Danno accumulato: 45

Allenamento terminato! Kevin ha inflitto un totale di 45 danni!
```

---

## Template di Partenza

```c
#include <stdio.h>

int main() {
    // 1. Dichiara qui le variabili
    
    // 2. Chiedi in input il numero di colpi
    
    // 3. Esegui il ciclo for per accumulare i danni
    
    // 4. Stampa il totale finale
    
    return 0;
}
```

---

## La mia soluzione e i miei dubbi
*(Incolla qui sotto il tuo codice e scrivi pure eventuali dubbi o considerazioni!)*