---
product: campaign
title: Altre specificità dell’integrazione v7
description: Scopri cosa si applica solo alle distribuzioni on-premise e ibride di Campaign v7 per le integrazioni disponibili anche in Campaign v8
feature: Integrations
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: 187621a5-98a5-4137-b448-3a17c1934003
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
source-git-commit: 130c4ff598cebc007b35158b6f85310c3fc54609
workflow-type: tm+mt
source-wordcount: '984'
ht-degree: 1%
---
# Altre specificità dell’integrazione v7 {#other-v7-specificities}

Le seguenti integrazioni sono comuni a Campaign v7 e v8. Sono documentate nella [documentazione di Campaign v8](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/connect/integration){target="_blank"}. Questa pagina descrive cosa si applica solo alle distribuzioni on-premise e ibride.

## Experience Cloud Triggers {#triggers}

Per ulteriori informazioni su come utilizzare questa funzione, consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/connect/ac-triggers){target="_blank"}.

Di seguito sono riportate le specificità per le distribuzioni on-premise e ibride:

* Per implementare Experience Cloud Triggers, aggiorna il tipo di autenticazione al progetto Developer Console nel file di configurazione **config-&lt;nome-istanza>.xml**, quindi esegui `config -reload` e riavvia il processo pipeline:

  ```
  <pipelined ... authType="imsJwtToken"  ... />
  ```

* Dopo aver configurato l’opzione della pipeline, riavvia il processo pipeline affinché le modifiche diventino effettive:

  ```
  nlserver restart pipelined@instance
  ```

* Se il processo pipeline non riesce e viene visualizzato l’errore &quot;Nessuna attività corrisponde alla maschera pipelined@instance&quot;, la versione di Adobe Campaign in uso non supporta la pipeline. Verifica se l’elemento pipeline è presente nel file di configurazione. In caso contrario, effettua l’aggiornamento a Campaign 20.3 / Gold Standard 11 o versione successiva.
* Se il processo pipeline non riesce e viene visualizzato l&#39;errore &quot;l&#39;oggetto deve essere un&#39;organizzazione o un client valido&quot;, verificare che l&#39;ID organizzazione (ImsOrgId) sia impostato nel file **serverConf.xml**. Verifica anche se un ID organizzazione vuoto nel file di configurazione dell’istanza ha la precedenza su quello predefinito. In tal caso, rimuoverlo.

## Adobe Experience Manager {#aem}

Per ulteriori informazioni su come utilizzare questa funzione, consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/connect/ac-aem){target="_blank"}.

Di seguito sono riportate le specificità per le distribuzioni on-premise e ibride:

Consigliamo vivamente di creare un’area di sicurezza dedicata ad AEM. Per ulteriori informazioni, consulta la [Guida all&#39;installazione](../../installation/using/security-zones.md). Per consentire a Adobe Experience Manager di connettersi ad Adobe Campaign tramite login e password, aprire il file di configurazione **serverConf.xml**, accedere all&#39;attributo **allowUserPassword** dell&#39;area di sicurezza selezionata e impostarlo su **true**.

## Assets {#assets}

Per ulteriori informazioni su come utilizzare questa funzione, consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}.

Di seguito sono riportate le specificità per le distribuzioni on-premise e ibride:

Nel contesto di un ambiente Adobe Campaign on-premise, l’integrazione con Assets non è disponibile, a meno che anche AEM Assets non sia on-premise.

Assets condiviso da Adobe Experience Cloud può essere utilizzato nelle e-mail e nelle pagine di destinazione come segue:

