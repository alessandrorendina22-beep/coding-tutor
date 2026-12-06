# Sfida del Giorno

### La Sala dei Trofei: Il Ciclo `for` e l'Accumulatore

Ciao Kevin! Nel capitolo precedente hai domato il ciclo `while` alla perfezione per gestire i fendenti del tuo guerriero. 

Spesso, però, quando sappiamo **a priori** quante volte dobbiamo ripetere un'azione (ad esempio "ripeti per $N$ volte"), i programmatori C preferiscono uno strumento più compatto ed elegante: il **ciclo `for`**.

Nel `while` dovevi scrivere il contatore su tre righe separate:
1. Dichiarazione e partenza: `int colpo = 1;` (prima del ciclo)
2. Controllo: `while (colpo <= totale)`
3. Incremento: `colpo++;` (dentro al ciclo)

Con il ciclo `for` raccogliamo tutto in un'unica riga tra parentesi tonde:
```c
for (int i = 1; i <= totale; i++) {
    // Codice da ripetere
}
```

Oggi facciamo un salto di livello: non ci limiteremo a contare, ma useremo una variabile per **sommare progressivamente** un valore ad ogni giro. Questo schema logico si chiama **accumulatore**.

---

### La Missione
Kevin ha completato diverse missioni e deve registrare le monete d'oro ottenute dai forzieri di un sotterraneo.

Chiedi all'eroe **quanti forzieri ha aperto**. Poi, tramite un ciclo `for`, chiedi quante monete conteneva ciascun forziere e calcola il **bottino totale**.

---

## Obiettivi

1. **Input iniziale:** Chiedi all'utente quanti forzieri ha trovato (un numero intero, salvato ad esempio in `numero_forzieri`).
2. **Il ciclo `for`:** Fai partire un ciclo che si ripete tante volte quanti sono i forzieri trovati (da `1` a `numero_forzieri`).
3. **Lettura e Accumulazione nel ciclo:** 
   - A ogni giro, stampa un messaggio del tipo: `Monete trovate nel forziere 1: ` (aggiornando il numero del forziere).
   - Leggi il valore inserito dall'utente (puoi usare un intero `int`).
   - Aggiungi quel valore a una variabile `totale_monete` (inizializzata a `0` prima del ciclo!).
4. **Resoconto finale:** All'uscita dal ciclo, stampa un messaggio epico con il totale delle monete raccolte!

#### Esempio di esecuzione:
```text
=== BOTTINO DEL SOTTERRANEO ===
Quanti forzieri hai aperto? 3

Monete nel forziere 1: 15
Monete nel forziere 2: 30
Monete nel forziere 3: 5

Bottino totale raccolto: 50 monete d'oro!
```

---

## La mia soluzione e i miei dubbi

```c
// Inserisci qui il tuo codice C


```

*(Scrivi pure qui sotto eventuali domande, dubbi o ragionamenti che hai fatto durante la scrittura del codice!)*