# Odoo Work Planner 1.0

Applicazione locale, indipendente e non ufficiale per preparare i CSV mensili del Timesheet Odoo e di un calendario Smart Working compatibile. Gestisce un dipendente, un progetto e un task per configurazione.

## Prima configurazione

1. Apri `index.html` con Chrome o Edge su Windows. Puoi usarlo offline con un doppio clic.
2. In Odoo seleziona **una tua registrazione Timesheet** con progetto e task ordinari. Da **Azioni → Esporta** attiva l’opzione per un’esportazione compatibile con l’importazione e scegli il formato CSV.
3. Includi gli External ID delle relazioni dipendente, progetto e task. Aggiungi descrizione, ore, progetto e task leggibili. L’intestazione del tracciato di riferimento è riportata qui sotto. Il lettore riconosce le colonne dal nome e ignora l’ID e la data della registrazione di origine.
4. Scegli **Carica CSV Odoo**. Controlla le etichette, la descrizione (predefinita `/`), le ore ordinarie e la modalità di lavoro. Gli identificativi completi sono consultabili e modificabili nelle impostazioni. Se le ore mancano o sono inutilizzabili, la proposta è 8. La modalità iniziale è **In sede**. Salva il profilo.

```csv
id,date,name,project_id,unit_amount,task_id,employee_id/id,project_id/id,task_id/id
```

Usa un CSV UTF-8 a virgole, con una sola registrazione e tutti e tre gli identificativi relazionali valorizzati. Sono ammessi BOM, LF o CRLF, campi quotati, virgole, a capo, doppi apici escapati e testo Unicode.

## Preparare il mese

- Scegli mese e anno tramite il selettore accanto alle frecce. Ogni giorno feriale propone ore e modalità ordinarie. Verifica le proposte prima di rendicontarle.
- Apri una data e indica le **ore effettivamente lavorate**. Zero indica un’assenza completa, un valore inferiore all’ordinario indica una riduzione. Inserisci da 0 a 24 ore con al massimo due decimali. Per un permesso di due ore su otto, inserisci **6**.
- Scegli separatamente sede, SW intero, mattina o pomeriggio. Verifica la fascia SW anche quando hai lavorato meno ore. Usa le due esclusioni per saltare nel singolo CSV i giorni già registrati. **Ripristina proposta** rimuove tutte le variazioni di quella data.
- Sabato, domenica e festività nazionali italiane partono da zero ore. Il calendario calcola Pasqua e Pasquetta e include il 4 ottobre dal 2026. Puoi registrare lavoro in un festivo oppure azzerare le ore per il patrono o una chiusura aziendale.
- Il riepilogo sopra il calendario considera tutto il mese. Le ore di assenza sommano le riduzioni rispetto all’orario ordinario dei soli giorni lavorativi previsti. Ogni giorno SW con ore positive conta una volta nella fascia scelta.
- Nei due riquadri scegli periodi indipendenti, con estremi inclusi nel mese. Il **Timesheet** arriva al massimo alla data odierna del dispositivo.
- In **Impostazioni**, l’opzione **Smart Working: solo da oggi in avanti** è attiva per impostazione predefinita, anche per i profili già salvati. Nel mese corrente puoi esportare da oggi incluso, nei mesi futuri puoi scegliere tutto il mese. Per i mesi passati il download SW è disabilitato. Il calendario continua a mostrare tutte le giornate pianificate. Nell’installazione Odoo collaudata il modulo SW vieta sia l’inserimento sia la modifica delle giornate passate. Se la tua installazione le consente, disattiva l’opzione e salva per rendere nuovamente selezionabile l’intero mese, anche passato. La scelta viene conservata nel browser.
- Controlla righe e ore prima di confermare ogni download. Nel riquadro SW le ore sono equivalenti convenzionali delle fasce (orario ordinario intero o dimezzato). Il file trasmette solo la durata testuale.

## I due file per Odoo

Entrambi usano virgole, escaping CSV standard, righe CRLF e UTF-8 con BOM. Per esempio, per novembre 2026 i nomi sono `Timesheet_2026-11.csv` e `Smart_Working_2026-11.csv`.

| File | Intestazione esatta | Righe incluse |
| --- | --- | --- |
| Timesheet | `id,date,name,unit_amount,employee_id/id,project_id/id,task_id/id` | Una per data inclusa con ore positive, descrizione, ore decimali con punto e tre riferimenti relazionali originali. |
| Smart Working | `id,Giorno,Durata` | Una per data SW inclusa con ore positive. I tre valori ammessi sono `SW`, `SW ½ mattina` e `SW ½ pomeriggio`. |

Le date hanno formato `YYYY-MM-DD`. Il tracciato SW si riferisce all’installazione compatibile collaudata. **Importa con il tuo account Odoo, corrispondente al dipendente configurato.** In quell’installazione dipendente e reparto vengono assegnati in base all’account.

