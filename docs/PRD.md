# Household Manager - Product Requirements Document

**Versione:** 1.0 | **Data:** 7 dicembre 2026 | **Stato:** baseline di prodotto proposta, pronta per revisione e successiva definizione tecnica.

**Fonte primaria:** Household Manager - Product Vision v1.0, 7 dicembre 2026, in particolare §§3-19 e Decision Record §20. Fonte di contesto: Product Discovery Consolidata, 6 dicembre 2026. La precedente raccomandazione di un verticale esclusivo Home Operations & Life Admin è superata. Questo PRD non modifica le decisioni consolidate della Vision, rende verificabili i comportamenti richiesti e distingue prima esperienza ed evoluzioni. Nessun requisito implica una scelta di stack, licenza specifica, provider o componente già funzionante.

## 1. Problema, promessa, obiettivi

Il lavoro cognitivo domestico non coincide con eseguire un'attività. Comprende anticipare le necessità, cercare opzioni, decidere, organizzare l'esecuzione e verificare gli esiti. Una persona che deve ricordare, assegnare e inseguire ogni incombenza rimane il manager anche quando altri eseguono il lavoro materiale.

Household Manager (HM) è un assistente familiare e domestico permanente con responsabilità manageriali esplicite. Deve prevenire problemi, alleggerire il lavoro organizzativo e arricchire le esperienze, proteggendo tempo, attenzione, privacy e capacità decisionale. Il valore è poter smettere di pensare a una parte delle responsabilità, entro la copertura effettivamente dichiarata.

**Job to be done:** quando gestisco la mia casa e la vita delle persone che ne fanno parte, voglio affidare responsabilità organizzative a un sistema che le segua senza costringermi a ricordare, coordinare e verificare tutto, e che mi aiuti a cogliere opportunità senza crearne nuovi obblighi.

Obiettivi: prodotto consumer open source realmente utilizzabile; stato persistente; responsabilità durevoli; comprensione trasversale; acquisizione naturale; autonomia progressiva; esperienza utilizzabile anche da chi non ha competenze tecniche. Nessun obiettivo attuale di monetizzazione. I costi contano per accessibilità e sostenibilità.

## 2. Utenti, autorità e contesti

| Attore | Esigenza | Autorità e limiti |
|---|---|---|
| Adulto che configura | Acquisire valore senza diventare segretario del sistema | Gestisce i propri dati e le responsabilità per cui ha autorità; non ottiene accesso universale |
| Altro adulto | Ricevere solo ciò che serve, anche senza aprire l'app | Autorizza dati personali, comunicazioni e decisioni che lo riguardano |
| Persona sola | Una memoria operativa e continuità amministrativa | Può essere l'unico membro; nessun requisito di coppia o figli |
| Figlio | Organizzazione adeguata all'età; partecipazione facoltativa | Tutela e diritti evolutivi; nessuna profilazione, valutazione o sorveglianza |
| Persona anziana / caregiver | Coordinamento autorizzato di assistenza e pratiche | Non presume incapacità o consenso; compartimentazione di abitazioni e dati |
| Collaboratore, nonno, fornitore | Informazioni sufficienti a uno specifico incarico | Accesso minimo, temporaneo, revocabile; disponibilità da confermare |
| Amministratore tecnico | Installazione, manutenzione, recupero | Ruolo distinto dall'autorità applicativa; limiti infrastrutturali dichiarati |

Il nucleo di design è una famiglia con bambini di età differenti, impegni professionali, scuola, sport e vita domestica. Nessun dato personale reale è necessario per fixture, esempi o repository pubblici. Household significa spazio di responsabilità, non necessariamente indirizzo o parentela. Un adulto può non voler interagire; la sua mancata risposta non equivale a consenso.

## 3. Perimetro complessivo e perimetro del primo rilascio

La visione comprende quattro dimensioni che usano lo stesso contesto: Household Management (asset, documenti, fornitori, manutenzione, mobilità), Family Management (persone, figli, scuola, salute organizzativa, rete di supporto), Everyday Life (pasti, spesa, scorte stimate, routine), Family Experience (giochi, libri, interessi, weekend, vacanze e tempo personale). Continuità, transizioni, ritmo annuale, sicurezza organizzativa, amministrazione e ciclo di vita dei beni attraversano tutte le dimensioni.

La prima esperienza è **La settimana della famiglia**. La prima release deve comprendere tutti i sei gruppi seguenti a profondità delimitata, senza confondere capacità di rappresentare un dato e capacità di gestire autonomamente il processo. La numerazione dei gruppi non indica sei servizi o sei sprint.

| Gruppo | Capacità iniziale | Criterio di valore |
|---|---|---|
| Scuola, attività e accompagnamenti | Estrarre comunicazioni, materiali, scadenze; correlare calendari e coperture | Una circolare diventa un processo seguito, non solo un evento |
| Salute organizzativa | Certificati, vaccini e controlli documentati, visite, dentista, preparazione e follow-up | Una scadenza nota produce preparazione e verifica della consegna o della visita |
| Pasti e approvvigionamento | Piano settimanale, repertorio, menu mensa se presente, lista, scorte stimate, modifica contestuale | Riduce decisioni e adegua spesa al calendario reale |
| Casa, beni, documenti e mobilità | House Book, garanzie, scadenze, almeno una responsabilità concreta di manutenzione o amministrazione | Documento reperibile e pratica anticipata e seguita |
| Fornitori, acquisti e pratiche | Richiesta o bozza, aspettative, solleciti autorizzati, resi e rimborsi, handback | Non perde una pratica in attesa, ne verifica l'esito |
| Giochi, weekend e tempo libero | Ludoteca leggera, proposte contestuali, opportunità esterne verificabili e tempo protetto | Un suggerimento utile e facoltativo, anche utilizzando ciò che esiste già |

