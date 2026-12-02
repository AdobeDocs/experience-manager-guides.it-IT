---
title: Gestione di file e cartelle
description: Scopri come gestire file e cartelle in AEM Guides. Copiare e incollare, trascinare e rilasciare, eliminare, spostare file e cartelle in blocco e cercare contenuti DITA.
exl-id: e5b44286-7ac3-49e4-9e6f-7bc8ae2fc935
feature: Content Management
role: User
TQID: 'https://experienceleague.adobe.com/mI3V4UN3L9sHBCY89xOyOmR5UANb0Ko7Fg1CWi4Tkhc'
product_v2:
  - id: fae5e35a-80c9-4b94-9352-1a060a6aab1d
    internal-label: Experience Manager Guides
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: a3bd6397-2eb2-4908-a61c-226e26855dca
    internal-label: Publishing
  - id: ab01a588-7dea-43f2-a699-0b3f128465d6
    internal-label: Authoring
  - id: cb8c6a2a-3c38-4e40-867c-756f8c36bb0e
    internal-label: Configuration
  - id: 2afda568-c433-5cad-ab97-19b8847286b0
    internal-label: Content Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 042d1c46026ea8994a2b639f64b1dc2bde344cd4
workflow-type: tm+mt
source-wordcount: '3550'
ht-degree: 0%
---
# Gestione di file e cartelle {#id2116G0L08XA}

Questa sezione spiega come Adobe Experience Manager Guides gestisce le operazioni di base sui file, come copiare, incollare, trascinare e rilasciare ed eliminare i file. Sono possibili i seguenti scenari:

## Copiare e incollare file

**Se il file ha un nome di file leggibile**

- *Se il file con lo stesso nome non esiste nella cartella di destinazione*: viene creata una nuova copia del file a cui viene assegnato anche un UUID. In questo caso, il nome del file è uguale al nome del file originale.
- *Se il file con lo stesso nome esiste già nella cartella di destinazione*: viene creata una nuova copia del file con il suffisso \(come nomefile0.extension\). Al file appena creato viene assegnato anche un UUID.


**Se il nome file è basato su un modello UUID**

- *Se il file con lo stesso nome non esiste nella cartella di destinazione*: viene creata una nuova copia del file e viene assegnato un nuovo UUID nella nuova posizione. In questo caso, il nome del file è uguale a UUID.
- *Se il file con lo stesso nome esiste già nella cartella di destinazione*: viene creata una nuova copia del file e viene assegnato un nuovo UUID. Il nome del file è uguale all’UUID.

## Copiare e incollare cartelle

**Copia e incolla cartella nella stessa posizione**

- *La cartella contiene file con nomi di file leggibili dall&#39;utente*: viene creata una nuova copia della cartella con il suffisso \(ad esempio nomecartella0\). Ai file all’interno della cartella viene assegnato anche un nuovo UUID. Tuttavia, i nomi dei file non vengono modificati.

- *La cartella contiene file con nomi di file basati su un modello UUID*: viene creata una nuova copia della cartella con il suffisso \(ad esempio nomecartella0\). Un nuovo UUID viene inoltre assegnato a tutti i file all’interno della nuova cartella. Anche i nomi dei file vengono modificati; i nomi dei file sono gli stessi del nuovo UUID.


**Copia e incolla cartella in un percorso diverso**

- *La cartella contiene file con nomi di file leggibili dall&#39;utente*: viene creata una nuova copia della cartella e viene assegnato un nuovo UUID a tutti i file all&#39;interno della cartella nel nuovo percorso. In questo caso, non vi è alcuna modifica nei nomi delle cartelle o dei file.

- *La cartella contiene file con nomi di file basati su un modello UUID*: viene creata una nuova copia della cartella con lo stesso nome della cartella originale. Un nuovo UUID viene inoltre assegnato a tutti i file all’interno della nuova cartella. Anche i nomi dei file vengono modificati; i nomi dei file sono gli stessi del nuovo UUID.

**Messaggio di successo e notifica**

