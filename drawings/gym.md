# Forza Club: prenotare un corso

Forza Club è una palestra inventata con una sala e dodici bici. I soci prenotano un corso di spinning dal telefono. Un corso ha dodici posti. Questo disegno l'ha fatto l'ultima persona che curava il sito della palestra, e che se n'è andata.

## Il tocco

Un socio tocca **Prenota** sul corso di giovedì alle 18:30.

## Il disegno

```
[Sala: la pagina di prenotazione, sul telefono del socio]
     │  1. "mostrami i corsi di questa settimana"
     ▼
[Cucina: il server della palestra]  →  legge l'orario  →  [Dispensa: il database della palestra]
     │
     ▼  i corsi della settimana, con i posti rimasti
[Sala]
     │  2. la pagina controlla che ci sia un posto (meno di dodici prenotati)
     │  3. "aggiungi questa prenotazione"
     ▼
[Dispensa: il database della palestra]
```

## Le parti

| Parte | Cosa fa | Dove gira |
| --- | --- | --- |
| Sala | Mostra la settimana, conta i posti rimasti, manda la prenotazione | Il telefono del socio |
| Cucina | Legge l'orario per la pagina | Il server della palestra, preso in affitto online |
| Dispensa | Tiene corsi, soci e prenotazioni | Un database preso in affitto online |
| Fornitori | Nessuno | |

## La comanda del tocco (freccia 3)

1. Dove va: il database della palestra, la tabella delle prenotazioni.
2. Cosa voglio: aggiungere una riga.
3. I dettagli: giovedì 18:30, socio 2041.
4. Chi sono: la password del database, `forza-db-7731`, tenuta nella pagina di prenotazione.
5. Cosa voglio in cambio: "aggiunta".

## La comanda della settimana (freccia 1)

1. Dove va: il server della palestra, "i corsi di questa settimana".
2. Cosa voglio: l'orario.
3. I dettagli: questa settimana.
4. Chi sono: niente. L'orario è uguale per tutti, ed è sul cartello all'ingresso.
5. Cosa voglio in cambio: ogni corso, con i posti rimasti.

## Che cosa è inventato

La palestra, i suoi corsi, il socio 2041 e la password. Niente di questo è vero.