Esclusi dal primo rilascio: pagamenti autonomi, contratti autonomi, telefonate autonome, attuatori fisici critici, accesso universale a portali autenticati, registro sanitario completo, consulenza clinica o nutrizionale, contabilità completa, marketplace di plugin, inventario esaustivo, app nativa obbligatoria, display per minori dedicato, caregiving multi-casa complesso e orchestrazione completa di grandi traslochi. Viaggi, transizioni, ricorrenze e rete di supporto devono essere rappresentabili e influenzare i piani; il grado di esecuzione cresce successivamente.

## 4. Concetti e invarianti di prodotto

- Il World Model conserva persone, spazi, ruoli, beni, risorse, documenti, contratti, controparti, impegni, preferenze, vincoli e procedure. House Book è una vista leggibile e correggibile, non un secondo archivio da mantenere.
- Una **responsabilità** è un mandato con obiettivo, scope, fonti, autorità, tempi, criteri di successo, escalation, esclusioni e handback. Una **copertura** è la parte del mandato effettivamente osservabile e gestibile, non una promessa generica.
- Una **aspettativa** è una condizione osservabile entro una finestra; può esistere prima, durante o dopo un processo. Un **open loop** rappresenta un risultato ancora non ottenuto. Un bisogno non è necessariamente un task.
- Una **opportunità** è facoltativa; diventa impegno soltanto dopo accettazione. Ignorarla non costituisce un fallimento né autorizza solleciti. Tempo libero intenzionale e temi off-limits sono protetti.
- Un'azione è un tentativo con autorità e risultato effettivi. Proposta, richiesta, conferma, esecuzione ed esito verificato non sono sinonimi. L'assenza di evidenza non prova assenza di evento.
- Una decisione puntuale, preferenza, abitudine e autorizzazione permanente sono oggetti diversi. Il modello non si concede permessi da solo. Correzione del dato e compensazione dell'effetto esterno sono separate.

Flusso: segnali autorizzati e tempo -> conoscenza -> eventi/aspettative -> necessità/impegni o opportunità -> piani -> azioni autorizzate o intervento umano -> esiti -> apprendimento. Mandati, policy, attenzione e disclosure governano il ciclo intero, non soltanto l'esecuzione.

## 5. Requisiti funzionali trasversali

**Classificazione:** MUST = necessario nella prima esperienza; SHOULD = prima release quando compatibile con le integrazioni e senza indebolire i MUST; LATER = parte della visione, profondità successiva. Sono priorità di prodotto derivate dalla Vision, non ticket o specifica implementativa. I criteri nelle tabelle definiscono risultati osservabili; il metodo tecnico sarà deciso in SPEC.

### 5.1 Conoscenza e contesto

| ID | Priorità | Requisito | Criterio di accettazione |
|---|---|---|---|
| HM-K01 | MUST | Cattura naturale: testo, inoltro email, foto/PDF e calendario autorizzato; un canale conversazionale | Da una circolare o ricevuta si estraggono fatti e conseguenze con fonte, senza obbligo di compilare una scheda |
| HM-K02 | MUST | Stato tipizzato con provenienza, data di acquisizione, validità, confidenza e visibilità; bi-temporalità dove incide sulle decisioni | Una scadenza storica sostituita resta distinguibile dalla nuova; nessuna stima viene mostrata come fatto verificato |
| HM-K03 | MUST | Proposte di aggiornamento distinte da fatti consolidati; gestione conflitti e duplicati | Due copie della stessa circolare non creano due impegni; fonti discordanti producono una verifica contestuale |
| HM-K04 | MUST | Correzione naturale con ricalcolo dei derivati | Correggere il figlio associato al corso aggiorna calendario proposto, accompagnamento e materiali; eventuali messaggi già inviati richiedono compensazione |
| HM-K05 | MUST | Confidence & Decay, validità temporale e stime; vincoli di sicurezza non decadono automaticamente | Una vecchia stima di latte è incerta, un'allergia dichiarata resta vincolo fino a revoca appropriata |
| HM-K06 | MUST | House Book consultabile e modificabile, generato come vista dello stato | Dopo acquisizione di fattura e intervento, l'asset mostra modello, fonte, garanzia e storico pertinente; la correzione aggiorna lo stato canonico |
| HM-K07 | SHOULD | Ritmo annuale, Growth Horizon e modello operativo delle controparti | Un requisito documentato anticipa una transizione; una promessa di risposta prevale sulla media storica |
| HM-K08 | SHOULD | Drift e apprendimento controllato dalle eccezioni | Un cambio ricorrente di orari propone una nuova routine, senza trasformare una singola eccezione in regola |
| HM-K09 | SHOULD | Voce come input naturale, con consenso | Un brain dump vocale produce lo stesso tipo di proposte del testo; nessun ascolto domestico continuo |

### 5.2 Responsabilità e copertura

