---
product: campaign
title: Importare ed esportare dati
description: Trova le pagine di Campaign v8 che descrivono le importazioni e le esportazioni e le informazioni specifiche per le distribuzioni on-premise e ibride
feature: Monitoring
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 2cbf3f2b-515c-4aef-80c7-b26a76d7f434
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 5%
---

# Importare ed esportare dati {#import-and-export-data}

Campaign ti consente di caricare dati dai file nel database ed estrarre dati da esso. È possibile eseguire processi one-shot con gli assistenti di importazione ed esportazione o automatizzarli nei flussi di lavoro.

>[!NOTE]
>
>Nell’ambito della transizione da Campaign v7 a v8, il set di documentazione di Campaign Classic è stato razionalizzato e riorganizzato. Le funzioni comuni sono ora disponibili esclusivamente nel set di documentazione di Campaign v8. Questa pagina elenca queste pagine e descrive le informazioni specifiche per le distribuzioni on-premise e ibride.
>
>[![immagine](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}

## Importare ed esportare nella documentazione di Campaign v8 {#v8-documentation}

* [Importa ed esporta dati](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"} (documentazione di Campaign v8): panoramica di tutte le pagine di importazione ed esportazione.
* [Utilizza gli assistenti per l&#39;importazione e l&#39;esportazione](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (documentazione di Campaign v8): configura un&#39;importazione o un&#39;esportazione passo dopo passo, mappa i campi, quadra i dati e gestisci gli errori.
* [Importa esempi](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-operations-samples){target="_blank"} (documentazione di Campaign v8): esempi generici per importare un elenco di destinatari, aggiungere nuovi record, aggiornare, inserire e arricchire dati.
* [Monitorare l&#39;esecuzione dei processi](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/monitoring-jobs-execution){target="_blank"} (documentazione di Campaign v8): tieni traccia dei processi di importazione ed esportazione, leggi i registri e i rifiuti e comprendi il loro stato.
* [Comprimi e crittografa file](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (documentazione di Campaign v8): comprimi e crittografa i file esportati, quindi decomprimi e decrittografa i file importati.
* [Best practice per il server SFTP](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (documentazione di Campaign v8): utilizza il server SFTP in modo sicuro e risolvi eventuali problemi di connessione.
* [Best practice per l&#39;importazione e l&#39;esportazione](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-export-best-practices){target="_blank"} (documentazione di Campaign v8): mantieni i dati coerenti ed evita errori comuni.

## Specifico per le distribuzioni on-premise e ibride {#on-premise-hybrid}

### Installare le utilità di compressione e crittografia {#install-utilities}

Se l’installazione di Adobe Campaign è on-premise, installa l’utility che desideri utilizzare (ad esempio GPG o GZIP) e le chiavi necessarie (chiave di crittografia) sul server applicazioni. Segui quindi i passaggi descritti in [Comprimere e crittografare i file](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (documentazione di Campaign v8).

### Configurare i comandi di pre-elaborazione {#preprocessing-commands}

Se si utilizza una distribuzione ibrida, è possibile configurare i comandi di pre-elaborazione utilizzati per decomprimere o decrittografare i file direttamente dal file di configurazione del server (serverConf.xml). [Scopri come configurare i comandi di pre-elaborazione nel file di configurazione del server](../../installation/using/the-server-configuration-file.md#preprocesscommand).

### Requisiti Pannelli di controllo Campaign {#control-panel}

Per gestire le chiavi GPG o monitorare l&#39;archiviazione del server SFTP con il Pannello di controllo Campaign, l&#39;istanza deve essere aggiornata con la [build GA più recente](../../rn/using/rn-overview.md). Scopri come controllare la versione in [questa sezione](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version).

Per decrittografare i file con una chiave generata nel Pannello di controllo Campaign, l’istanza deve essere ospitata anche su AWS. Per verificare se l’istanza è ospitata su AWS, segui i passaggi descritti in [questa sezione](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=it){target="_blank"}.

### Risolvere i problemi relativi all&#39;errore &quot;Impossibile risolvere il nome host&quot; {#resolve-host-name}

Quando un trasferimento di file non riesce e viene visualizzato l&#39;errore &quot;Impossibile risolvere il nome host&quot;, i registri di sessione e i controlli di inserisce nell&#39;elenco Consentiti di sono descritti nelle [best practice per il server SFTP](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (documentazione di Campaign v8). Inoltre, se puoi accedere al server Adobe Campaign, verifica quanto segue:

1. Verificare se il nome del server è stato aggiunto al server DNS locale.
1. In caso affermativo, esegui il seguente comando sul server Adobe Campaign per ottenere l’indirizzo IP:

   `nslookup <server domain name>`

   Questo conferma che il server FTP funziona e è raggiungibile dal server applicazioni Adobe Campaign.

1. Esegui i comandi tracert e telnet dal server Adobe Campaign al server SFTP per verificare l’eventuale presenza di problemi di connessione.
