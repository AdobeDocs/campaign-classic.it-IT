---
product: campaign
title: Introduzione agli operatori di Campaign
description: Scopri come creare e gestire gli utenti della campagna
badge: label="v7" type="Informative" tooltip="Applicabile solo a Campaign Classic v7"
feature: Access Management, Permissions
role: User, Admin
level: Beginner
exl-id: 580282ce-ee30-422a-8724-9c328637cc39
TQID: 'https://experienceleague.adobe.com/di5aVMrrRhaiOfjx--JjNJy9E5R4fl4YkhOjTeHJtsg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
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
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 59d78c785d8984861fd537c2f64f82a7d2d77fbf
workflow-type: tm+mt
source-wordcount: '1289'
ht-degree: 5%
---
# Creare e gestire gli operatori {#operators}

>[!CAUTION]
>
>Queste procedure si applicano solo agli operatori che si connettono a Campaign con l&#39;**autenticazione nativa legacy**. A partire da Campaign Classic v7.3.1, tutti gli operatori devono utilizzare [Adobe Identity Management System (IMS)](https://helpx.adobe.com/it/enterprise/using/identity.html){target="_blank"} per connettersi a Campaign. [Ulteriori informazioni](../../technotes/using/migrate-users-to-ims.md)
>
>Quando ci si connette a Campaign con il tuo Adobe ID, la seguente sezione non è più applicabile. Scopri come impostare le autorizzazioni con Adobe IMS nella [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/admin/permissions/gs-permissions.html?lang=it){target="_blank"}.

## Introduzione agli operatori di Campaign {#about-operators}

>[!NOTE]
>
>Queste procedure si applicano solo agli operatori che si connettono a Campaign con autenticazione nativa. Per l&#39;autenticazione Adobe IMS, consulta [questa documentazione](https://helpx.adobe.com/it/enterprise/using/manage-users-individually.html#_blank).

Un operatore è un utente di Adobe Campaign che dispone delle autorizzazioni per accedere ed eseguire azioni.

Per impostazione predefinita, gli operatori sono archiviati nel nodo **[!UICONTROL Administration > Access management > Operators]**.

![](assets/s_ncs_user_list_operators.png)

Gli operatori possono essere creati manualmente o mappati su una directory LDAP esistente.