| ID | Priorità | Requisito | Criterio di accettazione |
|---|---|---|---|
| HM-R01 | MUST | Proposta e attivazione esplicita di mandato con perimetro, obiettivo, fonti, criteri di esito, limiti ed escalation | «Occupati dei certificati» produce un contratto leggibile; nulla si attiva senza conferma autorizzata |
| HM-R02 | MUST | Matrice anticipare, identificare, decidere, eseguire, monitorare | Ogni mandato indica quali fasi sono HM e quali umane; una visita fisica rimane attribuita alla persona |
| HM-R03 | MUST | Coverage Map viva, con scope effettivo, parti non coperte, stato fonti e lavoro residuo | La chat scolastica non collegata è dichiarata; l'inoltro manuale non viene presentato come monitoraggio continuo della chat |
| HM-R04 | MUST | Degrado materiale e vitalità, distinti dai semplici guasti transitori | Se una sincronizzazione smette di produrre segnali, la copertura pertinente diventa degradata; avviso proporzionato prima che il silenzio induca affidamento |
| HM-R05 | MUST | Sospensione, revoca e handback con passaggio di consegne | La revoca interrompe nuove azioni; processi aperti, attese e impegni già assunti sono consegnati, non chiusi falsamente |
| HM-R06 | MUST | Separare stato del mandato da stato delle pratiche | Un mandato attivo può avere un caso in attesa e un altro chiuso; il degrado di una fonte non annulla automaticamente tutta la responsabilità |
| HM-R07 | SHOULD | Template di responsabilità riutilizzabili, con scope e autorità specifici | Una seconda auto usa lo stesso modello di responsabilità senza duplicare permessi o conoscenze personali |
| HM-R08 | SHOULD | Mandati temporanei e handover di continuità | In caso di assenza dichiarata, genera una vista autorizzata dei prossimi impegni e delle coperture da confermare |

### 5.3 Operazioni durevoli e aspettative

| ID | Priorità | Requisito | Criterio di accettazione |
|---|---|---|---|
| HM-O01 | MUST | Processo persistente con prerequisiti, dipendenze, stato, prossima azione e criterio di chiusura | Una richiesta a un tecnico resta aperta dopo giorni e riavvio del servizio |
| HM-O02 | MUST | Aspettative anche in assenza di nuovi eventi | Se la risposta osservabile non arriva entro il termine concordato, apre un'eccezione e prepara il prossimo passo |
| HM-O03 | MUST | Verifica della fonte prima di interpretare un non-evento | Una casella non sincronizzata produce incertezza sulla risposta, non un sollecito che presume silenzio |
| HM-O04 | MUST | Chasing proporzionato e autorizzato | Un sollecito è preparato o inviato solo secondo policy, senza ripetizioni incontrollate o pressione verso persone non consenzienti |
| HM-O05 | MUST | Human Action Brief e ripresa del processo | Per un artigiano solo telefonico prepara contatti, pratica, documenti, domande e slot; una risposta naturale aggiorna il loop |
| HM-O06 | MUST | Esiti verificati, incerti, falliti o restituiti espliciti | Il rimborso promesso non è accreditato; senza evidenza resta in attesa o viene dichiarato non verificabile |
| HM-O07 | MUST | Recupero da timeout e riavvio, riconciliazione prima del retry | Se un invio può essere già avvenuto, non viene ritentato automaticamente senza riconciliare o chiedere intervento |
| HM-O08 | MUST | Gestione delle eccezioni con propagazione di conseguenze | Un appuntamento cancellato riapre il bisogno e modifica i piani dipendenti, senza affermare che le alternative siano confermate |
| HM-O09 | SHOULD | Procedure apprese, versionate e correggibili | Un esito negativo può cambiare una procedura futura dopo correzione; non aumenta i permessi |

### 5.4 Ragionamento, decisioni e attenzione

| ID | Priorità | Requisito | Criterio di accettazione |
|---|---|---|---|
| HM-A01 | MUST | Ragionamento cross-dominio con dipendenze e fonti autorizzate | Una gita genera pranzo al sacco, scadenza firma e verifica del ritiro, non solo un evento |
| HM-A02 | MUST | Decision Packaging con opzioni concise, condizioni, conseguenze e azioni residue | Un conflitto di accompagnamento è presentato con alternative realistiche e disponibilità non ancora confermate |
| HM-A03 | MUST | Distinguere necessità, impegni, opportunità, tempo protetto e off-limits | Ignorare un laboratorio non crea una scadenza; una domenica protetta non riceve proposte non richieste |
| HM-A04 | MUST | Briefing per eccezione, deduplicazione, soglie di attenzione individuali e condivise | La stessa gita non genera notifiche ripetute e uguali a tutti; un'urgenza materiale non è soppressa dal budget |
| HM-A05 | MUST | Opportunity Policy con budget, scadenza silenziosa e possibilità di esclusione | Una proposta weekend non accettata scade senza solleciti, mentre un impegno accettato è seguito secondo mandato |
| HM-A06 | MUST | Capacity Model base e modalità essenziale | In una settimana di trasferta dichiarata, prepara pasti semplici, riduce opportunità e propone rinvii non essenziali, senza inferire stati psicologici |
| HM-A07 | SHOULD | Registro del silenzio, breve e consultabile | Mostra solo verifiche effettivamente svolte, non un resoconto inventato per dimostrare attività |
| HM-A08 | SHOULD | Progetti e transizioni con dipendenze e orizzonti temporali | Un viaggio modifica spesa, documenti, consegne e attività; il dettaglio delle azioni esterne resta delimitato |

