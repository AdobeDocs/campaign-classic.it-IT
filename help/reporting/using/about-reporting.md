---
product: campaign
title: Introduzione al reporting
description: Scopri le funzioni di reporting di Campaign Classic v7 e trova le pagine comuni a Campaign v7 e v8
feature: Reporting, Monitoring
exl-id: 5c0f1a52-3d4e-4b7a-9a59-6f1b2c8d7e41
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 64e07f44352a5e0f6463e61cd3352c2193e553f3
workflow-type: tm+mt
source-wordcount: '616'
ht-degree: 6%
---
# Introduzione al reporting {#reporting-overview}

>[!NOTE]
>
>Nell’ambito della transizione da Campaign v7 a v8, il set di documentazione di Campaign Classic è stato razionalizzato e riorganizzato. Le funzioni comuni sono ora disponibili esclusivamente nel set di documentazione di Campaign v8. Per ulteriori informazioni sul reporting, consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target=_blank}.
>
>[![immagine](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}

Adobe Campaign consente di produrre statistiche sui dati del database con rapporti incorporati, analisi descrittive, rapporti personalizzati e cubi. La maggior parte di queste funzioni sono comuni a Campaign v7 e v8: sono documentate nella documentazione di Campaign v8. In questa pagina sono elencate. Presenta inoltre le caratteristiche specifiche di Campaign Classic v7.

## Generazione di rapporti in Campaign v7 e v8 {#v8-documentation}

* [Introduzione ai report](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}: gli strumenti di reporting e i report incorporati.
* [Rapporti incorporati](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports){target="_blank"}: come accedervi e [rapporti globali](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports){target="_blank"} e [rapporti di consegna](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"}.
* [Best practice per la generazione di rapporti](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/best-practices){target="_blank"}: analizza le tue esigenze e ottimizza la progettazione dei rapporti.
* [Analizzare le popolazioni](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"}: crea rapporti di analisi descrittivi con l&#39;assistente, gestiscili e gestisci i casi d&#39;uso.
* [Crea nuovi report](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/custom-reports){target="_blank"}: i passaggi chiave per creare un report personalizzato, quindi [crea un nuovo report](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/creating-new-reports/creating-a-new-report){target="_blank"}, raccogli dati, tabelle, grafici, layout, contenuto condizionale, funzionalità avanzate, proprietà, accesso e azioni.
* [Introduzione ai cubi](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes){target="_blank"}: creare cubi e indicatori e utilizzare tabelle pivot per esplorare i dati.

## Specifiche di reporting in Campaign v7 {#v7-specificities}

### Volumi {#volumes}

* Quando si utilizza il modulo Marketing Analytics, i dati di reporting non devono superare i 10 milioni di righe.
* I rapporti basati su cubi possono essere utilizzati solo come standard per volumi di dati inferiori a 5 milioni di righe di dati.

>[!CAUTION]
>
>**Marketing Analytics** è un modulo di Adobe Campaign. Deve essere installato nell’istanza in modo da poter utilizzare i cubi e le tabelle pivot.

### Percentuali di consegna e-mail {#delivery-rates}

In Campaign v7, il tasso di **successo** di una consegna e-mail si evolve come segue:

* Quando il messaggio viene inoltrato all&#39;MTA, la tariffa inizia al 100% e il registro è **Inviato**.
* Quando viene segnalato un mancato recapito permanente, la frequenza diminuisce e il registro è **Non riuscito**.
* Quando viene segnalato un mancato recapito temporaneo, la tariffa non cambia immediatamente e il registro è **Inviato**.
* Quando il nuovo tentativo di un mancato recapito temporaneo ha esito positivo, la frequenza non cambia e il registro è **Inviato**.
* Quando il nuovo tentativo non riesce, la frequenza diminuisce e il registro è **Non riuscito**.

In Campaign v8, il calcolo è diverso quando il feedback e-mail viene gestito dal servizio di feedback e-mail (EFS, Email Feedback Service). Ulteriori informazioni sono disponibili in [Percentuali di aggiornamento dei dati e di recapito delle e-mail](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports#data-freshness){target="_blank"}.

### Aggiornamento dei dati {#data-freshness}

In Campaign v7, la consegna viene eseguita sull’istanza Marketing, che consente un ritorno più rapido del feedback MTA. In Campaign v8, i registri di consegna vengono copiati dall’istanza di mid-sourcing all’istanza Marketing ogni ora e i contatori vengono aggiornati ogni 10 minuti.
