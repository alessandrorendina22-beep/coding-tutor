# Sfida del Giorno: Il Ciclo `for` e l'Accumulatore di XP

Nello scorso esercizio hai dominato alla grande il ciclo `while`! Ora è il momento di fare un passo in avanti e scoprire il ciclo più utilizzato in assoluto dai programmatori C: il **ciclo `for`**.

### Perché un altro ciclo?
Con il `while` hai dovuto fare tre cose in punti diversi del codice:
1. Creare e inizializzare il contatore *prima* del ciclo (`int colpo = 1;`).
2. Scrivere la condizione nelle parentesi tonde (`colpo <= n`).
3. Incrementare il contatore in fondo al blocco (`colpo++;`).

Il ciclo **`for`** fa esattamente la stessa cosa, ma racchiude questi tre passaggi in **un'unica riga**, rendendo il codice molto più compatto, ordinato e a prova di distrazione!

Ecco la sua sintassi:
```c
for (inizializzazione; condizione; incremento) {
    // codice da ripetere
}
```

Esempio pratico:
```c
for (int i = 1; i <= 5; i++) {
    printf("Giro numero %d\n", i);
}
```

---

### La Missione di Oggi: L'Allenamento di Kevin

Il nostro guerriero Kevin deve accumulare **Punti Esperienza (XP)** prima di affrontare il prossimo boss nel dungeon.

Vogliamo creare un programma che simuli le sessioni di allenamento di Kevin e calcoli i suoi XP totali usando una variabile speciale chiamata **accumulatore** (una variabile che parte da 0 e a cui sommiamo man mano i nuovi punti).

## Obiettivi

1. **Input dell'utente:** Chiedi all'utente quanti round di allenamento deve completare Kevin (un numero intero, ad esempio `5`).
2. **La variabile accumulatore:** Dichiara una variabile `int xp_totali = 0;` prima del ciclo.
3. **Il ciclo `for`:** Scrivi un ciclo `for` che parta dal round `1` e arrivi fino al numero di round scelto dall'utente.
4. **All'interno del ciclo:**
   - A ogni round, Kevin ottiene **10 XP** (somma 10 alla variabile `xp_totali`).
   - Stampa il round corrente e gli XP totali accumulati fino a quel momento (es: `Round 1 completato! XP attuali: 10`).
5. **Output finale:** Al termine del ciclo (fuori dalle parentesi graffe), stampa un messaggio conclusivo che mostri il totale complessivo di XP ottenuti da Kevin.

---

## La mia soluzione e i miei dubbi

```c
#include <stdio.h>

int main() {
    // Scrivi qui il tuo codice!
    
    return 0;
}
```

*(Scrivi qui sotto la tua soluzione o eventuali dubbi sul ciclo `for` e sull'accumulatore!)*