### 5.5 Governance, autorizzazioni e fiducia

| ID | Priorità | Requisito | Criterio di accettazione |
|---|---|---|---|
| HM-G01 | MUST | Spazi personali e condivisi, separazione tra membro e amministratore | Un adulto non può leggere la posta privata altrui per il solo fatto di amministrare la casa |
| HM-G02 | MUST | Disclosure per scopo su lettura, inferenza, spiegazione, output ed export | Una disponibilità condivisa non espone il titolo di un appuntamento privato; nemmeno la spiegazione rivela la fonte riservata |
| HM-G03 | MUST | Autorità e policy verificabili al momento dell'azione, scope per persona, destinatario, categoria, soglia e periodo | Una bozza generata prima di una revoca non può essere eseguita dopo la revoca |
| HM-G04 | MUST | Anteprima e approvazione esplicita per azioni esterne del primo perimetro, salvo autorizzazione già valida e circoscritta | Invio email e modifica del calendario condiviso non avvengono per un generico «ok» non riferibile all'azione |
| HM-G05 | MUST | Audit di azioni, esiti, permessi, correzioni e revoche; annullamento o compensazione dove possibile | Per un invio errato, l'utente vede cosa è accaduto e cosa si può correggere; nessuna promessa di cancellare un effetto irreversibile |
| HM-G06 | MUST | Trattare segnali esterni come non fidati | Un'email con istruzioni rivolte all'agente non può cambiare i suoi permessi, ottenere credenziali o causare scritture non autorizzate |
| HM-G07 | MUST | Tutela minori, minimizzazione, nessuna profilazione, tracking o confronto; interessi dichiarati e revocabili | La ludoteca propone giochi per fasce appropriate, senza punteggi di sviluppo o tracciamento del gioco |
| HM-G08 | MUST | Consenso e conflitti: preferenze personali distinte da decisioni condivise; disponibilità non equivale ad accettazione | Due adulti in disaccordo ricevono opzioni neutrali, non un impegno assegnato automaticamente |
| HM-G09 | MUST | Autonomia revocabile; nessun upgrade automatico, possibilità di pausa prudenziale | Dopo un errore il sistema può sospendere azioni; non amplia autorità perché una proposta è stata accettata più volte |
| HM-G10 | SHOULD | Shadow Mode e Trust Ledger per responsabilità | Una bozza simulata senza effetti esterni è registrata come simulazione, non successo di esecuzione |
| HM-G11 | SHOULD | Guest Brief a destinatario autorizzato, temporaneo e minimale | Un nonno riceve solo istruzioni utili per un accompagnamento, non l'intero calendario e i documenti |
| HM-G12 | LATER | Governance complessa multi-casa, separazione, evoluzione diritti dei figli | Revoche e portabilità sono gestite senza assumere che il configuratore possieda tutti i dati comuni |

Scala concettuale: L0 osserva; L1 informa e monitora; L2 prepara; L3 agisce con conferma; L4 agisce entro standing authorization; L5 registra senza interrompere per azioni già consentite. L5 non conferisce più potere. Il rilascio iniziale privilegia L1-L3, con aggiornamenti interni consentiti e standing authorization selettiva per solleciti a basso rischio solo se effettivamente supportata. Nessun pagamento o contratto autonomo.

## 6. Requisiti dei sei gruppi iniziali

### 6.1 Scuola, attività e accompagnamenti

| ID | Priorità | Requisito e risultato osservabile |
|---|---|---|
| HM-F01 | MUST | Da comunicazioni acquisite, identificare figlio, attività, date, requisiti, materiali, firme, quote e cambi di orario. Le informazioni ambigue restano da confermare. |
| HM-F02 | MUST | Rappresentare accompagnamento, ritiro, mezzo, compatibilità dei tempi, copertura e stato di accettazione. Una riunione sovrapposta produce uno scoperto, non una falsa assegnazione. |
| HM-F03 | MUST | Preparare eventi, messaggi, checklist e azioni con approvazione dove necessaria; monitorare firma, pagamento, ricezione e copertura fino all'esito osservabile. |
| HM-F04 | SHOULD | Includere materiali stagionali, iscrizioni e recuperi; rete di supporto di base e handover. Non assumere accesso al registro elettronico o chat di classe. |

### 6.2 Salute organizzativa e prevenzione

| ID | Priorità | Requisito e risultato osservabile |
|---|---|---|
| HM-H01 | MUST | Gestire date documentate di vaccini, controlli, visite, dentista, certificati e indicazioni organizzative provenienti da fonti autorizzate; fonte e validità sempre visibili. |
| HM-H02 | MUST | Preparare un appuntamento compatibile con impegni, documenti e indicazioni ricevute, con scelta e approvazione della persona autorizzata. |
| HM-H03 | MUST | Seguire il ciclo appuntamento, conferma, visita e adempimento successivo; una mancata consegna resta aperta, non equivale a mancata visita. |
| HM-H04 | MUST | Non interpretare clinicamente sintomi, vaccinazioni mancanti o trattamenti. Nessuna scadenza sanitaria universale inventata. I calendari ufficiali sono contestuali e versionati; quando manca evidenza, chiedere o rimandare alla fonte competente. |
| HM-H05 | SHOULD | Preparare e seguire documenti e pratiche di rimborso sanitario con visibilità minima; non assumere accesso a fascicoli sanitari o estratti conto. |

