# Sfida del Giorno

### La Scalata della Torre delle Prove: Alla scoperta del ciclo `for`

Ciao! Nel corso precedente hai domato il ciclo `while` come un vero veterano. Adesso è il momento di fare la conoscenza del ciclo più usato e amato dai programmatori in C e C++: **il ciclo `for`**.

Nel ciclo `while` avevi dovuto:
1. Dichiarare e inizializzare il contatore prima del ciclo (`colpo = 1;`).
2. Scrivere la condizione tra parentesi (`while (colpo <= n)`).
3. Ricordarti di incrementarlo all'interno delle graffe (`colpo++;`).

Il ciclo `for` fa esattamente la stessa cosa, ma racchiude queste tre fasi **in un'unica riga**, rendendo il codice molto più compatto, ordinato e difficile da sbagliare:

```c
for (int i = 1; i <= n; i++) {
    // Codice ripetuto n volte
}
```

---

### Lo Scenario
Il nostro eroe Kevin ha deciso di affrontare la leggendaria **Torre delle Prove** per aumentare di livello. 
La torre è composta da diversi piani. Per ogni piano superato, Kevin affronta una sfida e ottiene dei **Punti Esperienza (XP)**. 

Il tuo compito è scrivere un programma che aiuti Kevin a tenere traccia di tutta l'esperienza accumulata durante la scalata!

Per farlo, useremo un concetto fondamentale della programmazione: la **variabile accumulatore** (una variabile che parte da 0 e a cui sommiamo man mano i nuovi punti: `totale_xp = totale_xp + xp;`).

---

## Obiettivi

1. **Richiesta del numero di piani:** Chiedi all'utente quanti piani della torre Kevin vuole scalare (un numero intero, salvato ad esempio in `piani`).
2. **Il ciclo `for`:** Usa un ciclo `for` con un contatore `i` che parta da `1` e arrivi fino al numero di `piani` inserito dall'utente.
3. **Input ad ogni iterazione:** Ad ogni piano, il programma deve:
   - Stampare il numero del piano corrente (es. `Piano 1: quanti XP ha ottenuto Kevin? `).
   - Leggere tramite `scanf` gli XP guadagnati in quel piano (un valore intero).
4. **Accumulatore:** Somma gli XP ottenuti a una variabile `totale_xp` (ricordati di inizializzarla a `0` all'inizio del programma!).
5. **Riepilogo finale:** Al termine del ciclo, stampa a video il totale complessivo degli XP guadagnati da Kevin con un messaggio celebrativo tra virgolette (`\"...\"`).

---

### Template di partenza

Ecco lo scheletro su cui lavorare:

```c
#include <stdio.h>

int main() {
    int piani;
    int totale_xp = 0; // Il nostro accumulatore: parte da 0!

    // 1. Chiedi quanti piani scalare
    printf("Quanti piani della Torre vuole affrontare Kevin? ");
    scanf("%d", &piani);

    // 2. Ciclo for per ogni piano
    // Scrivi qui il tuo ciclo for...
    
    // 3. Stampa finale del risultato
    // Mostra il totale e un messaggio di congratulazioni!

    return 0;
}
```

---

## La mia soluzione e i miei dubbi
*(Incolla qui sotto il tuo codice e scrivi qualsiasi dubbio o domanda ti sia venuta durante l'esercizio!)*

```c

```