1. Crea una nuova e-mail o una nuova pagina di destinazione.

   Se utilizzi risorse dalla libreria delle risorse di Adobe Experience Manager, utilizza un modello di consegna creato durante [la configurazione dell&#39;integrazione](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets#integrating-with-aem-assets){target="_blank"} (documentazione di Campaign v8).

   Se non disponi di questo modello specifico, assicurati che nella consegna **Proprietà**, la scheda **[!UICONTROL Content editing mode]** (**[!UICONTROL Advanced]**) sia impostata su **DCE** e che sia fornito l&#39;account esterno AEM che desideri utilizzare per accedere alla libreria di risorse AEM Assets.

1. Nella finestra di modifica, seleziona l’opzione per aggiungere un’immagine:

   * Se si utilizza la [modalità di modifica standard](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-the-email-content.html?lang=it#adding-images){target="_blank"}, selezionare **[!UICONTROL Image]** > **[!UICONTROL Select a shared asset]**.

     ![](assets/dam_insert_image_standard.png)

   * Se utilizzi la [modalità di modifica avanzata](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/content/editing-html-content/about-campaign-html-editor){target="_blank"} (documentazione di Campaign v8) (DCE), passa a un blocco di immagine, quindi tramite il menu contestuale, seleziona **[!UICONTROL Select a shared asset]**.

     ![](assets/dam_insert_image_dce.png)

     >[!NOTE]
     >
     >Non è possibile inserire immagini condivise da Adobe Campaign in [accesso Web](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"} (documentazione di Campaign v8) quando si utilizza DCE.

1. Nella finestra di selezione visualizzata, seleziona un’immagine, quindi conferma.

   Le immagini disponibili provengono dalla libreria Adobe Experience Cloud o dalla libreria AEM Assets, a seconda di come è configurata l’istanza Adobe Campaign. Consulta la sezione [Configurazione dell&#39;accesso ad Assets](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"} (documentazione di Campaign v8).

   ![](assets/dam_shared_image_selection.png)

>[!NOTE]
>
>Se utilizzi l’integrazione con Adobe Target, puoi utilizzare un’immagine condivisa come immagine predefinita. Consulta [questa pagina](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/connect/ac-at){target="_blank"} (documentazione di Campaign v8).

## Adobe Target {#target}

Per ulteriori informazioni su come utilizzare questa funzione, consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}.

Di seguito sono riportate le specificità per le distribuzioni on-premise e ibride:

In qualità di cliente in hosting o ibrido, contatta il tuo rappresentante Adobe per configurare l’integrazione con Adobe Target. I passaggi seguenti si applicano solo ai clienti on-premise.

Questa integrazione richiede:

* [!DNL Adobe CX Enterprise] e organizzazioni Adobe Target
* Un rawbox Adobe Target specificato per stabilire la connessione con Adobe Campaign

Per configurare questa integrazione in Adobe Campaign, effettua le seguenti operazioni:

1. Installa il pacchetto integrato **[!UICONTROL Integration with the Adobe Experience Cloud]**. [Ulteriori informazioni](../../platform/using/working-with-data-packages.md#installing-a-standard-package)

   Questo pacchetto consente di accedere alle risorse condivise tramite Digital Asset Manager.

1. Abilita la connessione tramite IMS (Adobe ID connection service) per utilizzare le immagini condivise tramite Adobe Experience Cloud nelle e-mail. [Ulteriori informazioni](../../integrations/using/about-adobe-id.md)
1. Passa a **[!UICONTROL Administration > Platform > Options]** per configurare le opzioni server e organizzazione (tenant) per Adobe Target:

   ![](assets/tar_options.png)

   * **[!UICONTROL TNT_EdgeServer]**: server Adobe Target utilizzato per l&#39;integrazione. Questa opzione è già selezionata per impostazione predefinita. Questo valore corrisponde all&#39;Adobe Target **[!UICONTROL Domain Server]**, seguito dal valore **/m2**. Ad esempio: **tt.omtrdc.net/m2**.
   * **[!UICONTROL TNT_TenantName]**: nome organizzazione Adobe Target. Questo valore corrisponde al nome dell&#39;Adobe Target **[!UICONTROL Client]**.

>[!CAUTION]
>
>Per le architetture ibride e in hosting, queste opzioni devono essere impostate su tutti i server, inclusi il [server di mid-sourcing](../../installation/using/mid-sourcing-server.md) e l&#39;[istanza di esecuzione](../../message-center/using/configuring-instances.md#execution-instance).

## Condivisione del pubblico {#audience-sharing}

Per ulteriori informazioni su come utilizzare questa funzione, consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences){target="_blank"}.

Di seguito sono riportate le specificità per le distribuzioni on-premise e ibride:

Prima di inviare una richiesta ad Adobe per l’integrazione di condivisione del pubblico, assicurati che Adobe Identity Management System (IMS) sia abilitato sul sistema. [Ulteriori informazioni](../../integrations/using/about-adobe-id.md).