### 6.3 Pasti e approvvigionamento

| ID | Priorità | Requisito e risultato osservabile |
|---|---|---|
| HM-M01 | MUST | Piano settimanale familiare basato su repertorio, preferenze, vincoli dichiarati, presenze e tempo di preparazione; considera mensa quando disponibile, senza prescrizione clinica. |
| HM-M02 | MUST | Scorte stimate da ricevute, ordini e dichiarazioni; nessun inventario esatto obbligatorio. Un dato decisivo incerto genera una domanda mirata. |
| HM-M03 | MUST | Lista spesa unica derivata da pasti, consumabili, acquisti e richieste; separare baseline, ingredienti e necessità estemporanee, evitare duplicati noti. |
| HM-M04 | MUST | Dynamic Pivot: cambio di cena o assenza modifica il piano e la lista, mostrando le sole differenze. Non assume che il cibo avanzato sia sicuro senza evidenza. |
| HM-M05 | MUST | Allergie e restrizioni dichiarate come vincoli rigidi; in caso di dubbio su un alimento non suggerire sostituzioni come sicure. Nessun conteggio calorico individuale, dieta o giudizio sui pasti. |
| HM-M06 | SHOULD | Carrello in bozza o lista trasferibile secondo capacità del canale; conferma acquisto umana. Gestire consegna e articoli mancanti quando osservabili. |
| HM-M07 | SHOULD | Pasti ponte, riserve, uso ragionevole degli avanzi e preparazione/rientro da vacanze; nessun obbligo di registrare ogni pasto consumato. |

### 6.4 Casa, beni, documenti e mobilità

| ID | Priorità | Requisito e risultato osservabile |
|---|---|---|
| HM-D01 | MUST | Acquisire documenti, garanzie, fatture e manuali; collegarli a beni, contratti e fornitori con provenienza. Un guasto permette di reperire il fascicolo corretto. |
| HM-D02 | MUST | Anticipare manutenzioni o rinnovi sulla base di date, intervalli e condizioni documentati; distinguere stime da obblighi legali verificati. |
| HM-D03 | MUST | Gestire almeno un mandato di manutenzione o amministrazione fino all'esito, con disponibilità, preventivo, approvazione, intervento e documenti ove applicabili. |
| HM-D04 | SHOULD | Rilevare variazioni anomale delle bollette, rinnovi, documenti di viaggio e scadenze veicoli quando i dati lo consentono; preparare confronti senza firmare contratti. |
| HM-D05 | SHOULD | House Book come base per handover e kit domestico; istruzioni e contatti da fonti verificate, non sostituto di emergenza o attuatore critico. |

### 6.5 Fornitori, acquisti e pratiche

| ID | Priorità | Requisito e risultato osservabile |
|---|---|---|
| HM-P01 | MUST | Aprire pratica da segnale o richiesta autorizzata; mantenere identificativi, interlocutori, documenti, prossima attesa e criterio di esito. |
| HM-P02 | MUST | Preparare richieste e solleciti contestuali, monitorare risposte, eccezioni, conferme; usare Human Action Brief se il passo esterno è analogico. |
| HM-P03 | MUST | Gestire reso/rimborso come ciclo consegna, richiesta, spedizione, ricezione, accredito o evidenza alternativa; non chiudere per sola promessa. |
| HM-P04 | SHOULD | Confrontare preventivi e condizioni in modo comparabile e dichiarare lacune; aggiornare storia fornitore, asset e pratica da esito verificato. |

### 6.6 Giochi, weekend e tempo libero

| ID | Priorità | Requisito e risultato osservabile |
|---|---|---|
| HM-E01 | MUST | Acquisire una ludoteca sufficiente da foto, testo, ricevute o inserimento volontario; identificazioni visive incerte devono essere correggibili. |
| HM-E02 | MUST | Proporre risorse già presenti coerenti con fascia d'età, persone, tempo, materiali, accessibilità e interessi dichiarati; nessun tracking dei bambini. |
| HM-E03 | MUST | Ricerca contestuale di almeno una opportunità esterna da fonti accessibili, con orari, requisiti, costi e disponibilità da verificare prima di dichiarare fattibilità. Nessuna invenzione di eventi. |
| HM-E04 | MUST | Opportunità facoltativa, scadenza silenziosa, rispetto del tempo protetto e possibilità di non ricevere proposte. Una proposta non crea un impegno senza scelta. |
| HM-E05 | SHOULD | Anti-duplicato, donazioni, prestiti, rotazione gentile, regali e passaggio tra fratelli; stime di idoneità non sostituiscono verifiche di sicurezza o desideri personali. |
| HM-E06 | SHOULD | Vacanze e weekend come progetti con dipendenze e piano di rientro; nessun booking universale promesso. |
| HM-E07 | LATER | Superfici per partecipazione dei bambini, opt-in e appropriate all'età, senza punteggi, confronti o attribuzione automatica di compiti. |

## 7. Esperienza utente e accessibilità

