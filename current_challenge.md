# Sfida del Giorno: Il Ciclo `for` e i Punti Esperienza di Kevin

Finora hai visto come usare il ciclo `while`, utilissimo quando vogliamo ripetere un'azione finché una certa condizione resta vera. 

Nel mondo della programmazione, però, capita spessissimo di sapere a priori **quante volte** vogliamo ripetere un'azione (ad esempio: "fai questa cosa esattamente 5 volte"). Per questi casi, il C mette a disposizione uno strumento più compatto ed elegante: il **ciclo `for`**.

### La sintassi del ciclo `for`
Nel ciclo `for`, inizializzazione, condizione e incremento stanno tutti comodamente dentro le parentesi tonde:

```c
for (int i = 1; i <= limite; i++) {
    // Istruzioni da ripetere
}
```

Funziona esattamente come il `while`, ma tiene il contatore (`i`) ordinato e compatto in una sola riga!

---

### La Missione

Kevin ha deciso di allenarsi duramente per salire di livello. Per ogni sessione di allenamento completata, guadagna **15 Punti Esperienza (XP)**. 

Vogliamo creare un programma che chieda all'utente quante sessioni Kevin intende completare e, tramite un ciclo `for`, tenga traccia dei progressi e calcoli il totale finale dei punti esperienza accumulati.

---

## Obiettivi

1. **Input utente:** Chiedi all'utente quante sessioni di allenamento vuole svolgere Kevin (es. 5) e salva il valore con `scanf`.
2. **Usa il ciclo `for`:** Usa un ciclo `for` con una variabile contatore (es. `i` da 1 fino al numero di sessioni inserito).
3. **Accumula l'esperienza:** 
   - Dichiara una variabile per i punti totali (es. `int totale_xp = 0;`).
   - All'interno del ciclo, aggiungi 15 punti al totale ad ogni ripetizione e stampa una frase come:  
     `"Sessione 1 completata! XP totali: 15"`  
     `"Sessione 2 completata! XP totali: 30"`
4. **Messaggio finale:** Al termine del ciclo, stampa un messaggio conclusivo che mostri il totale complessivo di XP guadagnati e una frase di congratulazioni tra virgolette (`\"...\"`).

### Template di partenza per il tuo codice:
```c
#include <stdio.h>

int main() {
    int sessioni = 0;
    int totale_xp = 0;

    // 1. Chiedi all'utente il numero di sessioni
    
    // 2. Ciclo for per calcolare e mostrare i progressi
    
    // 3. Stampa finale del totale complessivo

    return 0;
}
```

---

## La mia soluzione e i miei dubbi

```c
// Incolla qui il tuo codice


```

*Scrivi qui eventuali dubbi o domande:*