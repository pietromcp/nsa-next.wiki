# Gestione board e card
Le attività in carico al team sono tracciate sotto forma di *card*/*issue* e visualizzate, in sede di *standup meeting* e di "sincronizzazione" con il cliente, utilizzando opportune *board* che permettono di rendere esplicito lo stato di lavorazione di ciascuna *card*.

## Board esposte verso il cliente
Le board esposte verso il cliente sono, attualmente, due:
- *board funzionale* per il monitoraggio delle macro-attività richieste al team: [qui](https://github.com/CodicePlastico/backlog-nsa/projects/2)
- *board* delle richieste di assistenza/help desk: [qui](https://github.com/CodicePlastico/help-desk/projects/1). Si rimanda a [Gestione assistenze](Gestione_assistenze) per una trattazione completa del tema

Le *card* della *board funzionale* vengono marcate con una serie di *label* pensate per permettere al cliente attività di monitoraggio e filtro. In particolare, a ciascuna card viene generalmente associata
- una *label* relativa alla persona di NSA che funge da referente per l'attività in questione (*label* con prefisso ***RefTech:***)
- una *label* relativa al progetto entro il quale ricade l'attività, così come definito dal cliente (*label* con prefisso ***Proj:***)
- una *label* relativa alla *business unit* del cliente che ha richiesto l'attività (*label* con prefisso ***BU:***)

Alle attività di manutenzione ordinaria, marcate con label ***Proj: Maintenance***, è altresì associata una *label* che indica lo *sprint* bisettimanale per il quale l'attività viene pianificata (label *SPRINT `n`*).

## Board funzionale: definizione colonne
La *board* *funzionale* organizza le *card* assegnando a ciascuna uno *stato di lavorazione*, rappresentato da una colonna della *board*. Le colonne utilizzate sono

- **Backlog**: richieste per le quali è stata data una formulazione generica ma dev'essere ancora attivata la fase di approfondimento funzionale sul requisito
- **Analisi**: richieste per le quali è in corso un'attività di analisi funzionale che porterà a definire in modo completo e formalizzato il requisito
- **Da pianificare**: richieste per le quali l'analisi funzionale è completa ma per cui il cliente non ha ancora dato l'ok all'attivazione degli sviluppi
- **Pianificato**: richieste che possono essere prese in carico perché il cliente ne ha richiesto/approvato l'attivazione
- **In corso**: le modifiche necessarie a soddisfare il requisito funzionale sono in corso
- **Completato**: le modifiche sono state completate; si attende avalo del cliente al rilascio in ambiente di test
- **Test**: le modifiche sono state rilasciate in ambiente di test e sono al vaglio del cliente
- **Approvato**: le modifiche, approvate dal cliente, sono state rilasciate in ambiente di produzione

La label **Waiting-nsa** è utilizzata per marcare le *card* per le quali il team di CodicePlastico è in attesa di informazioni o verifiche da parte di NSA e che al momento sono dunque ferme, in attesa di tali riscontri.

Le *card* in stato **Approvato** possono essere chiuse (ad opera del team di CodicePlastico) ed archiviate; archiviare le *card* chiuse in sede di *standup meeting* è una buona pratica che permette di allineare il team sulla conclusione delle attività.

## Board di help desk: definizione colonne
La *board* di *help-desk* organizza le *card* assegnando a ciascuna uno *stato di lavorazione*, rappresentato da una colonna della *board*. Le colonne utilizzate sono

- **Backlog**: richieste di assistenza inserire dal cliente e non ancora prese in carico
- **In corso**: richieste di assistenza prese in carico dal team di CodicePlastico (la persona o le persone che prendono in carico la richiesta compaiono come assegnatari della *card*)
- **Test**: quanto necessario per la chiusura della richiesta è stato posto in essere; si attende conferma del cliente circa l'efficacia e la bontà della soluzione
- **Approvato**: il cliente ha confermato la chiusura della segnalazione

I passaggi da una colonna all'altra avvengono ad opera del team di CodicePlastico; il cliente chiude le *card* mediante l'apposita funzionalità di GitHub per segnalare che la richiesta è stata evasa in modo soddisfacente.

Le *card* chiuse e collocate nella colonna **Approvato** possono essere archiviate. Qualora si ritenga necessario fare riferimento alle *card* successivamente alla loro chiusura, ad esempio per presentare nel corso dello *standup meeting* l'intervento fatto, l'archiviazione può avvenire successivamente al passaggio in stato **Approvato**.

È infine possibile utilizzare *label* con prefisso ***APP:*** per associare una o più *card* all'applicazione o alle applicazioni su cui la richiesta comporta di intervenire.

La label **Waiting-nsa** è utilizzata per marcare le *card* per le quali il team di CodicePlastico è in attesa di informazioni o verifiche da parte di NSA e che al momento sono dunque ferme, in attesa di tali riscontri.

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