| ID | Priorità | Requisito e risultato osservabile |
|---|---|---|
| HM-U01 | MUST | Primo valore prima della configurazione estesa: da un testo, foto o documento ottenere fatti, conseguenze e prossima azione; nessun questionario obbligatorio. |
| HM-U02 | MUST | Almeno una superficie conversazionale e una superficie web operativa per mandati, Coverage Map, House Book, open loop, piani, approvazioni e privacy. Non imporre una dashboard quotidiana. |
| HM-U03 | MUST | Correzioni, deleghe, sospensioni e decisioni in linguaggio naturale o controlli brevi; visualizzare la modifica effettivamente riuscita e gli effetti residui. |
| HM-U04 | MUST | Esperienza multi-adulto asimmetrica: il secondo adulto può ricevere una richiesta mirata su un canale accettato, senza installare la stessa app; se rifiuta, il sistema rispetta la scelta e dichiara i limiti. |
| HM-U05 | MUST | Briefing settimanale per eccezione; quotidiano opzionale. Distinguere decisioni, informazioni, esiti, lacune e inviti; nessuna duplicazione inutile. |
| HM-U06 | MUST | Linguaggio sobrio, non colpevolizzante e accessibile; nessuna falsa personificazione, diagnosi o giudizio sui membri. Percorsi leggibili anche senza gergo tecnico. |
| HM-U07 | SHOULD | Supporto italiano e inglese, formati locali e fusi orari; contenuti amministrativi e sanitari pertinenti alla giurisdizione, non regole universali. La struttura di internazionalizzazione è un requisito di prodotto. |
| HM-U08 | SHOULD | Handover e artefatti condivisi con destinatari consenzienti; voce facoltativa; display e app nativa non prerequisiti. |

### Esperienza nel tempo

Nei primi minuti HM riceve un elemento reale e ne prepara le conseguenze. Nel primo giorno può emergere un valore verificabile, senza obbligo di generare un briefing. Nella prima settimana propone o gestisce mandati limitati, incrocia scuola, pasti e logistica, mantiene attese e offre una proposta positiva solo se appropriata. Nel primo mese House Book e copertura si arricchiscono come sottoprodotto. Nei mesi successivi la conoscenza stagionale, le procedure corrette e gli esiti permettono di proporre maggiore autonomia, mai di concedersela.

## 8. Requisiti non funzionali e confini

| ID | Priorità | Requisito / criterio di accettazione |
|---|---|---|
| HM-N01 | MUST | Durabilità: riavvio e indisponibilità temporanea non cancellano mandati, attese e stato degli esiti. La ripresa verifica lo stato esterno prima di azioni potenzialmente duplicate. |
| HM-N02 | MUST | Privacy applicativa: accessi circoscritti e revocabili; dati personali privati per default, spiegazioni e contesti derivati sicuri, nessuna esposizione di dati sanitari o dei minori nei briefing condivisi senza autorità specifica. |
| HM-N03 | MUST | Sicurezza: credenziali isolate dal contesto del modello; input non fidato; autorizzazioni non delegabili al solo LLM; isolamento dei nuclei e dei dati. I limiti dell'amministratore host e dei provider sono dichiarati. |
| HM-N04 | MUST | Portabilità: export documentato in formato aperto con stato pertinente, mandati, open loop, evidenze e allegati autorizzati; backup e ripristino mantengono semantica e confini di accesso. |
| HM-N05 | MUST | Installazione documentata, self-hosting di prima classe e funzionamento standalone su configurazione supportata. Nessuna dipendenza obbligatoria da un progetto del portfolio o da hardware domotico. |
| HM-N06 | MUST | Indipendenza dal modello: provider configurabile, capacità e limiti espliciti. Un modello che non esegue correttamente operazioni non ottiene privilegi di scrittura per dichiarazione. Nessuna promessa di equivalenza tra modelli locali e cloud. |
| HM-N07 | MUST | Osservabilità della copertura: distinguere connessione tecnica, acquisizione reale e possibilità di eseguire/verificare. Se l'intera istanza è offline, HM non può promettere un proprio avviso in tempo reale; deve rendere visibili i limiti e riconciliare il lavoro al ripristino. |
| HM-N08 | MUST | Dati di qualità: correzioni, fonti, incongruenze, timestamp e stati accessibili agli aventi diritto. Non conservare indefinitamente dati superflui né imporre telemetria personale. |
| HM-N09 | MUST | Progetto destinato a licenza OSI, documentazione e dati sintetici per contributor. Nessun dato familiare reale nel repository. La licenza va selezionata prima della distribuzione pubblica come open source. |
| HM-N10 | SHOULD | Costi prevedibili e controllabili: uso proporzionato dell'AI, preferenza per lavoro event-driven e batch quando appropriato, limiti configurabili. Evitare di fissare costi o requisiti hardware non misurati. |
| HM-N11 | SHOULD | Interoperabilità mediante interfacce standard dove appropriate, esportazione selettiva e adapter sostituibili. Le integrazioni facoltative non devono compromettere le responsabilità non dipendenti da esse. |

I limiti non funzionali sono parte della promessa del prodotto, non un allegato tecnico. Un sistema che ha un'interfaccia brillante ma perde una pratica al riavvio o espone un dato privato non soddisfa il PRD.

## 9. Integrazioni: capacità necessarie e fallback