L’operazione di copia e incolla per le cartelle nell’interfaccia utente di Assets viene eseguita in background in modo asincrono, consentendo di continuare a lavorare mentre il sistema elabora la richiesta. Viene visualizzato un messaggio pop-up per indicare che il processo è stato avviato.

![](images/copy-folders-success-popup.png){width="350"}

Una volta completata l&#39;operazione, viene attivata una notifica di esito positivo o negativo per indicare se l&#39;operazione è riuscita o meno.

![](images/copy-folders-success-notification.png){width="650"}


## Trascinare i file

**Trascinare con nomi di file leggibili**

- *Trascinare nella stessa posizione*: sono disponibili le opzioni per **Sovrascrivere i file esistenti\(s\)**, **Mantenere entrambi i file\(s\)**.

  ![](images/uuid-human-readable-drag-drop-same-location.PNG){width="650" align="center"}

  Se si sceglie l&#39;opzione **Sovrascrivi file esistenti\(s\)**, il file caricato sostituisce la versione di lavoro corrente del file esistente nel percorso originale. L’UUID non viene creato o modificato.

  Se si sceglie l&#39;opzione **Mantieni entrambi i file\(s\)**, viene creata una nuova copia del file con il suffisso \(come nomefile0.extension\). Al file appena copiato viene assegnato anche un nuovo UUID.

  >[!NOTE]
  >
  ><i>Nota: verrà creata una nuova versione per il file caricato.</i> Il messaggio viene visualizzato quando l&#39;amministratore abilita la funzionalità **Crea nuova versione per file caricato (create.ver.new.content)**. Quando questa funzione è abilitata, viene creata una nuova versione per il file caricato. Per ulteriori informazioni, vedere la sezione [Crea nuova versione per il file caricato](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) nell&#39;articolo Gestione delle versioni.


  Se un file è già stato estratto per essere modificato da un altro utente e si tenta di caricare e sovrascrivere il file esistente, il file non riesce e viene visualizzato un errore.

  >[!NOTE]
  >
  >La funzionalità **Sovrascrivi file estratto al caricamento** deve essere disabilitata dall&#39;amministratore. Se questa funzionalità è attivata, è possibile sovrascrivere i file estratti. Se la funzionalità non è abilitata, non è possibile sovrascrivere un file estratto. Per ulteriori dettagli, visualizzare la sezione [Sovrascrivi file estratto al caricamento](../install-conf-guide/version-management.md#overwrite-checked-out-file-on-upload) nell&#39;articolo sulla gestione delle versioni.


- *Trascina i file in un percorso diverso*: viene creata una nuova copia del file e viene assegnato un nuovo UUID nella nuova posizione. In questo caso, il nome del file è uguale al nome del file originale.


**Trascinare i nomi di file in base a un modello UUID**

*Trascinare il file nella stessa posizione*: sono disponibili le opzioni per **Sovrascrivere i file esistenti\(s\)**.

![](images/uuid-drag-drop-same-location.PNG){width="650" align="center"}

Quando il file viene sovrascritto, il nome o l’UUID del file non vengono modificati.

><i>Nota: verrà creata una nuova versione per il file caricato.</i> Il messaggio viene visualizzato quando l&#39;amministratore abilita la funzionalità **Crea nuova versione per file caricato (create.ver.new.content)**. Quando questa funzione è abilitata, viene creata una nuova versione per il file caricato. Per ulteriori informazioni, vedere la sezione [Crea nuova versione per il file caricato](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) nell&#39;articolo Gestione delle versioni.


*Trascina e rilascia il file in una posizione diversa*: sono disponibili le opzioni per **Sovrascrivi file esistenti\(s\)**, **Sposta file\(s\) in una nuova posizione**.

![](images/uuid-drag-drop-different-location.PNG){width="650" align="center"}

Se si sceglie l&#39;opzione **Sovrascrivi file esistenti\(s\)**, il file caricato sostituisce il file esistente nel percorso originale. L’UUID non viene creato o modificato.

Se si sceglie l&#39;opzione **Sposta file\(s\) nel nuovo percorso**, il file esistente viene spostato nel percorso corrente e quindi sovrascritto con il file caricato. Lo spostamento di un file nella nuova posizione non interrompe i riferimenti esistenti da o verso il file.

