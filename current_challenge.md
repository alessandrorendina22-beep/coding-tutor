# Sfida del Giorno: Il Ciclo `for` e la Scalata del Dungeon

Ciao Kevin! Negli scorsi esercizi hai dominato il ciclo `while`, capendo come funzionano una condizione di ripetizione e un contatore manuale.

Oggi introduciamo uno degli strumenti più usati in assoluto in C: il **ciclo `for`**.

---

### Breve spiegazione teorica: dal `while` al `for`

Nel ciclo `while` dovevi scrivere il contatore su tre righe diverse:
1. Creare la variabile prima del ciclo (`int i = 1;`)
2. Verificare la condizione (`while (i <= totale)`)
3. Incrementare il contatore alla fine del blocco (`i++;`)

Il ciclo **`for`** serve a fare esattamente la stessa cosa, ma racchiude tutto in una sola riga elegante:

```c
for (int i = 1; i <= totale; i++) {
    // Istruzioni da ripetere
}
```

La parentesi del `for` è divisa in tre parti separate da un punto e virgola (`;`):
1. **Inizializzazione:** `int i = 1;` (crea e imposta il punto di partenza).
2. **Condizione:** `i <= totale;` (finché è vera, il ciclo continua).
3. **Incremento:** `i++` (l'azione eseguita alla fine di ogni singolo giro).

---

### La Missione

Kevin ha deciso di addentrarsi in un dungeon popolato da mostri per salire di livello. Ogni stanza liberata gli garantisce **50 Punti Esperienza (XP)**. 

Dovrai chiedere all'avventuriero quante stanze vuole esplorare e, usando un ciclo `for`, mostrare l'avanzamento piano per piano, calcolando alla fine il totale di XP guadagnati!

---

## Obiettivi

1. **Variabili:** Dichiara una variabile per memorizzare il numero di stanze scelte dall'utente e una variabile `totale_xp` inizializzata a `0`.
2. **Input:** Chiedi all'utente con `printf` e `scanf` quante stanze vuole esplorare.
3. **Il ciclo `for`:** Costruisci un ciclo `for` con un contatore `i` che parta da `1` e arrivi fino al numero di stanze inserito.
4. **All'interno del ciclo:**
   - Stampa il messaggio di completamento della stanza corrente (es. `Stanza 1 completata! Guadagnati 50 XP.`).
   - Aggiungi ogni volta 50 punti alla variabile `totale_xp` (puoi usare `totale_xp = totale_xp + 50;` oppure la forma compatta `totale_xp += 50;`).
5. **Fuori dal ciclo:** Terminato il dungeon, stampa un messaggio di riepilogo con il totale complessivo degli XP guadagnati e il consueto a capo `\n`.

---

### Template di partenza

Come promesso, ecco lo scheletro pronto su cui puoi scrivere:

```c
#include <stdio.h>

int main() {
    // 1. Dichiara qui le variabili necessarie
    
    // 2. Chiedi all'utente il numero di stanze
    
    // 3. Esegui il ciclo for
    
    // 4. Stampa finale del riepilogo
    
    return 0;
}
```

---

## La mia soluzione e i miei dubbi
*(Incolla qui il tuo codice e scrivi pure qualsiasi dubbio o domanda ti venga in mente!)*