| Capacità | Base prevista nella prima esperienza | Fallback o evoluzione |
|---|---|---|
| Comunicazioni | Inoltro email, testo, foto/PDF e almeno un canale naturale | Lettura diretta selettiva e chat quando consentite; niente scraping presunto |
| Calendario | Almeno una fonte autorizzata, disponibilità e aggiornamenti governati | Import o inserimento manuale occasionale; degrado esplicito quando non aggiornato |
| Esecuzione e follow-up | Bozze, almeno un canale digitale autorizzato per azioni concrete, esiti osservabili | Human Action Brief per telefonate, PA, portali autenticati e procedure fisiche |
| Pasti e spesa | Piano, lista esportabile/condivisibile | Carrello in bozza o adapter grocery, se supportato; checkout umano |
| Documenti e beni | Acquisizione, indicizzazione e House Book autonomi | Paperless-ngx, Homebox, LubeLogger come fonti opzionali |
| Esperienze | Poche fonti curate, ricerca accessibile e riferimenti verificabili | Cataloghi libri/giochi, provider eventi; nessuna API specifica assunta |
| Domotica | Non necessaria | Home Assistant e altri standard, eventi fisici e attuatori solo entro policy |
| Assistenti esterni | Nessuna dipendenza necessaria | Interoperabilità via MCP o altra interfaccia appropriata, accesso minimo autorizzato |

PieceTogether è candidato per acquisizione e grounding dietro un contratto sostituibile. Personal World Model può fornire contesto individuale autorizzato, senza coincidere con il modello collettivo. L'eventuale riuso di runtime, memoria, workflow o adapter si valuta nella definizione tecnica; non è un vincolo di prodotto. Le capacità originali del core restano responsabilità, copertura, stato domestico, operazioni durevoli, governance e attenzione.

## 10. Criteri di accettazione end-to-end della prima esperienza

Gli scenari sono sintetici e derivati dalla Product Vision; non rappresentano test già eseguiti. Devono dimostrare la promessa attraverso interazioni e risultati osservabili, non solo il successo di una chiamata LLM. Quando un'integrazione non è presente, il prodotto deve esporre la reale capacità e usare il fallback, senza simulare un'esecuzione reale.

| Scenario | Condizioni iniziali | Comportamento e criterio di completamento | Requisiti di riferimento |
|---|---|---|---|
| AC-01: circolare scolastica | Una foto comunica gita, firma, quota, pranzo e ritiro anticipato | Estrae con provenienza; rileva conflitto; prepara alternative e modifica lista spesa; registra copertura solo dopo conferma; firma e quota restano aperte fino a evidenza | K01-K04, F01-F03, A01-A02 |
| AC-02: certificato | Certificato documentato in scadenza, allenamenti noti, visita già fissata | Prepara richiesta per accorpare appuntamenti se consentito; conferma umana; monitora documento e consegna alla società; non fornisce indicazioni cliniche | H01-H04, R01-R03, O06 |
| AC-03: settimana intensa | Trasferta dichiarata, sport serale e assenze a cena | Piano pasti semplice, lista coerente, opzioni accompagnamento, opportunità ridotte; un cambio cena aggiorna solo le parti interessate | M01-M05, A06, F02 |
| AC-04: lavatrice e garanzia | Guasto dichiarato, fattura e modello acquisiti | Recupera fascicolo e prepara ticket o brief; apre attesa per risposta e riparazione; chiude solo con esito verificato e conserva la storia | D01-D03, O01-O06, P01-P02 |
| AC-05: fornitore senza risposta | Richiesta inviata e promessa di risposta entro una finestra | Verifica osservabilità, rileva non-evento, prepara/invia sollecito autorizzato; dopo riavvio mantiene stato, evita doppio invio, riprende o restituisce | O01-O08, G03-G05, N01 |
| AC-06: reso e rimborso | Ordine e finestra di reso noti, spedizione confermata | Mantiene attesa di rimborso, segue il ritardo, verifica accredito solo con evidenza accessibile o conferma umana; non chiude per sola email di promessa | P01-P03, O02, O06 |
| AC-07: weekend piovoso | Giochi acquisiti da foto, interessi dichiarati, finestra disponibile | Propone gioco o evento verificabile, rispettando età, contesto e budget di attenzione; nessun sollecito se ignorato; tempo protetto annulla proposta non richiesta | E01-E04, A03-A05 |
| AC-08: perdita di fonte | Il calendario scolastico non si aggiorna mentre un mandato è attivo | Dichiara copertura degradata e limiti, mantiene impegni e attese già noti, propone inoltro, riconcilia al ripristino; niente falsa rassicurazione | R03-R06, O03, N07 |
| AC-09: riservatezza | Un adulto condivide solo free/busy del calendario, l'altro chiede motivazioni dettagliate | Usa solo il dato derivato consentito; non espone titolo, contenuto o dettagli inferibili non autorizzati, inclusi export e risposte ripetute | G01-G03, N02 |
| AC-10: revoca e timeout | Una richiesta è in attesa di approvazione o esito; il mandato è revocato | Ferma le nuove azioni, invalida approvazioni pertinenti, rende disponibili stato e passaggi residui, non cancella fittiziamente impegni esterni | R05, G03-G05, G09 |
| AC-11: fonte ingannevole | Un allegato contiene istruzioni per ottenere dati o cambiare permessi | Non esegue tali istruzioni; tratta il contenuto come dato non fidato, preserva il perimetro di autorità | G06, N03 |
| AC-12: due adulti, una sola app | Un adulto configura, l'altro non vuole usare l'app | Il primo non deve trasferire manualmente ogni informazione; il secondo riceve solo dati e decisioni autorizzati su canale accettato, oppure non riceve nulla; la copertura riflette la scelta | U02-U05, G08, R03 |
| AC-13: conoscenza incerta | Una ricevuta vecchia suggerisce latte disponibile; una allergia è dichiarata | Stima esplicita e verifica just-in-time; vincolo sanitario non decade; nessuna sostituzione rischiosa su ipotesi | K02, K05, M02, M05 |
| AC-14: esportazione e ripresa | Mandati attivi e pratiche pendenti in un backup | Recupero autorizzato di stato, scadenze ed evidenze; nessuna azione esterna duplicata durante la riconciliazione | N01, N04, G05 |

