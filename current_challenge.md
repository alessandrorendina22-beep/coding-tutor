# Sfida del Giorno

### La Scalata della Torre di Kevin: Scopriamo il Ciclo `for`!

Nell'ultima sfida hai dominato il ciclo `while` per gestire i colpi di spada di Kevin. Come hai visto, per usare un contatore nel `while` abbiamo dovuto fare tre cose in punti diversi del programma:
1. **Inizializzare** la variabile prima del ciclo (`int colpo = 1;`).
2. Scrivere la **condizione** tra le parentesi tonde (`colpo <= i`).
3. Ricordarci di fare l'**incremento** dentro le parentesi graffe (`colpo++;`).

In C esiste uno strumento più compatto ed elegante, pensato appositamente per le situazioni in cui sappiamo già quante volte vogliamo ripetere un'azione: il **ciclo `for`**.

La sua sintassi raccoglie tutto in un'unica riga:
```c
for (int i = 1; i <= n; i++) {
    // Istruzioni ripetute a ogni giro
}
```

Ora Kevin è pronto a mettersi alla prova nella **Torre dell'Addestramento**: una torre a più piani piena di fantocci da allenamento. A ogni piano completato, Kevin guadagna punti esperienza (EXP) che si accumulano nel tempo!

---

## Obiettivi

Scrivi un programma in C che:

1. Chieda all'utente quanti piani della torre Kevin intende scalare (es. `5`).
2. Utilizzi una variabile "accumulatore" per tenere traccia dei punti esperienza guadagnati (inizializzata a `0`).
3. Utilizzi un **ciclo `for`** che parta dal piano `1` e arrivi fino al numero di piani scelto dall'utente:
   - A ogni piano, Kevin sconfigge un bersaglio e guadagna **50 punti EXP**.
   - Aggiungi questi 50 punti alla variabile accumulatore dell'esperienza totale.
   - Stampa a video una riga per ogni piano, indicando il piano attuale e l'EXP accumulata fino a quel momento (es. `Piano 1 completato! EXP totale: 50`).
4. Al termine del ciclo, stampa un messaggio finale di congratulazioni che riassuma quanti piani ha scalato e il punteggio EXP finale complessivo.

### Template di partenza:
```c
#include <stdio.h>

int main() {
    int piani_totali;
    int exp_totale = 0; // Il nostro accumulatore: parte da 0!

    // 1. Chiedi all'utente il numero di piani da scalare
    
    // 2. Imposta il ciclo for da 1 a piani_totali
    
    // 3. Stampa il messaggio di fine allenamento con il totale
    
    return 0;
}
```

---

## La mia soluzione e i miei dubbi
```c
// Incolla qui il tuo codice


```

*Scrivi qui eventuali dubbi o domande:*
- 