La procedura completa per la creazione di un operatore è descritta in [questa pagina](#creating-an-operator).

Per ulteriori informazioni sull&#39;integrazione Adobe Campaign e LDAP, consulta [questa pagina](../../installation/using/connecting-through-ldap.md).

>[!IMPORTANT]
>
>Gli operatori devono essere collegati a un’area di sicurezza per accedere a un’istanza. Per ulteriori informazioni sulle aree di protezione in Adobe Campaign, consulta [questa pagina](../../installation/using/security-zones.md).

Gli utenti possono anche connettersi direttamente ad Adobe Campaign utilizzando il proprio Adobe ID. Per ulteriori informazioni, consulta questa [pagina](../../integrations/using/about-adobe-id.md).

## Creare un operatore {#creating-an-operator}

Per creare un nuovo operatore e concedere le autorizzazioni, effettua le seguenti operazioni:

1. Fare clic sul pulsante **[!UICONTROL New]** situato sopra l&#39;elenco degli operatori e immettere i dettagli del nuovo operatore.

   ![](assets/s_ncs_user_operator_new.png)

1. Specificare **[!UICONTROL Identification parameters]** dell&#39;utente: nome di accesso, password e nome. L’operatore utilizzerà le credenziali di accesso e la password per accedere ad Adobe Campaign. Una volta effettuato l&#39;accesso, l&#39;utente può modificare la password tramite il menu **[!UICONTROL Tools > Change password]**. L’e-mail dell’operatore è essenziale in quanto consente all’operatore di ricevere notifiche, ad esempio durante l’elaborazione delle approvazioni.

   Questa sezione ti consente anche di collegare un operatore a un’entità organizzativa. Per ulteriori informazioni, fai riferimento alla [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/distributed-marketing/about-distributed-marketing.html?lang=it){target="_blank"}.

1. Select le autorizzazioni concesse all&#39;operatore nella sezione **[!UICONTROL Operator access rights]**.

   Per assegnare i diritti all&#39;operatore, fare clic sul pulsante **[!UICONTROL Add]** situato sopra l&#39;elenco dei diritti, quindi selezionare un gruppo di operatori dall&#39;elenco dei gruppi disponibili:

   ![](assets/s_ncs_user_permissions_operators.png)

   È inoltre possibile selezionare uno o più diritti denominati (fare riferimento a [Diritti denominati](#named-rights)). A tale scopo, fare clic sulla freccia a destra del campo **[!UICONTROL Folder]** e selezionare **[!UICONTROL Named rights]**:

   ![](assets/s_ncs_user_rights_operators.png)

   Select raggruppa e/o assegna i diritti denominati e fai clic su **[!UICONTROL OK]** per confermare.

1. Fare clic su **[!UICONTROL Ok]** per creare l&#39;operatore: il profilo viene aggiunto all&#39;elenco degli operatori esistenti.

   ![](assets/operator_profile_new.png)

>[!NOTE]
>
>Puoi organizzare gli operatori in base alle tue esigenze creando nuove cartelle di operatori. A tale scopo, fare clic con il pulsante destro del mouse sulla cartella dell&#39;operatore e selezionare **[!UICONTROL Add an 'Operators' folder]**.

Una volta creato il profilo dell’operatore, puoi aggiungerne o aggiornarne le informazioni. A tale scopo, fare clic sulla scheda **[!UICONTROL Edit]**.

![](assets/operator_edit_profile.png)

>[!NOTE]
>
>Il campo **[!UICONTROL Session timeout]** consente di regolare il ritardo prima del timeout della sessione FDA. Per ulteriori informazioni, consulta [Informazioni su Federated Data Access](../../installation/using/about-fda.md).

## Definire il fuso orario dell’operatore {#time-zone-of-the-operator}

Nella scheda **[!UICONTROL General]** è possibile selezionare il fuso orario dell&#39;operatore. Per impostazione predefinita, gli operatori funzionano nel fuso orario del server. Tuttavia, è possibile selezionare un altro fuso orario utilizzando l’elenco a discesa.

La configurazione dei fusi orari è descritta in [questa pagina](../../installation/using/time-zone-management.md).

>[!NOTE]
>
>Le collaborazioni all’interno di vari fusi orari richiedono la memorizzazione delle date in UTC. Le date vengono convertite nel fuso orario appropriato nei seguenti contesti: quando una data viene visualizzata nel fuso orario dell’utente, quando i file vengono importati ed esportati, quando viene pianificata la consegna di e-mail, quando le attività vengono pianificate in un flusso di lavoro (pianificazione, attesa, vincolo di tempo, ecc.)
>
>I vincoli e i consigli collegati a questi contesti sono descritti nelle sezioni correlate della documentazione di Adobe Campaign.

Inoltre, l&#39;elenco a discesa **[!UICONTROL Regional settings]** consente di selezionare il formato per visualizzare date e numeri.

## Aggiungere autorizzazioni {#access-rights-options}

Utilizzare la scheda **[!UICONTROL Access rights]** per aggiornare i gruppi e i diritti denominati collegati all&#39;operatore.

![](assets/operator_profile_security_options.png)

Il collegamento **[!UICONTROL Edit the access parameters...]** consente di accedere alle opzioni seguenti:

* L&#39;opzione **[!UICONTROL Disable account]** consente di disabilitare l&#39;account dell&#39;operatore: questo utente non accederà più ad Adobe Campaign.

  >[!NOTE]
  >
  >Anche se il loro account è disabilitato, l’operatore può comunque ricevere avvisi o notifiche da Campaign. Per interrompere l’invio delle notifiche di Campaign a questo operatore, Adobe consiglia di rimuovere l’indirizzo e-mail dal proprio profilo.

* L&#39;opzione **[!UICONTROL Forbid access from the rich client]** consente di limitare l&#39;utilizzo di Adobe Campaign all&#39;[accesso Web](https://experienceleague.adobe.com/it/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"} (documentazione di Campaign v8) o tramite API: l&#39;accesso alla console client di Adobe Campaign non è più disponibile.
* È possibile collegare una zona di sicurezza all&#39;operatore. Per ulteriori informazioni, consulta [questa pagina](../../installation/using/security-zones.md).
* Puoi anche definire una maschera IP attendibile utilizzando il collegamento appropriato.

  L’operatore può connettersi ad Adobe Campaign senza inserire la password se il suo indirizzo IP si trova in questo elenco.

  È inoltre possibile specificare un insieme di indirizzi IP che verranno autorizzati a connettersi senza una password, ad esempio nell&#39;esempio seguente:

  ![](assets/operator_trustip.png)

  >[!NOTE]
  >
  >Per proteggere l’accesso alla piattaforma, utilizza questa opzione con cautela.

* L&#39;opzione **[!UICONTROL Restrict to information found in sub-folders of:]** consente di limitare i diritti attribuiti all&#39;operatore di una cartella. Solo le sottocartelle del nodo specificato in questa opzione saranno visibili all’utente:

  ![](assets/s_ncs_user_restrictions_operators.png)

  >[!IMPORTANT]
  >
  >Questa è una restrizione molto rigida, e deve essere utilizzata con cautela. Un operatore connesso con questo tipo di diritti può visualizzare SOLO il contenuto della cartella specificata e non ha accesso a nessun altro nodo della struttura tramite l&#39;Explorer. Tuttavia, a seconda delle funzionalità a cui questo operatore ha accesso (ad esempio: flussi di lavoro), l’utente può visualizzare dati che sono solitamente memorizzati in nodi che non sono accessibili.

### Verifica impostazioni {#check-settings}

La scheda **[!UICONTROL Audit]** consente di visualizzare le informazioni relative all&#39;operatore. Le varie schede vengono aggiunte a automaticamente in base alle impostazioni definite nell’area di intervento dell’operatore.

Puoi accedere a:

* Elenco dei diritti sulle cartelle collegate all’operatore.

  ![](assets/operator_folder_permissions.png)

  >[!NOTE]
  >
  >Per ulteriori informazioni, consulta [Gestione dell&#39;accesso alle cartelle](#folder-access-management).

* Registro delle approvazioni dell&#39;operatore.

  ![](assets/operator_profile_validations.png)

* L’elenco dei forum di discussione a cui sono iscritti.
* Eventi nel loro calendario.
* L&#39;elenco delle attività assegnate.

## Operatori predefiniti {#default-operators}

Adobe Campaign utilizza operatori tecnici con profili configurati per impostazione predefinita: amministratore (&quot;admin&quot;), fatturazione (&quot;billing&quot;), monitoraggio, agente applicazione web (&quot;webapp&quot;), ecc. Alcune dipendono dalle applicazioni e dalle opzioni installate sulla piattaforma: gli operatori &quot;centrali&quot; e &quot;locali&quot;, ad esempio, sono visibili solo se è installata l’opzione Marketing distribuito.

>[!IMPORTANT]
>
>Per impostazione predefinita, questi operatori tecnici ricevono una notifica quando la piattaforma restituisce dei messaggi informativi. Consigliamo vivamente di fornire loro un’e-mail di contatto.
>
>Per garantire il corretto funzionamento delle applicazioni web, si consiglia inoltre di non definire impostazioni internazionali specifiche per l’operatore &quot;webapp&quot;.

Per impostazione predefinita, l’operatore tecnico &quot;webapp&quot; dispone del diritto DENOMINATO ADMINISTRATION (AMMINISTRAZIONE), che può comportare rischi per la sicurezza. Per risolvere il problema, è consigliabile rimuovere questo diritto. Per eseguire questa operazione:

1. Dal nodo **[!UICONTROL Administration > Access management > Named rights]**, fare clic su **[!UICONTROL New]** per creare un diritto e denominarlo WEBAPP.

   ![](assets/s_ncs_default_operators_webapp_right.png)

   I diritti denominati sono descritti nella sezione [Diritti denominati](#named-rights).

1. Dal nodo **[!UICONTROL Administration > Access management > Operators]**, selezionare l&#39;operatore dell&#39;agente delle applicazioni Web (&#39;webapp&#39;).

   Eseguire il Select della scheda **[!UICONTROL Edit]**, quindi della scheda **[!UICONTROL Access rights]** ed eliminare dall&#39;elenco la scheda AMMINISTRAZIONE denominata a destra.

   ![](assets/s_ncs_default_operators_webapp_admin_right.png)

   Fai clic su **[!UICONTROL Add]** e seleziona l&#39;autorizzazione WEBAPP appena creata, quindi salva le modifiche.

   ![](assets/s_ncs_default_operators_webapp_webapp_right.png)

1. Assegna all’operatore &quot;webapp&quot; i diritti di accesso in lettura e scrittura ai dati alle cartelle che riguardano questo operatore, ovvero le cartelle &quot;Destinatario&quot;.

   ![](assets/s_ncs_default_operators_webapp_folder_access.png)

   La modifica dei diritti nelle cartelle della struttura è descritta nella sezione [Gestione dell&#39;accesso alle cartelle](#folder-access-management).

>[!NOTE]
>
>Per ulteriori informazioni sulle linee guida per la sicurezza, fare riferimento a [Elenco di controllo per la configurazione della sicurezza di Adobe Campaign](https://helpx.adobe.com/it/campaign/kb/acc-security.html).