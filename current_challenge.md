# Sfida del Giorno: L'allenamento intensivo e il Ciclo `for`

Ciao! Hai dominato il ciclo `while` senza alcuna esitazione. Oggi facciamo un passo avanti e scopriamo il ciclo più amato e utilizzato dai programmatori C quando si conosce a priori quante volte ripetere un'azione: il **ciclo `for`**.

---

### La Teoria in Breve: Il Ciclo `for`

Nel ciclo `while` hai dovuto fare tre cose in punti diversi del codice:
1. Creare e inizializzare il contatore prima del ciclo (`int colpo = 1;`).
2. Scrivere la condizione dentro le parentesi (`colpo <= n`).
3. Incrementare a mano il contatore in fondo al blocco (`colpo++;`).

Il ciclo `for` fa esattamente la stessa cosa, ma racchiude tutto in **un'unica riga elegante e compatta**:

```c
for (inizializzazione; condizione; incremento) {
    // Codice da ripetere
}
```

Ad esempio, per contare da 1 a 5:
```c
for (int i = 1; i <= 5; i++) {
    printf("Giro numero %d\n", i);
}
```

---

### La Sfida: Sessione di Addestramento e Punti Esperienza (XP)

Kevin ha deciso di allenarsi duramente nell'arena per salire di livello. Ogni sessione è composta da un certo numero di **round**. 
In ogni round Kevin guadagna **15 Punti Esperienza (XP)**!

Vogliamo creare un programma che calcoli l'esperienza totale accumulata da Kevin durante l'addestramento.

---

## Obiettivi

1. **Richiesta dati:** Chiedi all'utente quanti round di allenamento vuole svolgere Kevin (es. `Quanti round vuoi affrontare? `) e salva il valore con `scanf`.
2. **Il ciclo `for`:** Usa un ciclo `for` per far scorrere i round partendo da `1` fino al numero massimo scelto dall'utente.
3. **Stampa round per round:** All'interno del ciclo, stampa per ogni round una riga che mostri il round corrente (es. `Round 1 completato! (+15 XP)`).
4. **Variabile accumulatore:** Prima del ciclo dichiara una variabile `int xp_totali = 0;`. Ad ogni iterazione del ciclo, aggiungi `15` a questa variabile (puoi usare `xp_totali = xp_totali + 15;` o la forma abbreviata `xp_totali += 15;`).
5. **Riepilogo finale:** Fuori dal ciclo, stampa a video il totale dei punti esperienza guadagnati e una frase di congratulazioni tra virgolette (`\"...\"`).

### Esempio di output desiderato:
```text
Quanti round vuoi affrontare? 3

--- INIZIO ALLENAMENTO ---
Round 1 completato! (+15 XP)
Round 2 completato! (+15 XP)
Round 3 completato! (+15 XP)
--------------------------
Allenamento terminato con successo!
Esperienza totale guadagnata: 45 XP
"Kevin e' pronto per la prossima missione!"
```

*(Come promesso, ecco il template di base da cui partire!)*

```c
#include <stdio.h>

int main() {
    // 1. Dichiara le variabili necessarie (round totali, xp totali)
    
    // 2. Chiedi all'utente il numero di round con scanf
    
    // 3. Esegui il ciclo for per contare i round e accumulare i punti XP
    
    // 4. Stampa il riepilogo finale e il motto tra virgolette
    
    return 0;
}
```

---

## La mia soluzione e i miei dubbi

```c
// Incolla qui il tuo codice


```

*Scrivi qui eventuali domande o dubbi che ti sono sorti durante la scrittura:*