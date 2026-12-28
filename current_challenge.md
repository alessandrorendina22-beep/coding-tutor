# Sfida del Giorno: L'Allenamento Intensivo di Kevin (Alla scoperta del Ciclo `for`)

Ciao! Nella scorsa sfida hai dominato alla grande il ciclo `while`, capendo come gestire un contatore, impostare una condizione ed evitarne il blocco infinito. 

Oggi facciamo un passo avanti fondamentale: scopriamo il **ciclo `for`**.

Nel `while` abbiamo dovuto scrivere:
1. La variabile contatore prima del ciclo (`int colpo = 1;`)
2. La condizione tra parentesi (`while (colpo <= totale)`)
3. L'incremento dentro il blocco (`colpo++;`)

Il linguaggio C offre una scorciatoia potentissima e molto elegante pensata appositamente per quando **sappiamo già in partenza quante volte dobbiamo ripetere un'azione**: il ciclo `for`.

Tutte e tre queste operazioni vengono raccolte in un'unica riga:
```c
for (int i = 1; i <= n; i++) {
    // Codice da ripetere
}
```

### La missione
Il nostro guerriero Kevin deve svolgere un allenamento a round per salire di livello. A ogni round completato, Kevin guadagna **10 Punti Esperienza (XP)**.

Vogliamo creare un programma che chieda all'utente quanti round di allenamento vuole far fare a Kevin e, utilizzando un **ciclo `for`**, mostri il progresso di ogni singolo round e calcoli i punti totali accumulati!

---

## Obiettivi

1. **Input dell'utente:** Chiedi all'utente quanti round durerà l'allenamento (memorizzalo in una variabile intera, es. `round_totali`).
2. **Ciclo `for`:** Usa un ciclo `for` con un contatore `i` che parta da `1` e arrivi fino al numero di round scelto dall'utente.
3. **Calcolo e Output per ogni round:** Ad ogni iterazione, stampa a video il numero del round e l'XP guadagnato.  
   *Esempio:* `Round 1 completato! (+10 XP)`
4. **Accumulatore (Totale XP):** Mantieni una variabile (es. `xp_totali`) che parte da `0` e a ogni giro del ciclo aumenta di `10` (puoi usare `xp_totali = xp_totali + 10;` oppure la scorciatoia `xp_totali += 10;`).
5. **Riepilogo finale:** Fuori dal ciclo, stampa un messaggio conclusivo con il totale di XP accumulati da Kevin.

---

### Esempio di esecuzione nel terminale:

```text
=== ACCADEMIA DEI GUERRIERI ===
Quanti round di allenamento vuoi far fare a Kevin? 3

Inizio allenamento:
- Round 1 completato! (+10 XP)
- Round 2 completato! (+10 XP)
- Round 3 completato! (+10 XP)

Allenamento terminato con successo!
Kevin ha guadagnato un totale di 30 XP.
```

---

### Template di partenza

Come promesso, ecco il codice di base già pronto da copiare:

```c
#include <stdio.h>

int main() {
    // 1. Dichiara le tue variabili qui (es. round_totali, xp_totali...)
    
    // 2. Chiedi all'utente quanti round fare (printf e scanf)
    
    // 3. Il tuo ciclo for: for (int i = 1; ... ; ...)
    
    // 4. Stampa finale di riepilogo
    
    return 0;
}
```

---

## La mia soluzione e i miei dubbi
*(Incolla qui il tuo codice e scrivi qualsiasi domanda o passaggio su cui hai avuto dei dubbi!)*