### Identità dei record e correzioni

L’External ID Timesheet unisce `owp_ts_`, dipendente, progetto, task e data `YYYYMMDD`. Quello SW unisce `owp_sw_`, dipendente e data. I componenti sono separati da underscore. Per gli ID standard `__export__.<modello>_<numero>_<suffisso>` si conserva il numero del record per il modello atteso (`hr_employee`, `project_project`, `project_task`). Per gli altri si usa `x` seguito da due cifre esadecimali minuscole per ciascun byte UTF-8 dell’intera stringa. Esempi fittizi sono `owp_ts_101_202_303_20270111` e `owp_sw_101_20270111`. Ore, descrizione e durata possono cambiare mantenendo lo stesso ID.

Odoo aggiorna i record quando ritrova lo stesso External ID. Prima del download verifica le sovrapposizioni con record manuali, di altri profili, di altri CSV o dei collaudi con prefissi precedenti. L’app non legge Odoo e il download non segna le date come importate.

Passando a zero ore o da SW a In sede, la riga omessa resta in Odoo. Cambiando progetto/task si genera un nuovo ID Timesheet e il record precedente resta presente. Correggi o rimuovi il vecchio Timesheet o usa **Annulla giornata** per lo Smart Working in Odoo.

## Dati locali e limiti

HTML, CSS e JavaScript nativi sono contenuti in `index.html`. Il calendario calcola le proposte dal profilo e applica le variazioni per data. I due filtri selezionano le righe per i rispettivi CSV, generati in memoria dal browser. L’app funziona senza installazione, server o richieste di rete.

Il browser conserva profilo e variazioni in LocalStorage. Il CSV iniziale non viene memorizzato. Riapri lo stesso file, nello stesso percorso e profilo browser. Conservazione e accesso dipendono dalle impostazioni locali. In caso di errore di salvataggio, leggi l’avviso prima di chiudere. La sostituzione di dipendente, progetto o task richiede conferma e azzera le variazioni di tutti i mesi. **Impostazioni → Azzera dati locali** elimina profilo e variazioni dopo conferma.

Conserva i CSV sul dispositivo e importali direttamente in Odoo. Contengono riferimenti personali. Evita la condivisione e l’apertura non necessaria in fogli di calcolo, che possono interpretare il testo libero come formula. Mantieni dati ed esportazioni fuori da Git. Questa versione supporta una sola coppia progetto/task e l’uso per il proprio account.

## Verifiche

| Criteri | Esito | Prova |
| --- | --- | --- |
| AC01–02 | PASS locale | Apertura diretta in Edge offline, ispezione della schermata a 1366 × 768, zero richieste HTTP(S). Importazione di CSV sintetici con Unicode, virgole, virgolette e a capo. Rifiuto di profili multipli, riferimenti mancanti e campi malformati. Riapertura del file, cambio profilo, azzeramento e segnalazione del salvataggio fallito. |
| AC03–04 | PASS locale | Novembre e dicembre 2026 danno entrambi 21 giorni e 168 ore. A novembre un’assenza e due ore di permesso portano a 20 righe e 158 ore. Verificati febbraio bisestile, Pasquetta 2027, 4 ottobre, festività nel weekend, lavoro festivo, ripristino, tre fasce SW ed esclusioni separate. |
| AC05–07 | PASS locale | Periodi indipendenti e limiti verificati con data di prova 13/12/2026. Controllati i due file scaricati, inclusi BOM, CRLF, escaping, valori e ID. Verificate la stabilità delle chiavi, la conferma prima del download e le indicazioni sui record preesistenti. |
| AC08 | PASS locale | Controllati file consegnati, esclusioni Git, licenza e stato del repository. |
| AC09 | Importazioni confermate in Odoo | Il proprietario ha confermato il corretto funzionamento delle importazioni Timesheet e Smart Working, inclusa la codifica UTF-8 con BOM. |
| Filtro SW da oggi | PASS locale in Edge | Verificati il valore iniziale sui profili nuovi e precedenti, le date nei download con filtro attivo e disattivo, i mesi passati e futuri e la persistenza dopo la riapertura. |

### Collaudo del proprietario

1. Seleziona un piccolo intervallo con righe effettivamente da registrare. Controlla le presenze già in Odoo ed escludi le sovrapposizioni prima di scaricare.
2. Con il tuo account, apri l’importazione del modulo corrispondente. Controlla mapping, separatore ed **Encoding UTF-8**, anche in presenza del BOM. Verifica le tre durate SW, in particolare che `½` sia leggibile. Se compare `Â½`, seleziona manualmente UTF-8.
3. Esegui **TEST** prima di **IMPORT** per ogni file. Dopo la prima importazione autorizzata controlla righe, ore, date e dipendente. Reimporta con gli stessi ID e verifica che il numero di record resti invariato e che eventuali modifiche di descrizione, ore o durata aggiornino le righe previste.
