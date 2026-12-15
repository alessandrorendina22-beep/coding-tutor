# Sfida del Giorno: Il Ciclo `for` e l'Accumulatore di Esperienza

Ciao! Nello scorso esercizio hai padroneggiato il ciclo `while`. Hai visto che per farlo funzionare servono tre elementi fondamentali:
1. **Inizializzare** una variabile contatore prima del ciclo (`int colpo = 1;`).
2. Una **condizione** di continuazione (`colpo <= n`).
3. L'**aggiornamento/incremento** del contatore dentro il ciclo (`colpo++;`).

In C esiste un ciclo pensato appositamente per rendere tutto questo più compatto e pulito quando sappiamo già quante volte vogliamo ripetere un'azione: il **ciclo `for`**!

La sintassi racchiude tutto tra le parentesi tonde:
```c
for (int i = 1; i <= n; i++) {
    // Istruzioni da ripetere
}
```

Oggi metteremo alla prova questo costrutto introducendo anche un concetto fondamentale della programmazione: la **variabile accumulatore** (una variabile che parte da `0` e a ogni giro somma qualcosa al suo valore precedente, ad esempio: `totale_xp = totale_xp + xp_guadagnati;`).

---

### La Missione di Kevin
Kevin ha deciso di affrontare una sessione di allenamento intensivo divisa in vari round. Alla fine di ogni round guadagnerà dei Punti Esperienza (XP). Il nostro obiettivo è calcolare quanta esperienza totale accumula!

## Obiettivi

Scrivi un programma in C che:
1. Chieda all'utente quanti **round di allenamento** vuole svolgere Kevin (es. `5`).
2. Chieda all'utente quanti **XP per round** ottiene (es. `20`).
3. Crei una variabile per l'accumulatore (es. `int xp_totali = 0;`) prima del ciclo.
4. Usi un **ciclo `for`** con un contatore `i` che va da `1` fino al numero di round scelto dall'utente:
   - A ogni giro del ciclo, aggiunga gli XP del round all'accumulatore.
   - A ogni giro, stampi una riga del tipo:
     `"Round 1 completato! Esperienza attuale: 20 XP"`
     `"Round 2 completato! Esperienza attuale: 40 XP"`
     *(e così via...)*
5. Al termine del ciclo, stampi un messaggio finale di riepilogo con l'esperienza totale accumulata e una frase di congratulazioni tra virgolette (usando `\"`).

---

### Template di partenza

Ecco la struttura pronta per scrivere il tuo codice:

```c
#include <stdio.h>

int main() {
    // 1. Dichiarazione delle variabili
    
    // 2. Richiesta input all'utente (round e XP per round)
    
    // 3. Ciclo for con calcolo dell'accumulatore e stampe intermedie
    
    // 4. Stampa finale di riepilogo
    
    return 0;
}
```

---

## La mia soluzione e i miei dubbi
*(Incolla qui sotto il tuo codice e scrivi pure qualsiasi domanda o curiosità ti sia venuta durante lo svolgimento!)*

```c

```