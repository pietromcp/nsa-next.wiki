# Gestione board e card
Le attività in carico al team sono tracciate sotto forma di *card*/*issue* e visualizzate, in sede di *standup meeting* e di "sincronizzazione" con il cliente, utilizzando opportune *board* che permettono di rendere esplicito lo stato di lavorazione di ciascuna *card*.

## Board esposte verso il cliente
Le board esposte verso il cliente sono, attualmente, due:
- *board funzionale* per il monitoraggio delle macro-attività richieste al team: [qui](https://github.com/CodicePlastico/backlog-nsa/projects/2)
- *board* delle richieste di assistenza/help desk: [qui](https://github.com/CodicePlastico/help-desk/projects/1). Si rimanda a [Gestione assistenze](#Gestione assistenze) per una trattazione completa del tema

Le *card* della *board funzionale* vengono marcate con una serie di *label* pensate per permettere al cliente attività di monitoraggio e filtro. In particolare, a ciascuna card viene generalmente associata
- una *label* relativa alla persona di NSA che funge da referente per l'attività in questione (*label* con prefisso ***RefTech:***)
- una *label* relativa al progetto entro il quale ricade l'attività, così come definito dal cliente (*label* con prefisso ***Proj:***)
- una *label* relativa alla *business unit* del cliente che ha richiesto l'attività (*label* con prefisso ***BU:***)

Alle attività di manutenzione ordinaria, marcate con label ***Proj: Maintenance***, è altresì associata una *label* che indica lo *sprint* bisettimanale per il quale l'attività viene pianificata (label con *SPRINT `n`*).

È infine possibile utilizzare *label* con prefisso ***APP:*** per associare una o più *card* all'applicazione o alle applicazioni su cui la richiesta comporta di intervenire.

## Board ad utilizzo interno del team
A ciascuna macro-attività definita nella *board funzionale* di cui sopra si associano generalmente una o più attività tecniche, ciascuna delle quali viene tracciata nel *repository* dell'applicazione sulla quale è necessario intervenire.
Le attività tecniche sono referenziate nelle *card* della *board funzionale*, nella sezione denominata *Linked Issues*.

È inoltre presente una *board* di attività tecniche non riferibili a richieste del cliente ma che il *team* ritiene necessario tracciare per future pianificazioni: tale *board* è disponibile [qui](https://github.com/CodicePlastico/tech/projects/1) e le sue *card*, come quelle della *board funzionale*, contengono generalmente link ad una o più attività tecniche tracciate nei *repository* delle singole applicazioni.

# Rituali
## Standup meeting
Il team si incontra ogni giorno alle 09.15 per uno *[standup meeting](https://en.wikipedia.org/wiki/Stand-up_meeting)* remoto ([link](https://meet.google.com/txy-wrjt-sev) a Google Meet) nel corso del quale ciascuno è invitato a parlare di
- attività svolte il giorno precedente
- attività da svolgere nella giornata corrente
- eventuali criticità/blocchi incontrati e da risolvere

Quale "traccia" per lo svolgimento dello *standup meeting* si utilizza, al momento, la board funzionale esposta verso il cliente.