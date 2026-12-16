# Sfida del Giorno

### La Scalata della Torre: Il ciclo `for` e gli accumulatori

Ciao! Nel corso dell'ultima sfida hai dominato il ciclo `while`. Ora è il momento di fare la conoscenza con il ciclo più usato in assoluto in C e C++: il **ciclo `for`**.

Mentre il ciclo `while` è perfetto quando non sappiamo esattamente quante volte ripeteremo un'azione, il ciclo `for` è l'arma definitiva quando **sappiamo a priori quante volte vogliamo ripetere un blocco di codice** (o quando vogliamo scorrere una serie di elementi).

La sua magia sta nel fatto che racchiude in una sola riga le tre cose che nel `while` dovevi scrivere separate:
```c
for (inizializzazione; condizione; incremento) {
    // codice da ripetere
}
```

Ad esempio:
```c
for (int i = 1; i <= 5; i++) {
    printf("Passo numero %d\n", i);
}
```
* `int i = 1;` prepara il contatore (eseguito solo una volta all'inizio).
* `i <= 5;` controlla se continuare (prima di ogni giro).
* `i++` fa scattare il contatore in avanti alla fine di ogni giro.

---

### Lo Scenario: La Torre dei Mostri
Kevin ha deciso di affrontare la **Torre dei Mostri** per fare scorta di Punti Esperienza (XP).  
Ogni piano della torre superato garantisce a Kevin **15 XP**. Il tuo compito è accompagnarlo nella scalata e tenere il conto totale dei punti guadagnati tramite una variabile **accumulatore** (una variabile che parte da 0 e somma i punti guadagnati piano dopo piano).

---

## Obiettivi

Scrivi un programma in C che:
1. Chieda all'utente quanti piani della torre Kevin intende scalare (memorizza il valore in una variabile intera, es. `piani_totali`).
2. Utilizzi un **ciclo `for`** con un contatore (ad esempio `i` o `piano`) che parte da `1` e arriva fino al numero di piani scelto.
3. All'interno del ciclo:
   * Stampare a schermo il piano corrente (es. `printf("Piano %d completato! (+15 XP)\n", piano);`).
   * Aggiungere i 15 XP a una variabile `totale_xp` (suggerimento: puoi usare `totale_xp = totale_xp + 15;` oppure l'abbreviazione `totale_xp += 15;`).
4. Al termine del ciclo (fuori dalle parentesi graffe), stampare un messaggio finale con il riepilogo dei piani scalati e i punti esperienza totali accumulati da Kevin.

*Esempio di output atteso se l'utente inserisce 3:*
```text
Quanti piani vuoi scalare oggi, Kevin? 3

Piano 1 completato! (+15 XP)
Piano 2 completato! (+15 XP)
Piano 3 completato! (+15 XP)

Ottimo allenamento! Hai completato 3 piani e guadagnato 45 XP totali!
```

---

## La mia soluzione e i miei dubbi

*(Ecco il template di partenza pronto per te: scrivi qui sotto il tuo codice e annota eventuali dubbi o domande che ti sono venuti durante la scrittura!)*

```c
#include <stdio.h>

int main() {
    // 1. Dichiara le variabili (es. piani_totali, totale_xp inizializzata a 0)
    
    // 2. Chiedi l'input all'utente con scanf
    
    // 3. Esegui il ciclo for
    
    // 4. Stampa il riepilogo finale fuori dal ciclo
    
    return 0;
}
```

**I miei dubbi:**
- *(Scrivi qui eventuali domande o riflessioni)*