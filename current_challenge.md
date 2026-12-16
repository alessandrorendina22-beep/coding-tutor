# Sfida del Giorno: Il Ciclo `for` e l'Addestramento di Kevin

Nel capitolo precedente hai domato il ciclo `while`. Oggi facciamo la conoscenza del suo "fratello maggiore", uno dei costrutti più usati e amati in C: il **ciclo `for`**.

Mentre il `while` è perfetto quando non sappiamo quante volte ripeteremo un'azione (o quando aspettiamo un evento specifico), il ciclo **`for`** è la scelta numero uno quando **sappiamo in anticipo quante volte vogliamo ripetere un blocco di istruzioni**.

La bellezza del `for` sta nella sua compattezza: raggruppa **partenza**, **condizione** e **passo (incremento)** tutto su un'unica riga!

```c
for (int i = 1; i <= 5; i++) {
    printf("Colpo numero %d!\n", i);
}
```

---

### La Missione: L'accumulatore di Punti Esperienza (XP)

Kevin il Guerriero ha deciso di affrontare una sessione intensiva di addestramento divisa in round. Al termine di ogni round ottiene dei **Punti Esperienza (XP)**. Vogliamo creare un programma che calcoli il punteggio totale ottenuto da Kevin alla fine dell'allenamento.

Per fare questo useremo il concetto di **accumulatore**: una variabile (es. `int xp_totali = 0;`) che parte da zero e a cui, ad ogni giro del ciclo, sommiamo i punti ottenuti nel singolo round:
```c
xp_totali = xp_totali + xp_round; // oppure: xp_totali += xp_round;
```

---

## Obiettivi

Scrivi un programma in C che:
1. Chieda all'utente quanti round di allenamento Kevin deve completare (numero intero).
2. Utilizzi un **ciclo `for`** che parta dal round 1 fino al numero totale di round scelto.
3. All'interno del ciclo:
   - Chieda all'utente quanti XP ha guadagnato Kevin in quel round (es. *"Quanti XP hai guadagnato nel round X? "*).
   - Sommi gli XP del round alla variabile che tiene traccia del totale progressivo (`xp_totali`).
4. Al termine del ciclo (fuori dalle graffe), stampi:
   - Il totale complessivo di XP guadagnati.
   - Un messaggio finale di congratulazioni racchiuso tra virgolette doppie (es. *"Ottimo lavoro, Kevin è salito di livello!"*).

---

### Template di partenza
Come promesso, ecco una base pulita pronta da copiare e completare nel tuo editor:

```c
#include <stdio.h>

int main() {
    int round_totali;
    int xp_totali = 0; // Il nostro accumulatore (deve partire da 0!)

    printf("=== ADDESTRAMENTO GUERRIERO ===\n");
    printf("Quanti round di allenamento vuoi affrontare? ");
    scanf("%d", &round_totali);

    // TODO: Scrivi qui il ciclo for che itera da 1 a round_totali
    // All'interno, chiedi gli XP del round e aggiungili a xp_totali

    // TODO: Stampa il totale finale e la frase tra virgolette doppie

    return 0;
}
```

---

## La mia soluzione e i miei dubbi