><i>Nota: verrà creata una nuova versione per il file caricato.</i> Il messaggio viene visualizzato quando l&#39;amministratore abilita la funzionalità **Crea nuova versione per file caricato (create.ver.new.content)**. Quando questa funzione è abilitata, viene creata una nuova versione per il file caricato. Per ulteriori informazioni, vedere la sezione [Crea nuova versione per il file caricato](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) nell&#39;articolo Gestione delle versioni.

## Spostare i file in blocco {#move-files-bulk}

Experience Manager Guides viene fornito con Bulk Move Tool che consente all’amministratore di spostare una cartella con un numero elevato di file da una posizione all’altra. Questo strumento consente di spostare facilmente i file all&#39;interno di una o più cartelle in una cartella diversa nell&#39;archivio di Adobe Experience Manager. Una delle caratteristiche principali di questo strumento è che non solo sposta un numero elevato di file, ma mantiene anche i riferimenti a e dai file che vengono spostati. È possibile modificare il numero di file che è possibile spostare in batch senza ostacolare le attività di creazione e pubblicazione.

>[!NOTE]
>
> Lo strumento Sposta in blocco funziona solo a livello di cartella. Se desideri spostare singoli file argomento o mappa, utilizza lo strumento di spostamento normale dall’interfaccia utente Assets di Adobe Experience Manager.

Di seguito sono riportate alcune delle funzioni fornite dallo strumento Spostamento in blocco:

- È possibile modificare il numero di file da elaborare in ogni batch. Questo potrebbe richiedere l’esecuzione di alcuni test prima di arrivare a un numero ottimale che il sistema può gestire facilmente.
- I servizi di authoring e pubblicazione vengono eseguiti senza interruzioni dall&#39;operazione di spostamento.
- Assicurare il controllo completo dell&#39;intervallo di tempo tra i successivi processi batch \(esecuzione di\). Questo intervallo di tempo assicura che l&#39;operazione di post-elaborazione venga completata prima di avviare il successivo batch di file.

- Gestione automatica delle cartelle con lo stesso nome. Questa funzione assicura che le cartelle che vengono spostate con lo stesso nome non vengano sovrascritte.

- Gestione automatica dei riferimenti ai file che vengono spostati.


Prima di eseguire il processo batch, è necessario considerare i punti seguenti:

- Se si prevede di spostare gli argomenti attualmente in revisione, è necessario chiudere il processo di revisione su tutti questi argomenti prima di spostarli. Se non si chiude l&#39;attività di revisione, il processo di revisione verrà interrotto.
- È necessario eseguire una sola operazione di spostamento in blocco sul sistema in qualsiasi momento. In questo modo si garantisce la corretta gestione dei riferimenti da e verso gli argomenti spostati.


Per spostare i file in blocco, effettuare le seguenti operazioni:

