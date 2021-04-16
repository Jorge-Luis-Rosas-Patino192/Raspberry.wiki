### I seguenti codici cosa fanno

## **?php **
# Fa aprire una porta seriale; legge una riga e controlla che ci sia tutto; rimuove i caratteri che non servono e infine prende la data del sistema

## **index.html**
# Si tratta del recupero dei dati dal database

## **doc**
# Indicazioni per la gestione del database; Crea il database; Crea utente e assegnazioni privilegi; Comunica che vuole usare temperature_db; Crea tabella, lo registra e infine lo fa vedere

## **arduino**
# Rileva la temperatura (LM35) in volt, fa la conversione e inizia una serie di condizioni (temperatura>20 gradi 
^oC allora accende il led Bianco altrimenti il bianco rimane spento e va avanti con il seguente codice); infine stampa sul monitor seriale i gradi rilevati in gradi ^oC