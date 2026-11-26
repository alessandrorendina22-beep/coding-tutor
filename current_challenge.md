# Sfida del Giorno

### L'Allenamento di Kevin: Il Ciclo `for` e l'Accumulatore di XP

Ciao Kevin! Nel precedente esercizio hai dominato il ciclo `while`. Hai visto che per farlo funzionare servono sempre tre elementi:
1. **Inizializzare** una variabile contatore (es. `int colpo = 1;` prima del ciclo)
2. Verificare una **condizione** (es. `colpo <= totale`)
3. **Incrementare** il contatore alla fine di ogni giro (es. `colpo++;`)

Nel linguaggio C esiste uno strumento ancora più compatto ed elegante quando sappiamo già in partenza quante volte dobbiamo ripetere un'azione: il **ciclo `for`**.

Il ciclo `for` racchiude tutti e tre questi passaggi in una sola riga:

```c
for (int i = 1; i <= 5; i++) {
    printf("Giro numero %d completato!\n", i);
}
```

Per questa sfida, il nostro guerriero Kevin deve affrontare un percorso a ostacoli per guadagnare **Punti Esperienza (XP)**. 
Ogni ostacolo superato conferisce un certo quantitativo fisso di XP, e il programma dovrà tenere traccia del totale che cresce a ogni giro (usando una variabile "accumulatore").

---

## Obiettivi

Scrivi un programma in C che:

1. Chieda all'utente quanti ostacoli Kevin deve superare durante la sessione di allenamento (salvando il valore con `scanf`).
2. Definisca il guadagno per ciascun ostacolo: ogni ostacolo superato vale **15 XP**.
3. Utilizzi un **ciclo `for`** con un contatore `i` che va da `1` fino al numero di ostacoli inserito.
4. All'interno del ciclo:
   - Aggiunga 15 XP a una variabile `xp_totali` (ricordati di inizializzarla a `0` prima del ciclo!).
   - Riferisca l'avanzamento stampando a schermo il numero dell'ostacolo corrente e gli XP accumulati fino a quel momento (es: `Ostacolo 1 superato! XP attuali: 15`).
5. Al termine del ciclo, stampi un messaggio finale di congratulazioni mostrando il totale complessivo di XP guadagnati.

**Esempio di esecuzione attesa:**
```text
Quanti ostacoli deve superare Kevin? 3

Ostacolo 1 superato! XP attuali: 15
Ostacolo 2 superato! XP attuali: 30
Ostacolo 3 superato! XP attuali: 45

Allenamento terminato! Kevin ha guadagnato un totale di 45 XP!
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

*(Scrivi qui eventuali dubbi o domande che ti sono venuti durante la stesura del codice)*