1. Select il logo Adobe Experience Manager nella parte superiore e scegli **Strumenti**.
1. **Guide** di Select dall&#39;elenco degli strumenti.
1. Select il riquadro dello strumento **Spostamento in blocco**.
1. La pagina Bulk Move Tool (Strumento Spostamento di massa) viene visualizzata in base alla configurazione. Fornisci i seguenti dettagli nella pagina dello strumento **Sposta in blocco**:

   <details>

   <summary> Cloud Services e file system basato su UUID on-premise </summary>

   ![](images/bulk-move-tool-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > Seleziona <img src="images/info-icon.svg" width="25"> vicino a qualsiasi campo per visualizzare ulteriori dettagli.


   - **Aggiungi suffisso alle cartelle duplicate**: se stai spostando cartelle con lo stesso nome, devi selezionare questa opzione. Nella schermata precedente, ad esempio, il percorso **Source** contiene il nome delle cartelle da spostare. La cartella denominata topic esiste in due posizioni diverse, test-A e test-B. Quando selezioni questa opzione, le cartelle verranno spostate correttamente. La prima cartella spostata sarà denominata topic, mentre la seconda sarà denominata topic0. L&#39;operazione di spostamento aggiunge un suffisso nelle serie sequenziali \(0, 1, 2 e così via\) alle cartelle con lo stesso nome.

     Se si spostano cartelle con lo stesso nome senza selezionare questa opzione, l&#39;operazione verrà interrotta con un messaggio.

   - **Percorso/i Source\**: specificare il percorso delle cartelle da spostare.

     - **Sfoglia cartella** di Select  <img src="images/browse-folder-icon.svg" width="25"> per aprire la finestra di dialogo **Percorso Select**. Select le cartelle da spostare e scegliere **Select** per completare la procedura. Puoi selezionare più cartelle posizionate in posizioni diverse nel browser percorsi. Il percorso delle cartelle selezionate verrà mantenuto, consentendo di esaminarle o modificarle facilmente quando si riapre la finestra di dialogo.

     - È inoltre possibile digitare o copiare e incollare il percorso di origine. Premi Invio per aggiungere la cartella all’elenco.

       Le cartelle selezionate vengono elencate insieme al relativo percorso. Passa il puntatore del mouse sul tag della cartella per visualizzare il percorso completo.
     - È inoltre possibile rimuovere qualsiasi cartella selezionando **Rimuovi** <img src="images/remove-folder.svg" width="25"> vicino alla cartella.


   - **Percorso di destinazione**: specificare il percorso in cui spostare le cartelle di origine.

     - **Sfoglia cartella** di Select <img src="images/browse-folder-icon.svg" width="25"> per aprire la finestra di dialogo Sfoglia file. Select il percorso in cui si desidera spostare le cartelle di origine. e scegliere Select per completare il processo.
     - È inoltre possibile digitare o copiare e incollare il percorso di destinazione.

     La cartella selezionata viene visualizzata insieme al relativo percorso nella casella di testo.


   - Select **Spostamento in blocco**.

     Il sistema inizia lo spostamento dei file dal percorso di origine a quello di destinazione. Al termine del processo, a destra della pagina viene visualizzato un riepilogo del processo di spostamento.

     ![](images/bulk-move-summary-uuid.png){width="650" align="center"}

   </details>

   <details>

   <summary> File system locale non basato su UUID </summary>

   ![](images/bulk-move-tool-non-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > Seleziona <img src="images/info-icon.svg" width="25"> vicino a qualsiasi campo per visualizzare ulteriori dettagli.

   - **Dimensione batch**: specificare il numero di file da spostare in un singolo batch. I valori predefiniti per 50 file.
   - **Intervallo di sospensione (secondi)**: specificare il tempo di attesa in secondi del processo prima di avviare il batch successivo. Durante questo intervallo di sospensione, il sistema corregge i riferimenti ai file spostati e da essi. L&#39;intervallo di sospensione predefinito è di 60 secondi.


   - **Aggiungi suffisso alle cartelle duplicate**: se stai spostando cartelle con lo stesso nome, devi selezionare questa opzione. Nella schermata precedente, ad esempio, il **percorso Source** contiene il nome delle cartelle da spostare. La cartella denominata topic esiste in due posizioni diverse, test-A e test-B. Quando selezioni questa opzione, le cartelle verranno spostate correttamente. La prima cartella spostata sarà denominata topic, mentre la seconda sarà denominata topic0. L&#39;operazione di spostamento aggiunge un suffisso nelle serie sequenziali \(0, 1, 2 e così via\) alle cartelle con lo stesso nome.

     Se si spostano cartelle con lo stesso nome senza selezionare questa opzione, l&#39;operazione verrà interrotta con un messaggio.

   - **Aggiorna i riferimenti dei file estratti**: se si spostano cartelle contenenti file estratti, è consigliabile selezionare questa opzione. Se si seleziona questa opzione, tutti i file estratti verranno salvati e archiviati con una nuova revisione. Questa nuova revisione viene quindi spostata nel percorso di destinazione.

     Se non si seleziona questa opzione, i file estratti vengono spostati nella cartella di destinazione con lo stesso stato estratto. Tuttavia, potrebbe verificarsi una perdita di dati in questo processo in movimento.


   - **Percorso/i Source\**: specificare il percorso delle cartelle da spostare.

     - **Sfoglia cartella** di Select  <img src="images/browse-folder-icon.svg" width="25"> per aprire la finestra di dialogo **Percorso Select**. Select le cartelle da spostare e scegliere **Select** per completare la procedura. Puoi selezionare più cartelle posizionate in posizioni diverse nel browser percorsi. Il percorso delle cartelle selezionate verrà mantenuto, consentendo di esaminarle o modificarle facilmente quando si riapre la finestra di dialogo.

     - È inoltre possibile digitare o copiare e incollare il percorso di origine. Premi Invio per aggiungere la cartella all’elenco.

       Le cartelle selezionate vengono elencate insieme al relativo percorso. Passa il puntatore del mouse sul tag della cartella per visualizzare il percorso completo.
     - È inoltre possibile rimuovere qualsiasi cartella selezionando **Rimuovi** <img src="images/remove-folder.svg" width="25"> vicino alla cartella.


   - **Percorso di destinazione**: specificare il percorso in cui spostare le cartelle di origine.

     - **Sfoglia cartella** di Select <img src="images/browse-folder-icon.svg" width="25"> per aprire la finestra di dialogo Sfoglia file. Select il percorso in cui si desidera spostare le cartelle di origine. e scegliere Select per completare il processo.
     - È inoltre possibile digitare o copiare e incollare il percorso di destinazione.

       La cartella selezionata viene visualizzata insieme al relativo percorso nella casella di testo.

   - Select **Spostamento in blocco**.

     Il sistema inizia lo spostamento dei file dal percorso di origine a quello di destinazione. Al termine del processo, a destra della pagina viene visualizzato un riepilogo del processo di spostamento.
     ![](images/bulk-move-summary-non-uuid.png){width="650" align="center"}
</details>

## Cerca contenuto DITA

Per impostazione predefinita, Adobe Experience Manager non riconosce il contenuto DITA, pertanto non fornisce alcun meccanismo per eseguire ricerche nel contenuto DITA all&#39;interno del relativo archivio. Experience Manager Guides aggiunge un livello sopra Adobe Experience Manager, che consente a Adobe Experience Manager di comprendere ed elaborare il contenuto DITA. La funzione Cerca contenuto DITA in Experience Manager Guides consente di cercare contenuto DITA all&#39;interno dell&#39;archivio Adobe Experience Manager.

>[!NOTE]
>
>L&#39;amministratore di sistema può configurare il componente di ricerca **Elemento DITA** e quindi utilizzare la funzionalità dall&#39;interfaccia utente di Adobe Experience Manager Assets. Per ulteriori dettagli, vedere la sezione *Aggiungere il componente di ricerca degli elementi DITA nell&#39;interfaccia utente di Assets* in Installare e configurare Adobe Experience Manager Guides as a Cloud Service.

Utilizzando la funzione di ricerca, potete effettuare le seguenti operazioni:

- Cercare contenuto DITA in base a un valore di elemento, ad esempio `author`= xml
- Cerca contenuto DITA in base a un valore di attributo, ad esempio `@platform`= windows
- Utilizzare una combinazione di elemento DITA e valore di attributo, ad esempio `author`= xml `AND` `@platform`= windows

Per cercare contenuto DITA nell&#39;archivio Adobe Experience Manager, effettuare le seguenti operazioni:

1. Apri l’interfaccia utente di Assets.

1. Nella barra a sinistra, seleziona **Filtri**.

   ![](images/left-rail-filter.png){width="450" align="center"}

   Le opzioni di filtro del contenuto sono visualizzate nella barra a sinistra. È inoltre disponibile l&#39;opzione di filtro Elemento DITA, utilizzata per filtrare il contenuto DITA.

   ![](images/dita-element-search.png){width="450" align="center"}

1. *\(Facoltativo\)* Nel campo **Directory di ricerca di Select**, cercare il percorso in cui si desidera eseguire la ricerca.

1. Nel filtro **Elemento DITA**, specificare **Nome elemento**, **Attributo** e un valore che si desidera cercare. Ad esempio, per cercare documenti con l&#39;elemento `author` di `@type` creatore, è necessario fornire le informazioni come mostrato nella schermata seguente:

   ![](images/search-params.png){width="650" align="center"}

   I criteri di ricerca immessi nel filtro **Elemento DITA** sono visualizzati nella parte superiore della barra di ricerca. I file corrispondenti ai criteri di ricerca sono visualizzati nell&#39;area **Risultati ricerca**.

   Quando si specificano i criteri di ricerca, prendere in considerazione i punti seguenti:

   - Per cercare una frase esatta, immetti la frase nel campo Valore tra virgolette `"`ricerca frase`"`.
   - È possibile aggiungere fino a 3 criteri di ricerca di elementi DITA.
   - Se specifichi più criteri di ricerca, tutti verranno combinati utilizzando la logica AND.
   - Non è possibile utilizzare caratteri jolly nei criteri di ricerca. Ad esempio, per cercare la piattaforma \(attribute\) con il valore di Windows, non è possibile specificare \*form o Windo?s.

**Filtro stato estrazione nella ricerca**

Oltre al filtro Elemento DITA, Experience Manager Guides consente di cercare contenuto in base al relativo stato di estrazione. Questa opzione è utile quando si desidera filtrare rapidamente i file attualmente estratti dall&#39;utente e archiviarli nuovamente.

Per cercare i file in base al loro stato di estrazione, effettuare le seguenti operazioni:

1. Apri l’interfaccia utente di Assets.

1. Filtro **Filtro** Select nella barra a sinistra.
1. Immetti la parola chiave da cercare nella barra di ricerca.
1. Applica i filtri richiesti dalla barra a sinistra.

   Ad esempio, è possibile applicare il filtro **Stato estrazione** per visualizzare gli argomenti estratti o archiviati. È possibile perfezionare ulteriormente l&#39;elenco scegliendo l&#39;utente o il gruppo dall&#39;elenco Estratto da.

   Viene visualizzato il risultato della ricerca.


## Elimina file

L&#39;eliminazione dei file dal repository di Adobe Experience Manager è una funzionalità limitata controllata dall&#39;amministratore di sistema. In base alle configurazioni, l’eliminazione dei file potrebbe essere soggetta a restrizioni se:

- Ritirato
- Hanno riferimenti in entrata o in uscita

È inoltre possibile eliminare i file solo se si appartiene a un gruppo di utenti specifico che dispone dei privilegi per eliminare i file.

>[!NOTE]
>
> Per ulteriori dettagli sulle configurazioni di gestione dei file, visualizzare *Impedisci l&#39;eliminazione dei file estratti* e *Impedisci l&#39;eliminazione dei file di riferimento* nelle sezioni Installa e configura Adobe Experience Manager Guides as a Cloud Service.

Se l&#39;amministratore ha concesso l&#39;autorizzazione di eliminazione file a tutti gli utenti, quando si eliminano file contenenti riferimenti viene visualizzato il seguente messaggio:

![](images/allow_unsafe_delete-force-delete.PNG){width="650" align="center"}

In questo scenario, è possibile eliminare forzatamente i file senza rimuovere i riferimenti in entrata o in uscita dai file.

Se le autorizzazioni di eliminazione sono assegnate a un gruppo di utenti specifico, verrà visualizzato anche il messaggio precedente per gli utenti appartenenti a tale gruppo. Tuttavia, per gli altri utenti, viene visualizzato il seguente messaggio:

![](images/allow_unsafe_delete_for_delete_assets_group.PNG){width="650" align="center"}

In questo scenario, agli utenti non sarà consentito eliminare i file finché non saranno stati rimossi tutti i riferimenti in entrata e in uscita.

## Utilizzare file multimediali e altri file non DITA

I file non DITA, ad esempio immagini, file multimediali, file ZIP, PDF e DOCX, sono parte integrante del contenuto. Durante il caricamento e la gestione dei contenuti, potrebbe essere necessario fare riferimento anche alle versioni precedenti di questi file.

Adobe Experience Manager Guides consente di visualizzare in anteprima i file non DITA, visualizzarne la cronologia delle versioni e gestire le etichette di versione. Puoi utilizzare le etichette di versione per identificare versioni specifiche dei file per le versioni di contenuto e la gestione delle linee di base.

È possibile gestire le versioni dei file non DITA tramite l&#39;interfaccia utente di Assets o direttamente dall&#39;editor.

### Utilizzo dell’editor

Puoi aprire i file non DITA direttamente nell’editor per visualizzarne l’anteprima del contenuto e gestirne le versioni senza passare all’interfaccia utente di Assets.

>[!NOTE]
>
> I file non DITA come immagini, file multimediali, file ZIP, PDF e DOCX vengono aperti in modalità non modificabile nell&#39;editor. Puoi visualizzarne le versioni e gestirne le etichette di versione, ma non puoi modificarne il contenuto direttamente dall’editor.


Per visualizzare e gestire la cronologia delle versioni e le etichette di un file non DITA, effettuare le operazioni riportate di seguito.

1. Aprire **Editor** e passare al file non DITA richiesto in Esplora risorse.
2. Fare doppio clic sul file per aprirlo nell&#39;editor.

   Il file viene aperto in una nuova scheda e ne viene visualizzata l&#39;anteprima.

   >[!NOTE]
   >
   > Per i file che non possono essere sottoposti a rendering, nell&#39;editor viene visualizzata una miniatura o una rappresentazione disponibile. Se un’anteprima non è disponibile, viene visualizzato un messaggio segnaposto appropriato.

   Le informazioni sulla versione corrente del file selezionato vengono visualizzate nella [Barra degli strumenti](./web-editor-toolbar.md).

   ![](images/version-management-non-dita-files-editor.png){width="650" align="center"}

3. Select il menu a discesa **Menu** nella barra degli strumenti e scegliere una delle opzioni seguenti:

   - **Cronologia versioni**: apre la finestra di dialogo Cronologia versioni, in cui è possibile visualizzare le versioni disponibili del file, insieme alle etichette e ai commenti associati. Puoi confrontare le versioni e ripristinare una versione precedente.

   - **Etichetta versione**: apre la finestra di dialogo Etichetta versione, in cui è possibile selezionare una versione dal menu a discesa e visualizzarne le etichette associate. Puoi aggiungere o aggiornare le etichette di versione utilizzando le opzioni disponibili. La finestra di dialogo visualizza anche un’anteprima della versione del file selezionata, se disponibile.

   Per ulteriori informazioni, vedere le sezioni Cronologia versioni ed Etichette versioni nella [Barra degli strumenti nell&#39;Editor](./web-editor-toolbar.md#menu-dropdown).

4. Apporta le modifiche necessarie alle etichette di versione o controlla le informazioni sulla versione.

### Utilizzo dell’interfaccia utente di Assets

Per visualizzare la cronologia delle versioni di un file non DITA, effettuare le seguenti operazioni:

1. Accedi al file nell&#39;**interfaccia utente di Assets**.
1. Select il file per il quale si desidera visualizzare la cronologia delle versioni.
1. Nella barra a sinistra, seleziona **Cronologia versioni** e quindi una versione.
1. In Cronologia versioni è inoltre possibile visualizzare le miniature delle diverse versioni.

   Ad esempio, l’opzione di gestione delle versioni disponibile per un file di immagine viene visualizzata come segue:

   ![](images/media-version-history-icon.png){align="center"}

   Analogamente, l’opzione di gestione delle versioni per un file PDF viene visualizzata come segue:

   ![](images/pdf-version-management.png){align="center"}

1. Tra le versioni elencate, selezionare quella che si desidera utilizzare come versione di base e selezionare **Anteprima versione**. L&#39;anteprima della versione selezionata viene visualizzata nella finestra Anteprima versione.

   ![](images/media-version-preview.png){width="650" align="center"}

È inoltre possibile gestire le etichette di versione del file dal pannello Cronologia versioni.





**Argomento padre:**&#x200B;[&#x200B; Gestisci contenuto](authoring.md)