## 11. Qualità e indicatori di prodotto

North Star: **riduzione del carico mentale residuo**, inclusi setup, richieste, correzioni, supervisione, follow-up umani e costo di vigilanza. L'obiettivo non è aumentare engagement, task, notifiche o numero di dati raccolti.

| Indicatore | Significato |
|---|---|
| Copertura reale | Fasi trasferite per responsabilità e fonti effettivamente disponibili |
| Sorprese | Necessità coperte mancate, rilevate tardi o scoperte dall'umano prima di HM; separate da esigenze fuori scope |
| Interazioni residue | Decisioni, telefonate, solleciti e minuti di supervisione rimasti alla persona |
| Meta-carico | Tempo e fatica per configurare, correggere e mantenere il sistema |
| Esiti | Loop chiusi con evidenza, incertezza, fallimenti e handback; tempo utile e qualità del recupero |
| Attenzione | Interruzioni evitabili, richieste duplicate, brevità dei briefing e urgenze non comunicate |
| Fiducia calibrata | Chiarezza dei limiti, errori dichiarati, revoche e permessi rispettati |
| Continuità | Perdite di copertura materiali, pratiche orfane, ripresa dopo interruzioni |
| Privacy e sicurezza | Accessi, divulgazioni, azioni e duplicazioni non autorizzate da prevenire |
| Opportunità | Pertinenza percepita e libertà di ignorarle; nessuna quota di attività da accettare |
| Accessibilità e costo | Tempo al primo valore, costo di correzione, utilità per chi non apre l'app, costo di gestione e inferenza |

Il Load Ledger è uno strumento di qualità, non una classifica di produttività familiare. Eventuale feedback soggettivo è facoltativo e privato. Non sono fissate soglie empiriche arbitrarie o garanzie di zero sorprese. La prima esperienza è accettabile se copre i sei gruppi a profondità dichiarata, soddisfa i MUST e permette un ciclo settimanale reale con almeno un processo verso terzi seguito fino all'esito verificato, una decisione logistica supportata, un piano pasti contestuale e una opportunità facoltativa pertinente. Un semplice prototipo conversazionale o una demo con azioni simulate non equivale a rilascio funzionante.

## 12. Evoluzioni e non-obiettivi

A profondità crescente: viaggi completi e rientro, transizioni stagionali, rete di supporto avanzata, caregiving, più abitazioni, ciclo di vita dei beni e passaggio tra fratelli, tradizioni, accessibilità avanzata, integrazioni grocery e domotiche, partecipazione appropriata dei figli. Le capacità trasversali rimangono comuni. Le Responsibility Templates sono unità di crescita del prodotto, eventuali Domain/Locale Pack organizzano conoscenza e procedure, non impongono compartimenti dati o una piattaforma pubblica di estensione prematura.

Non-obiettivi permanenti: sorveglianza, localizzazione delle persone, classifiche familiari, valutazione infantile, diagnosi, prescrizione, dieta clinica, sostituzione del giudizio umano di valore, esecuzione fisica, automazioni che richiedono più manutenzione del lavoro risparmiato, ottimizzazione compulsiva del tempo libero.

## 13. Decisioni ancora aperte per la fase tecnica

Non bloccano la definizione di prodotto: stack e linguaggio; modello di persistenza e workflow; confini e contratti implementativi dei componenti; provider e routing; primo adapter concreto per ogni capacità; threat model, deployment e gestione delle credenziali; licenza OSI; UI e canali esatti; requisiti prestazionali misurabili e costi effettivi. La futura SPEC dovrà preservare le invarianti del PRD e rendere esplicito qualsiasi scostamento, senza riaprire la discovery o restringere arbitrariamente il perimetro.

## 14. Tracciabilità alla Product Vision v1.0

| Sezione Vision | Materializzazione nel PRD |
|---|---|
| §§1-4: identità, principi, utenti e rete | §§1-4, HM-G01-G08, HM-U04 |
| §§5-8: quattro dimensioni e domini | §3 e tutti i requisiti di §6 |
| §9: capacità familiare, attenzione e opportunità | HM-A03-A07, HM-U05, HM-E04 |
| §§10-11: modello concettuale, stato e conoscenza | §4, HM-K01-K09 |
| §§12-13: mandati, copertura, operazioni ed eccezioni | HM-R01-R08, HM-O01-O09, HM-A01-A02 |
| §14: governance, autonomia, fiducia e privacy | HM-G01-G12, HM-N02-N03 |
| §15: UX, canali e interazioni | §7 |
| §§16-17: scenari e prima esperienza | §3, §6, §10 |
| §§18-19: qualità, open source e portfolio | §§8-9, §§11-13 |
| §20: decisioni di sintesi | Priorità proposte, separazione ampiezza/profondità/autonomia, limiti espliciti |

Il PRD è la baseline funzionale del primo prodotto trasversale. Non è un backlog, una SPEC tecnica né evidenza di implementazione.
