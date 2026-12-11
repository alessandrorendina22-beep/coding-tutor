# Sfida del Giorno

### L'Ascesa alla Torre delle Illusioni: Il Ciclo `for` e gli Accumulatori

Nello scorso esercizio hai padroneggiato il ciclo `while` per gestire la ripetizione di un'azione. Hai notato che per contare i colpi abbiamo dovuto:
1. Creare e inizializzare una variabile contatore prima del ciclo (`int colpo = 1;`).
2. Scrivere la condizione nel ciclo (`while (colpo <= totale)`).
3. Incrementare la variabile alla fine del blocco (`colpo++;`).

Nel mondo della programmazione questa struttura ricorre così spesso che il C mette a disposizione uno strumento più compatto ed elegante: il **ciclo `for`**.

Il ciclo `for` raggruppa queste tre operazioni in un'unica riga:
```c
for (inizializzazione; condizione; incremento) {
    // istruzioni da ripetere
}
```

Ad esempio:
```c
for (int i = 1; i <= 5; i++) {
    printf("Passo numero %d\n", i);
}
```

Inoltre, in questa sfida introdurremo il concetto di **accumulatore**: una variabile (solitamente inizializzata a 0) a cui, a ogni giro del ciclo, sommiamo un nuovo valore usando l'operatore di incremento rapido `+=` (es. `totale_xp += xp_guadagnati;` equivale a `totale_xp = totale_xp + xp_guadagnati;`).

---

### La Missione
Kevin ha deciso di affrontare la **Torre delle Illusioni**! La torre è composta da un certo numero di piani decisi dal giocatore. A ogni piano completato, Kevin sconfigge un guardiano e ottiene **50 Punti Esperienza (XP)**.

Dovrai scrivere un programma che utilizzi un ciclo `for` per accompagnare Kevin piano dopo piano e calcolare l'esperienza totale accumulata alla fine della scalata.

---

## Obiettivi

1. **Input utente:** Chiedi all'utente quanti piani della torre vuole scalare Kevin (un numero intero).
2. **Ciclo `for`:** Utilizza un ciclo `for` con una variabile contatore (es. `piano`) che parte da `1` e arriva fino al numero di piani inserito.
3. **Accumulatore XP:** 
   - Dichiara una variabile per i punti totali inizializzata a `0` (es. `int xp_totali = 0;`).
   - A ogni iterazione del ciclo aggiungi 50 XP al totale.
   - Stampa a schermo un messaggio per ogni piano, indicando il piano attuale e gli XP guadagnati finora o al singolo piano.
4. **Resoconto finale:** Al termine del ciclo, stampa un messaggio conclusivo che mostri il totale complessivo dei punti esperienza guadagnati da Kevin.

### Esempio di esecuzione atteso:
```text
Quanti piani della torre vuoi scalare? 3

--- Inizio della Scalata ---
Piano 1 completato! (+50 XP)
Piano 2 completato! (+50 XP)
Piano 3 completato! (+50 XP)
----------------------------
Scalata completata! Kevin ha guadagnato un totale di 150 XP!
```

---

## Template di partenza

```c
#include <stdio.h>

int main() {
    // 1. Dichiarazione delle variabili
    
    // 2. Richiesta input all'utente
    
    // 3. Ciclo for per la scalata e l'accumulo di XP
    
    // 4. Stampa finale del risultato
    
    return 0;
}
```

---

## La mia soluzione e i miei dubbi

```c
// Incolla qui il tuo codice C
```

**I miei dubbi o domande:**
- (Scrivi qui eventuali dubbi o curiosità che ti sono venuti mentre scrivevi il codice!)