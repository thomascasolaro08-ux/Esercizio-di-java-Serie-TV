Il programma permette all’utente di creare e gestire una lista di serie TV tramite un menu testuale interattivo. Le serie vengono memorizzate in un ArrayList di oggetti SerieTv.

Struttura del programma

1. Classe SerieTv
Rappresenta una singola serie TV e contiene:

  titolo

  genere

  anno di uscita

  numero di stagioni

  nazione

Include:

  costruttori (vuoto e con parametri)

  getter e setter

  toString() per la stampa

  equals() per confrontare due serie

2. Classe ExSerieTV (main)
È il cuore dell’applicazione e:

legge input da tastiera

mostra un menu a scelta

gestisce un ciclo do-while finché l’utente non sceglie di uscire

Il menu permette operazioni del tipo:

  aggiungere una nuova serie TV

  visualizzare tutte le serie presenti

  cercare una serie

  rimuovere una serie

  caricare una lista di esempio (Stranger Things, Breaking Bad, ecc.)

  uscire dal programma

Se l’utente inserisce una scelta non valida, il programma lo segnala.
