---
title: Informativa sulla privacy
---

# Informativa sulla privacy

**Ultimo aggiornamento:** 2026-11-18 · **In vigore dal:** 2026-11-12

## 1. Chi siamo

TomeoAI (l'«App») è un'app di lettura e studio che funziona in locale. Il titolare del trattamento dei tuoi dati personali è **songshangkun** («noi»), contattabile all'indirizzo: **中国河南省郑州市高新区科学大道银屏路正弘高新数码港熙园**.

Per qualsiasi domanda, richiesta o reclamo in materia di privacy, scrivici a **13808875@qq.com**.

## 2. In breve

- La tua libreria di lettura, i documenti importati, le note, i riassunti e le impostazioni restano **sul tuo dispositivo**. Non gestiamo account né server che memorizzano i tuoi dati di lettura.
- **Non vendiamo** i tuoi dati personali e **non** li usiamo per pubblicità comportamentale.
- Questa versione dell'App **non contiene SDK pubblicitari né di analisi**. Pro è uno sblocco una tantum acquistato tramite l'App Store; Apple elabora il pagamento e noi non vediamo mai i tuoi dati di pagamento.
- La **ricerca web** è facoltativa e disattivata per impostazione predefinita. Quando la attivi, solo la domanda che hai digitato — mai i tuoi documenti — viene inviata a un motore di ricerca pubblico e i risultati sono sempre contrassegnati come **fonte esterna (non verificata)**.
- L'App richiede il **permesso del microfono**, usato esclusivamente per l'input vocale facoltativo e le registrazioni delle note, trascritte **sul tuo dispositivo** dal modello di riconoscimento vocale in streaming, e il **permesso della fotocamera**, usato solo quando scegli «Scansiona e invia» per leggere il codice QR mostrato da un altro dispositivo TomeoAI. L'audio e le immagini della fotocamera non vengono mai caricati. Il permesso di rete locale viene usato solo per raggiungere un endpoint LLM che hai configurato sulla tua rete locale e, con «Scansiona e invia», per trasferire file direttamente a un altro dispositivo TomeoAI sulla stessa rete; i dati vanno solo all'indirizzo o al dispositivo che scegli e non vengono mai caricati su di noi. Non vengono richiesti permessi per la libreria foto o la posizione. I documenti e le immagini vengono importati tramite il selettore file di sistema, «Da un link» o «Scansiona e invia»; l'OCR viene eseguito **interamente sul tuo dispositivo**.
- Le funzioni di IA vengono eseguite su un **endpoint LLM che configuri tu stesso** oppure con un **modello locale che scarichi sul tuo dispositivo** — vedi la sezione 4.

## 3. Informazioni che trattiamo

Poiché l'App funziona in locale, quasi tutte le informazioni non lasciano il tuo dispositivo.

### 3.1 Informazioni memorizzate sul dispositivo

| Contenuto | Finalità | Dove resta |
|---|---|---|
| Documenti importati (PDF, EPUB, Office, testo, immagini) e il testo estratto | Aprirli, impaginarli di nuovo e rileggerli | Sandbox dell'App (cartella di supporto) |
| Voci della libreria: titoli, formati, data di importazione, posizione di lettura | Mostrare la libreria e riprendere da dove avevi lasciato | Database sul dispositivo |
| Indice locale full-text/di ricerca e cache dei risultati IA (spiegazioni, riassunti, domande e risposte) | Cercare nei documenti ed evitare chiamate IA ripetute | Database e cartella degli indici sul dispositivo |
| Impostazioni di lettura e aspetto (tema, lingua, carattere, modalità di sfoglio, azioni rapide) | Ricordare le tue preferenze | Preferenze del dispositivo |
| Modelli vocali (TTS) scaricati | Leggere i documenti ad alta voce offline | Sandbox dell'App (cartella dei modelli) |
| Indirizzo dell'endpoint LLM, nome del modello e chiave API, se li configuri | Chiamare le funzioni di IA che attivi | Sul dispositivo, memorizzati in forma offuscata; non possiamo leggerli |
| Modelli di riconoscimento vocale (ASR), LLM locale ed embedding scaricati | Input vocale, domande e risposte offline e ricerca semantica | Sandbox dell'App (cartella dei modelli) |
| Registrazioni delle note, cronologia chat, riassunti e note condivise | Riascoltare le registrazioni e continuare a studiare | Database sul dispositivo e sandbox dell'App |

Non conserviamo copie di quanto sopra sui nostri server e non possiamo ripristinarlo per te. Effettua i tuoi backup.

### 3.2 Informazioni trattate solo quando usi una funzione specifica

- **File / Documenti (facoltativo).** Quando importi un documento o un'immagine, l'App legge solo i file che scegli nel selettore di sistema, «Da un link» o «Scansiona e invia». Nulla viene caricato su un server da noi gestito.
- **Trasferimento sulla rete locale (facoltativo).** Quando scegli «Scansiona e invia», l'App trasferisce file direttamente da o verso un altro dispositivo TomeoAI sulla stessa rete locale; i file non passano dai nostri server. Puoi rifiutare il permesso di rete locale e usare il selettore file o altri metodi di importazione.
- **Riconoscimento del testo sul dispositivo (OCR).** Le immagini e le pagine PDF scansionate vengono riconosciute localmente dal componente di riconoscimento testo di ML Kit sul dispositivo. Le immagini non lasciano mai il tuo dispositivo.
- **Sintesi vocale sul dispositivo (TTS).** I documenti vengono letti da modelli vocali che scarichi ed esegui localmente. Il testo non viene inviato da nessuna parte.
- **Input vocale e registrazioni delle note (facoltativo).** Quando detti testo o alleghi una registrazione a una nota, l'App usa il microfono e un modello di riconoscimento vocale in streaming che viene eseguito **interamente sul tuo dispositivo**. L'audio viene convertito in testo localmente e non viene caricato. Puoi rifiutare il permesso del microfono; lettura, IA e le altre funzioni continuano a funzionare.
- **Modelli sul dispositivo (facoltativo).** Puoi scaricare modelli di riconoscimento vocale, sintesi vocale, embedding e piccoli modelli linguistici (GGUF). Questi file sono memorizzati nella sandbox dell'App e vengono eseguiti localmente; il tuo testo e l'audio non vengono inviati a noi né a un fornitore di modelli.

### 3.3 Informazioni che lasciano il dispositivo

Solo nei seguenti casi:

1. **Elaborazione con IA (facoltativo).** Quando usi spiegazioni, riassunti, domande di approfondimento o azioni rapide con IA, il testo selezionato o l'estratto pertinente viene inviato all'**endpoint LLM che hai configurato** in Impostazioni → Servizio IA. Il destinatario è il fornitore che scegli; non lo gestiamo, non possiamo leggere l'indirizzo o la chiave che configuri e non conserviamo copia di ciò che invii. Consulta l'informativa sulla privacy di quel fornitore.
2. **Configurazione remota e distribuzione dei documenti.** L'App scarica file di configurazione, testi legali e l'elenco facoltativo di app consigliate dalle GitHub Pages dello sviluppatore, e modelli vocali, di riconoscimento vocale, di embedding e linguistici locali dal repository dei modelli (Hugging Face / hf-mirror). Queste richieste non contengono il contenuto dei tuoi documenti, la cronologia di lettura, audio o identificatori personali.
3. **Accessi di rete avviati da te.** Aprire un'immagine o un link all'interno di un documento non carica nulla di per sé; l'App non include componenti di navigazione, tracciamento o pubblicità. Quando usi «Da un link», l'App richiede il file direttamente all'URL che inserisci; tale richiesta è gestita dal sito di destinazione secondo la sua politica e nient'altro viene caricato.
4. **Ricerca web (facoltativa).** Quando attivi la ricerca web in una schermata di domande e risposte, la domanda che hai digitato (troncata a 200 caratteri, insieme al titolo del documento quando l'ambito è un singolo documento) viene inviata a un motore di ricerca pubblico — Google come prima scelta, quindi DuckDuckGo o Bing se Google non è raggiungibile — per recuperare i risultati. Vengono analizzati solo i titoli e i brevi estratti dei risultati; le pagine dei risultati stesse non vengono scaricate né memorizzate. Il contenuto dei tuoi documenti, gli estratti, la cronologia di lettura e le annotazioni non sono mai inclusi in quella richiesta; solo il titolo può accompagnare la domanda. Le query non vengono scritte in alcun database che controlliamo; ripetere la stessa domanda entro 15 minuti può riutilizzare una cache locale in memoria. I risultati web sono contrassegnati come **fonte esterna (non verificata)**: controlla sempre la pagina originale.

## 4. Funzioni di IA, in parole semplici

- **Endpoint LLM configurato dall'utente (BYOK):** spiegazioni, riassunti, traduzioni e domande e risposte vengono prodotti inviando il testo selezionato all'**indirizzo e alla chiave LLM che inserisci tu stesso**. Il fornitore lo scegli tu: non lo gestiamo e non possiamo leggere l'indirizzo o la chiave che configuri. Consulta l'informativa sulla privacy e sulla conservazione di quel fornitore e non inviare tramite questo canale informazioni che ritieni riservate.
- **Modello LLM locale (facoltativo):** spiegazioni, riassunti e domande e risposte possono essere prodotti anche da un piccolo modello GGUF che scarichi ed esegui localmente. In questa modalità il testo resta sul tuo dispositivo e non viene inviato da nessuna parte.
- **Elaborazione sul dispositivo:** estrazione del testo, OCR, indicizzazione full-text e semantica, sintesi vocale, riconoscimento vocale e inferenza di modelli locali vengono eseguite localmente sul tuo dispositivo. **Queste funzioni non caricano i tuoi documenti, le tue immagini né il tuo audio.**
- **Ricerca web:** è un interruttore separato. È disattivata per impostazione predefinita, funziona indipendentemente dalle funzioni di IA e può essere disattivata in qualsiasi momento. Quando è disattivata, domande e documenti non lasciano mai il tuo dispositivo per finalità di ricerca.

Puoi disattivare le funzioni di IA in qualsiasi momento; lettura, ricerca e ascolto offline continuano a funzionare.

## 5. Perché trattiamo le informazioni

Trattiamo le informazioni solo per: importare e mostrare i tuoi documenti; estrarre e impaginare il testo; consentirti di cercare, annotare e organizzare la libreria; eseguire l'OCR e la sintesi vocale che richiedi sul dispositivo; chiamare l'endpoint di IA che configuri; e mantenere l'App funzionante e sicura.

Non usiamo i tuoi documenti o la cronologia di lettura per addestrare modelli, profilarti o indirizzare pubblicità.

## 6. Terze parti che possono ricevere informazioni

| Destinatario | Riceve | Finalità |
|---|---|---|
| Il fornitore LLM che configuri | Il testo che invii per spiegazioni, riassunti o domande e risposte | L'elaborazione IA che richiedi |
| GitHub Pages / GitHub (sviluppatore) | Richieste di configurazione, testi legali e app consigliate (senza contenuto dei documenti) | Configurazione remota, distribuzione dei documenti e promozione delle app |
| Hugging Face / hf-mirror | Richieste di download di modelli vocali, di riconoscimento vocale, di embedding e LLM locali (senza contenuto dei documenti) | Distribuzione dei modelli per il dispositivo |
| Il motore di ricerca che raggiungi tramite la ricerca web (Google / Bing / DuckDuckGo) | La domanda che hai inviato, solo mentre la ricerca web è attiva | Recuperare i risultati esterni che hai richiesto |
| Apple (App Store) | Dati di acquisto e ricevuta per lo sblocco Pro una tantum | Elaborare il tuo pagamento |

Ciascun destinatario è soggetto alla propria informativa sulla privacy. Non vendiamo né affittiamo dati personali a nessuno.

## 7. Per quanto tempo conserviamo le informazioni

I tuoi documenti, indici, note, cache IA e impostazioni restano sul dispositivo finché non li elimini, non rimuovi il documento dalla libreria o non disinstalli l'App. Eliminare un documento dalla libreria rimuove la sua voce, il file originale e le voci dell'indice. La disinstallazione rimuove tutto definitivamente; non conserviamo copie e non possiamo recuperare nulla.

Il contenuto che invii al fornitore LLM configurato viene conservato secondo la politica di conservazione di quel fornitore. Le query di ricerca inviate tramite la ricerca web non vengono memorizzate da noi; viene usata solo una cache in memoria di breve durata sul tuo dispositivo.

## 8. Sicurezza

I tuoi dati sono memorizzati nella sandbox dell'App, protetti dalla sicurezza del dispositivo (codice di accesso, cifratura del disco). L'indirizzo e la chiave del LLM sono memorizzati in forma offuscata sul dispositivo e non vengono mai trasmessi a noi. Nessun metodo di conservazione è perfettamente sicuro: proteggi il dispositivo ed effettua backup.

## 9. Minori

L'App non è destinata ai minori. Non raccogliamo consapevolmente dati personali di minori al di sotto dell'età del consenso digitale prevista nella loro giurisdizione (13 anni negli Stati Uniti, 16 in gran parte del SEE e secondo le norme locali altrove). Se ritieni che un minore ci abbia fornito informazioni, contattaci e ti aiuteremo a rimuoverle.

## 10. I tuoi diritti

I tuoi diritti dipendono dal luogo in cui risiedi. Ovunque tu sia, puoi in qualsiasi momento: rifiutare o revocare i permessi facoltativi; eliminare documenti e i loro dati dall'App; smettere di usare le funzioni di IA; o inviarci una richiesta.

Poiché i tuoi dati sono locali, il modo più rapido per esercitare accesso, rettifica, portabilità o cancellazione è direttamente nell'App.

## 11. Modifiche a questa informativa

Possiamo aggiornare questa informativa. In tal caso modifichiamo la data sopra indicata e, per modifiche sostanziali, lo segnaliamo in questa pagina. Continuare a usare l'App dopo un aggiornamento significa accettare l'informativa revisionata.

## 12. Contatti

Domande e richieste sulla privacy: **13808875@qq.com**
Indirizzo postale: **中国河南省郑州市高新区科学大道银屏路正弘高新数码港熙园**
