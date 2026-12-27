# Sfida del Giorno: La Corsa ad Ostacoli di Kevin (Il Ciclo `for`)

Nell'ultima sfida hai dominato il ciclo `while`. Quando sappiamo esattamente quante volte dobbiamo ripetere un'azione, in C esiste uno strumento ancora più compatto ed elegante: il **ciclo `for`**.

Nel `while` dovevi:
1. Inizializzare la variabile prima del ciclo (`int colpo = 1;`).
2. Scrivere la condizione (`while (colpo <= totale)`).
3. Incrementare a mano dentro le graffe (`colpo++;`).

Il ciclo `for` unisce tutte e tre queste cose in un'unica riga:
```c
for (int i = 1; i <= totale; i++) {
    // codice da ripetere
}
```

Oggi Kevin deve affrontare un percorso di addestramento militare: deve superare una serie di ostacoli e accumulare punti esperienza (EXP)!

---

## Obiettivi

Scrivi un programma in C che:

1. Chieda a Kevin quanti ostacoli vuole superare oggi (es. 5).
2. Utilizzi un **ciclo `for`** per fargli superare gli ostacoli uno alla volta, partendo da 1 fino al numero scelto.
3. Per ogni ostacolo superato, stampi un messaggio come:  
   `Ostacolo 1 superato! (+15 EXP)`  
   `Ostacolo 2 superato! (+15 EXP)`  
   ...e così via.
4. Tenga traccia dell'esperienza accumulata usando una variabile **accumulatore** (es. `punti_totali = punti_totali + 15;` o la forma contratta `punti_totali += 15;`).
5. Alla fine del ciclo, stampi il riepilogo con l'esperienza totale guadagnata e una frase di congratulazioni tra virgolette (`\"...\"`).

### Esempio di esecuzione:
```text
Quanti ostacoli deve superare Kevin? 4

Ostacolo 1 superato! (+15 EXP)
Ostacolo 2 superato! (+15 EXP)
Ostacolo 3 superato! (+15 EXP)
Ostacolo 4 superato! (+15 EXP)

Allenamento completato!
Esperienza totale guadagnata: 60 EXP
"Ottimo lavoro Kevin, sali di livello!"
```

---

## La mia soluzione e i miei dubbi

```c
#include <stdio.h>

int main() {
    // Scrivi qui il tuo codice
    
    return 0;
}
```

*(Scrivi qui sotto se hai avuto dubbi o difficoltà durante la stesura del codice!)*