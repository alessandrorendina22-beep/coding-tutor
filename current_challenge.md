# Sfida del Giorno

### La Scalata della Torre dei Mostri: Alla scoperta del ciclo `for`!

Ciao! Nella scorsa lezione hai dominato il ciclo `while`. Come hai visto, un ciclo con contatore ha sempre tre ingredienti fondamentali:
1. **Inizializzazione:** creare e impostare la variabile di partenza (es. `int colpo = 1;`).
2. **Condizione:** verificare se continuare o fermarsi (es. `colpo <= totale;`).
3. **Incremento:** aggiornare il contatore a ogni giro (es. `colpo++;`).

Nel linguaggio C esiste un costrutto compatto ed elegante pensato appositamente per i cicli con contatore: il ciclo **`for`**. 
Il `for` racchiude tutti e tre gli elementi in una sola riga tra parentesi tonde:

```c
for (int i = 1; i <= 5; i++) {
    printf("Giro numero %d\n", i);
}
```
*(Nota come qui la variabile contatore si chiami tradizionalmente `i`, proprio come avevamo accennato nella scorsa revisione!)*

Per mettere alla prova questo nuovo strumento, oggi aiuteremo Kevin a esplorare una **Torre piena di bottini**!

---

## Obiettivi

Scrivi un programma in C che simuli la scalata di una torre da parte del nostro guerriero Kevin:

1. **Richiesta del numero di piani:**
   Chiedi all'utente quanti piani della torre Kevin deve esplorare (un numero intero salvato con `scanf`).

2. **Inizializzazione del bottino:**
   Crea una variabile intera (un **accumulatore**), ad esempio `monete_totali`, inizializzata a `0`.

3. **Il ciclo `for`:**
   Usa un ciclo `for` con una variabile contatore `i` che parte dal piano `1` e arriva fino al numero di piani inserito dall'utente (`i <= piani`).
   A ogni piano (iterazione del ciclo):
   * Aggiungi **15 monete** d'oro al totale del bottino (`monete_totali = monete_totali + 15;` oppure l'abbreviazione `monete_totali += 15;`).
   * Stampa un messaggio che indica il piano corrente e le monete accumulate fino a quel momento (es: `Piano 1 completato! Bottino attuale: 15 monete`).

4. **Riepilogo finale:**
   Terminato il ciclo, fuori dalle parentesi graffe, stampa un messaggio conclusivo tra virgolette (`\"`) con il totale complessivo delle monete raccolte da Kevin.

---

### Template di partenza
Come promesso, ecco una struttura di base da cui puoi partire:

```c
#include <stdio.h>

int main() {
    int piani;
    int monete_totali = 0;

    // 1. Chiedi all'utente quanti piani esplorare
    

    // 2. Ciclo for per salire i piani e accumulare il bottino
    

    // 3. Stampa finale del riepilogo
    

    return 0;
}
```

---

## La mia soluzione e i miei dubbi
```c
// Incolla qui il tuo codice


```

*(Scrivi qui se hai avuto dubbi sul funzionamento del `for` o su qualsiasi altro passaggio!)*