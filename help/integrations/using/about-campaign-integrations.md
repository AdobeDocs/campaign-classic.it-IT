---
product: campaign
title: Informazioni sulle integrazioni di Campaign
description: Usa altre soluzioni Adobe e combina le loro diverse funzionalità con Campaign
feature: Overview
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: ceb584da-bc97-4b71-9499-59df5e6d10c3
TQID: 'https://experienceleague.adobe.com/PUFoWjnwax8oHM3dH-FJDH7b26p4qNBMaJfm2qWGNz0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 503b0c03759c7ca69626252699555a1c7724c324
workflow-type: tm+mt
source-wordcount: '921'
ht-degree: 4%
---
# Guida introduttiva alle integrazioni Adobe Campaign {#about-campaign-integrations}

[!DNL Adobe CX Enterprise] è un set completo di soluzioni integrate di altissimo livello, basate su una piattaforma di dati comune con un set comune di potenti soluzioni e app.

Ulteriori informazioni sulle integrazioni funzionali disponibili tra le soluzioni Adobe Campaign e [!DNL CX Enterprise] in [questa pagina](https://experienceleague.adobe.com/en/docs/core-services/interface/administration/integrations){_blank}.

L&#39;elenco completo delle soluzioni e dei servizi delle app Adobe che possono essere integrati con Adobe Campaign, insieme alla relativa documentazione, è disponibile in [questa sezione](#experience-cloud-integrations).

>[!NOTE]
>
>Nell’ambito della transizione da Campaign v7 a v8, il set di documentazione di Campaign Classic è stato razionalizzato e riorganizzato. Le funzioni comuni sono ora disponibili esclusivamente nel set di documentazione di Campaign v8. Per ulteriori informazioni sulla connessione di Campaign con le soluzioni, consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/integration){target=_blank}.
>
>[![immagine](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/integration){target="_blank"}

>[!CAUTION]
>
>Queste integrazioni richiedono l’implementazione di Adobe Identity Management System (IMS), per accedere tramite un Adobe ID. [Per ulteriori informazioni, consulta questa pagina](../../integrations/using/about-adobe-id.md).
>

## Collegamento delle soluzioni {#working-with-experience-cloud-solutions}

È possibile collegare più soluzioni a [!DNL CX Enterprise]. L&#39;**organizzazione** è l&#39;entità cliente che consente all&#39;amministratore di configurare gruppi e utenti e di controllare il Single Sign-On (SSO) in [!DNL CX Enterprise]. L&#39;organizzazione si comporta come un&#39;azienda di accesso per tutti i prodotti e le soluzioni [!DNL CX Enterprise]. Nella maggior parte dei casi l’organizzazione corrisponde al nome aziendale, ma una stessa azienda può avere molte organizzazioni.

La gestione dell&#39;organizzazione e il collegamento degli account [!DNL CX Enterprise] sono descritti in dettaglio nel [portale della guida di Adobe Experience Cloud](https://experienceleague.adobe.com/en/docs/core-services/interface/administration/organizations){_blank}.

## Gestione di identità e cookie {#id-and-cookies}

Durante l&#39;installazione di Adobe Campaign o l&#39;integrazione di un&#39;installazione esistente con [!DNL CX Enterprise], il [servizio Adobe Experience Cloud Identity](https://experienceleague.adobe.com/en/docs/id-service/using/home){_blank} è abilitato. Questo servizio sostituisce il cookie permanente utilizzato in primo luogo da Adobe Campaign per le sue funzionalità di tracciamento.

Il servizio Adobe Experience Cloud Identity (servizio ID) fornisce un ID universale e costante che identifica i visitatori in tutte le soluzioni di [!DNL CX Enterprise].

Ai destinatari che generano i registri di tracciamento verrà assegnato un ID visitatore univoco. L&#39;ID verrà salvato nel campo **[!UICONTROL Requester UUID (@sourceID)]** della tabella **[!UICONTROL nms:trackingLogRcp]**. **I dati di tracciamento dei destinatari che esistevano prima dell&#39;implementazione del servizio ID visitatore non saranno più utilizzabili**.

L&#39;ID verrà quindi riconosciuto dalle altre soluzioni [!DNL CX Enterprise] con lo stesso CNAME. [Ulteriori informazioni](https://experienceleague.adobe.com/en/docs/id-service/using/reference/analytics-reference/cname){_blank}.

## [!DNL CX Enterprise] integrazioni {#experience-cloud-integrations}

Le tabelle seguenti forniscono accesso alla documentazione disponibile sull&#39;integrazione di [!DNL CX Enterprise].

### Integrazioni comuni a v7 e v8 {#v8-documentation}

Queste integrazioni sono comuni a Campaign v7 e v8. Sono documentate solo nella documentazione di Campaign v8. Le informazioni applicabili solo alle distribuzioni on-premise e ibride sono disponibili nelle pagine collegate nella tabella.

<table> 
 <thead> 
  <tr> 
   <th> Soluzioni e app<br /> </th> 
   <th> Casi d’uso<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Experience Manager</strong><br /> </td> 
   <td> Configura questa integrazione per creare contenuti e-mail o moduli mappati al database Adobe Campaign direttamente in <strong>Adobe Experience Manager</strong>.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">Ulteriori informazioni</a> sull'integrazione Adobe Campaign - Adobe Experience Manager. Vedi anche <a href="other-v7-specificities.md#aem">specifiche on-premise e ibride</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Target</strong><br /> </td> 
   <td> Configura questa integrazione per inserire immagini calcolate dinamicamente da <strong>Adobe Target</strong> quando viene aperto il messaggio e-mail creato e inviato da Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-at" target="_blank">Ulteriori informazioni</a> sull'integrazione Adobe Campaign - Adobe Target. Vedi anche <a href="other-v7-specificities.md#target">specifiche on-premise e ibride</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Audience Manager</strong><br /> </td> 
   <td> Configurare questa integrazione per la condivisione dei tipi di pubblico tra le soluzioni e le app CX Enterprise utilizzate.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">Ulteriori informazioni</a> sulle integrazioni Adobe Campaign - Adobe Audience Manager. Vedi anche <a href="other-v7-specificities.md#audience-sharing">specifiche on-premise e ibride</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Assets</strong><br /> </td> 
   <td> Configura questa integrazione per inserire le risorse dalla libreria CX Enterprise nelle e-mail e nelle pagine di destinazione create in Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">Ulteriori informazioni</a> sull'integrazione Adobe Campaign - Assets. Vedi anche <a href="other-v7-specificities.md#assets">specifiche on-premise e ibride</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>AEM Assets</strong><br /> </td> 
   <td> Configura questa integrazione per inserire le risorse dalla libreria <strong>AEM Assets</strong> nelle e-mail e nelle pagine di destinazione create in Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">Ulteriori informazioni</a> sull'integrazione Adobe Campaign - AEM Assets. Vedi anche <a href="other-v7-specificities.md#assets">specifiche on-premise e ibride</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Trigger di Experience Cloud</strong><br /> </td> 
   <td> Configura l'integrazione tra <strong>Adobe Experience Cloud Triggers</strong> e Adobe Campaign per inviare e-mail personalizzate ai clienti come reazione a comportamenti specifici tracciati sul tuo sito Web da Adobe Analytics.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-triggers" target="_blank">Ulteriori informazioni</a> sull'integrazione dei trigger Adobe Campaign - Experience Cloud. Vedi anche <a href="other-v7-specificities.md#triggers">specifiche on-premise e ibride</a>.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>

### Integrazioni V7 {#v7-documentation}

<table> 
 <thead> 
  <tr> 
   <th> Soluzioni e app<br /> </th> 
   <th> Casi d’uso<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Real-time Customer Data Platform (RTCDP)</strong><br /> </td> 
   <td> Configura l'integrazione tra Adobe Campaign e Adobe Real-time Customer Data Platform (RTCDP) per condividere i dati dei segmenti e importare i tipi di pubblico in Adobe Campaign.<br /> <p><a href="../../integrations/using/get-started-sources-destinations.md">Ulteriori informazioni</a> su Campaign: integrazione di Adobe Real-time Customer Data Platform.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Sistema Adobe Identity Management (IMS) - Adobe ID</strong><br /> </td> 
   <td> Configurare Adobe IMS per la connessione ad Adobe Campaign con lo stesso Adobe ID delle altre soluzioni CX Enterprise.<br /> Per utilizzare alcune funzionalità collegate alle integrazioni CX Enterprise, è necessario utilizzare un Adobe ID per l'accesso.<br /> <p><a href="../../integrations/using/about-adobe-id.md">Ulteriori informazioni</a> sull'implementazione di Adobe ID con Adobe Campaign.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Connettore Adobe Analytics</strong><br /> </td> 
   <td> Configura questa integrazione per consentire ad Adobe Campaign e Adobe Analytics di interagire attraverso i segmenti relativi al comportamento degli utenti a seguito di una campagna e-mail. Al contrario, invia ad Adobe Analytics indicatori e attributi delle campagne e-mail consegnate da Adobe Campaign.<br /> <p><a href="../../integrations/using/gs-aa.md">Ulteriori informazioni</a> sull'integrazione di Campaign con i connettori Analytics.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>
