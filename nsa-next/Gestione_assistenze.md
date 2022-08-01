# Gestione assistenze

## La *board*
La gestione delle assistenze ruota attorno all'utilizzo della *board* [Help Desk](https://github.com/CodicePlastico/help-desk/projects/1). La *board* in questione gestisce quattro possibili stati per le *card* corrispondenti alle richieste di assistenza:
- **Backlog**: corrisponde allo stato delle richieste aperte ma non ancora prese in carico
- **In corso**: corrisponde allo stato delle richieste prese in carico, su cui l'assegnatario (o gli assegnatari) sta lavorando. L'assegnatario utilizza la *label* `Waiting-nsa` per evidenziare richieste di assistenza **In corso** per le quali sono state richieste integrazioni o chiarimenti al cliente
- **Test**: corrisponde allo stato delle richieste che l'assegnatario ha completato e per le quali il team è in attesa di un feedback dal cliente circa la bontà della soluzione offerta
- **Approvato**: corrisponde allo stato delle richieste per le quali è pervenuta conferma dal cliente circa la completa chiusura delle attività richieste

Generalmente chi apre la segnalazione la chiude nel momento in cui verifica che quanto richiesto è stato fatto; in caso di dimenticanza sarà cura del team procedere alla chiusura delle _card_ per cui è presente esplicita conferma dal cliente.
Le *card* chiuse possono essere archiviate, in modo da "liberare spazio" nella *board*.

## Priorità
Al momento in cui si scrive non è presente alcuno [SLA](https://it.wikipedia.org/wiki/Service_level_agreement) relativo alla presa in carico delle richieste di assistenza. Il team può altresì prenderle in carico nell'ordine che preferisce, anche se generalmente si preferisce seguire quello di apertura.
Fanno eccezione le richieste esplicitamente marcate come prioritarie mediante l'utilizzo della *label* `PRIORITY`: richieste con priorità vanno sempre prese in carico prima di eventuali altre richieste senza priorità.

## Gestione richieste pervenute via email
Nel caso di email del cliente che richiedano interventi assimilabili ad assistenze si procede creando una *card* nella board di riferimento e trascrivendo in essa il contenuto dell'email.

**Se la richiesta proviene da persone abilitate ad accedere alla *board*** si segnala l'apertura della *card* e si fa presente che le successive comunicazioni relative alla richiesta avverrano tramite il canale standard.

**Se la richiesta proviene da persone NON abilitate ad accedere alla *board*** si segnala che è stata aperta una richiesta di assistenza ma si prosegue la comunicazione via email, avendo cura di riportare ciascun messaggio scambiato col cliente nella *card* stessa, sotto forma di commento.