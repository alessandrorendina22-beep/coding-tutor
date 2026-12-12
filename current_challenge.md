# Sfida del Giorno

### L'allenamento intensivo di Kevin: Alla scoperta del ciclo `for`

Ciao! Nell'ultimo esercizio hai padroneggiato il ciclo `while`: hai creato un contatore, impostato una condizione e ricordato di incrementarlo per evitare cicli infiniti. Ottimo lavoro!

Nel linguaggio C, quando sappiamo a priori **quante volte** dobbiamo ripetere un'azione (ad esempio da 1 a 10, o $N$ volte indicate dall'utente), i programmatori preferiscono quasi sempre usare un altro costrutto: il **ciclo `for`**.

Il ciclo `for` concentra in una sola riga le tre fasi fondamentali del conteggio:
```c
for (inizializzazione; condizione; incremento) {
    // istruzioni da ripetere
}
```

Ad esempio:
```c
for (int i = 1; i <= 5; i++) {
    printf("Giro numero %d\n", i);
}
```
Nota come `int i = 1` (partenza), `i <= 5` (controllo) e `i++` (passo) si trovino tutti ordinati dentro le parentesi tonde!

---

### La Missione

Il Maestro d'Armi ha preparato una serie di sagome/bersagli numerati per Kevin. 
Ogni bersaglio abbattuto assegna un punteggio pari al suo numero:
* Abbattendo il bersaglio 1 si ottiene **1 punto**;
* Abbattendo il bersaglio 2 si ottengono **2 punti**;
* Abbattendo il bersaglio 3 si ottengono **3 punti**, e così via!

Vogliamo creare un programma che chieda all'utente quanti bersagli Kevin deve colpire, simuli i colpi tramite un ciclo `for` e calcoli il **punteggio totale** accumulato.

---

## Obiettivi

1. **Input:** Chiedi all'utente quanti bersagli Kevin deve affrontare (salva il valore in una variabile `int bersagli_totali`).
2. **L'accumulatore:** Crea una variabile `int punti_totali = 0;` prima del ciclo. Ti servirà per sommare i punti bersaglio dopo bersaglio (`punti_totali = punti_totali + i;` oppure `punti_totali += i;`).
3. **Il ciclo `for`:** Costruisci un ciclo `for` con una variabile contatore `i` che parta da `1` e arrivi fino a `bersagli_totali`.
4. **All'interno del ciclo:**
   - Ad ogni iterazione, aggiungi il valore di `i` a `punti_totali`.
   - Stampa una riga del tipo: `Bersaglio X colpito! (+X punti)`.
5. **Riepilogo finale:** Terminato il ciclo, stampa:
   - Il totale di punti esperienza accumulati da Kevin.
   - Una frase conclusiva con un motto tra virgolette (usando `\"`), ad esempio: `Kevin esclama: "Ottimo allenamento!"`.

---

### Template di partenza

```c
#include <stdio.h>

int main() {
    int bersagli_totali;
    int punti_totali = 0;

    // 1. Chiedi all'utente quanti bersagli affrontare
    

    // 2. Ciclo for per colpire i bersagli da 1 a bersagli_totali
    

    // 3. Stampa finale del punteggio totale e frase con virgolette
    

    return 0;
}
```

---

## La mia soluzione e i miei dubbi
*(Incolla qui il tuo codice e scrivi qualsiasi dubbio o domanda ti sia venuta durante lo svolgimento!)*