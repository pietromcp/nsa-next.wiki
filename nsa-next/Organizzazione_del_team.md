# Organizzazione interna del team NSA
L'organizzazione del team NSA ruota attorno alla definizione di alcuni *ruoli organizzativi* e delle responsabilità ad essi assegnati in relazione alle diverse attività di loro competenza.
Rendere esplicite le responsabilità organizzative e le relative associazioni con i diversi ruoli che si sono individuati significa rispondere alla domanda "Chi fa cosa?"; questo ha un un duplice scopo:
- comunicare in modo chiaro ed ufficiale ruoli e responsabilità, migliorando la consapevolezza del team in proposito ed eliminando situazioni di ambiguità dovute ad insufficiente comunicazione
- rendere più agevole il futuro *on-boarding* nel team di nuovi elementi, che potranno fare riferimento a questo documento per essere rapidamente informati sull'organizzazione interna del team

## Figure
Vengono individuati i seguenti *ruoli organizzativi*:
- **PM esterno**: si occupa di tutte le attività che comportano un'interazione, sincrona o asincrona, con il cliente
- **PM interno**: si occupa di tutte le attività che riguardano la gestione, organizzativa e non, del team e delle persone che lo compongono
- **Technical leader**: si occupa di coordinare le scelte tecniche ed architetturali del team
- **Analista funzionale**: si occupa di presidiare le competenze funzionali (di business) e tecnico-funzionali relative all'ecosistema del cliente, garantendone la coerenza nel tempo
- **Sviluppatore**: si occupa delle attività tecniche richieste per lo sviluppo e la manutenzione dei software ril;asciati al cliente
- **Consulente cloud/Azure**: si occupa di dare supporto al cliente in caso di richieste *spot* di consulenza im ambito *cloud*, ed in particolare per quanto riguarda la piattaforma Azure

## Ruoli e responsabilità: matrice RACI
### Definizioni
Al fine di individuare le responsabilità in capo ai ruoli sopra descritti in relazione alle attività ad essi associate si utilizza una *responsibility assignment matrix* nota come *[RACI matrix](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix)* e basata su quattro reponsabilità, le cui iniziali danno il nome allo strumento.
In relazione a ciascuna attività in carico al team, infatti ogni *ruolo* può avere una delle seguenti *responsabilità*:
- **R** - ***Responsible***: si occupa dell'esecuzione e del completamento dell'attività. Ogni attività ha sempre almeno un ruolo con responsabilità **R**
- **A** - ***Accountable***: il ruolo che ha la responsabilità del risultato dell'attività. Ogni attività deve avere **esattamente** un ruolo con responsabilità **A**
- **C** - ***Consulted***: aiuta il ***Responsible*** e collabora con esso mediante scambio bi-direzionale di informazioni.
- **I** - ***Informed***: viene aggiornato circa l'avanzamento ed il completamento dell'attività, mediante comunicazione uni-direzionale

Quando il ruolo ***Accountable*** per una certa attività è anche ***Responsibile*** della sua esecuzione, il che è pienamente accettabile dal punto di vista dello strumento di modellazione delle responsabilità utilizzato, a tale ruolo verrà esplicitamente assegnata la sola responsabilità **A** e l'attività non avrà esplicita indicazione di ruoli con responsabilità **R**.

### Attività, ruoli e responsabilità


| Attività                                                                                                               | PM esterno | PM interno | Technical leader | Analista funzionale | Sviluppatore | Consulente cloud/Azure |
|------------------------------------------------------------------------------------------------------------------------|:----------:|:----------:|:----------------:|:-------------------:|:------------:|:----------------------:|
| Raccolta e discussione priorità                                                                                        |      A     |            |                  |          C          |              |                        |
| SAL col cliente                                                                                                        |      A     |      C     |                  |                     |              |                        |
| Raccolta stime di massima per pianificazione attività di lungo periodo                                                 |      A     |      C     |                  |                     |              |                        |
| Pianificazione attività di maintenance                                                                                 |      A     |      R     |                  |          C          |       C      |                        |
| Pianificazione attività progettuali                                                                                    |      A     |      R     |                  |          C          |       C      |                        |
| Analisi funzionali per attività di maintenance                                                                         |            |            |                  |          A          |              |                        |
| Analisi funzionali per attività progettuali                                                                            |            |            |                  |          A          |              |                        |
| Attività di consulenza per coordinamento funzionale con altri fornitori                                                |            |            |                  |          A          |              |                        |
| Attività di supporto al cliente nell'analisi dei flussi operativi                                                      |            |            |                  |          A          |              |                        |
| Risoluzione di controversie in fase di *code review*                                                                   |            |            |         A        |                     |       C      |                        |
| Organizzazione momenti di formazione e crescita tecnica del team                                                       |            |      C     |         A        |                     |       C      |                        |
| Coordinamento di valutazione e scelta di nuove librerie/stack tecnologici/strumenti tecnici/metodologie in uso al team |            |      C     |         A        |                     |       C      |                        |
| Pianificazione di dettaglio delle attività del team                                                                    |            |      A     |         C        |                     |       C      |                        |
| Check e monitoraggio avanzamento attività                                                                              |      I     |      A     |                  |                     |       C      |                        |
| Raccolta e facilitazione stime di dettaglio per le attività da pianificare                                             |            |      A     |         C        |          C          |       C      |            C           |
| Gestione "umore" del team e dei singoli componenti. Risoluzione di eventuali problemi relazionali interni al team      |            |      A     |                  |                     |       C      |                        |
| Redazione piani ferie                                                                                                  |            |      A     |                  |                     |       C      |                        |
| Promozione e facilitazione "momenti di team" (standup meeting, sprint review, retrospettive di team, ...)              |            |      A     |         C        |          C          |       C      |            C           |
| Sviluppo, configurazione e rilascio delle soluzioni software implementate                                              |      I     |      A     |                  |                     |       R      |                        |
| Consulenza cloud/Azure presso il cliente e sua integrazione tecnica e funzionale con le normali attività del team      |      I     |            |         C        |                     |              |            A           |


## Figure e persone
Nell'organizzazione individuata al momento le figure sopra descritte sono ricoperte dalle seguenti persone:
- **PM esterno**: Maddalena, Alessando Melchiori
- **PM interno**: Maddalena, Pietro
- **Technical leader**: Pietro
- **Analista funzionale**: Maddalena, Alessandro Maffi, Pietro, Andrea, Mariachiara; per ovvi motivi di conoscenza e momoria storica, in caso di controversie l'ultima parola spetta a Maddalena
- **Sviluppatore**: tutti i membri del team (anche quelli già citati), ad eccezione (al momento) dei membri del team UX
- **Consulente cloud/Azure**: Alessandro Melchiori
