# Sfida del Giorno: Il Gran Torneo e il Ciclo `for`

Ciao Kevin! Negli scorsi esercizi hai dominato alla perfezione il ciclo `while`. Oggi facciamo un passo fondamentale in avanti esplorando il suo "fratello maggiore", lo strumento preferito dai programmatori quando si conosce già in anticipo quante volte deve ripetersi un'azione: il **ciclo `for`**.

---

### Teoria Rapida: Il ciclo `for`

Nel ciclo `while` dovevi fare tre cose separate:
1. Creare e inizializzare il contatore prima del ciclo (`int colpo = 1;`).
2. Scrivere la condizione tra parentesi (`colpo <= n`).
3. Ricordarti di incrementarlo dentro il corpo (`colpo++;`).

Il ciclo `for` unisce tutte queste operazioni in **un'unica riga compatta**:

```c
for (int i = 1; i <= n; i++) {
    // Istruzioni ripetute n volte
}
```

La struttura tra le parentesi tonde si divide in tre parti separate da un punto e virgola (`;`):
1. **Inizializzazione (`int i = 1;`):** viene eseguita una sola volta, all'inizio.
2. **Condizione (`i <= n;`):** viene controllata prima di ogni giro; se è vera, il blocco viene eseguito.
3. **Incremento (`i++`):** viene eseguito automaticamente alla fine di ogni giro.

---

### La Sfida: Il Torneo dei Guerrieri

Kevin ha deciso di partecipare al Gran Torneo del Regno! Il torneo è composto da un numero preciso di round scelti dal giocatore. Per ogni round completato, Kevin guadagna dei **Punti Esperienza (XP)**.

Il tuo compito è scrivere un programma che calcoli il punteggio totale accumulato durante l'intero torneo usando una variabile "accumulatore" (una somma progressiva).

---

## Obiettivi

1. Chiedi all'utente quanti round del torneo Kevin vuole disputare (es. 3, 5, ecc.) e salva il valore con `scanf`.
2. Dichiara una variabile per accumulare il totale degli XP (es. `int xp_totali = 0;`).  
   *(Ricorda: è fondamentale inizializzarla a `0`, altrimenti conterrà numeri casuali già presenti in memoria!)*
3. Usa un **ciclo `for`** con un contatore `i` che parta da 1 e arrivi al numero di round inserito dall'utente.
4. All'interno del ciclo:
   - Stampa il numero del round attuale (es. `--- Round 1 ---`).
   - Chiedi all'utente quanti XP ha guadagnato Kevin in questo round e leggili con `scanf`.
   - Aggiungi questi XP al totale (`xp_totali = xp_totali + xp_round;`).
5. Terminato il ciclo, stampa il riepilogo finale:
   - Il totale di XP guadagnati.
   - Con un `if`, controlla se `xp_totali` è maggiore o uguale a 100: se sì, stampa un messaggio di congratulazioni (es. `"Complimenti! Sei salito di livello!"`), altrimenti stampa `"Ottimo sforzo, continua ad allenarti!"`.

---

### Template di partenza

```c
#include <stdio.h>

int main() {
    int round_totali;
    int xp_totali = 0;

    // 1. Chiedi quanti round disputare
    
    // 2. Ciclo for per ogni round
    
    // 3. Stampa finale e controllo di livello con if/else

    return 0;
}
```

---

## La mia soluzione e i miei dubbi
*(Incolla qui il tuo codice e scrivi pure se hai domande o perplessità!)*