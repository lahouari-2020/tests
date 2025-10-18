# Graphique des Dépendances entre les DLLs - Projet Cortex

## Vue d'ensemble des DLLs

### DLLs externes (dans le dossier DLLs/)
- **AjaxControlToolkit.dll** - Contrôles AJAX pour ASP.NET
- **Aspose.Words.dll** - Traitement de documents Word
- **BarcodeLib.dll** - Génération de codes-barres
- **bdd.dll** - Accès à la base de données
- **BTCSV.dll** - Gestion des fichiers CSV
- **BTFORM.dll** - Gestion des formulaires
- **BTGERR.dll** - Gestion des erreurs
- **BTMAIL.dll** - Envoi d'emails
- **BTRIB.dll** - Gestion des RIB
- **BTXML.dll** - Traitement XML
- **Gma.QrCodeNet.Encoding.Net35.dll** - Génération de QR codes
- **itextsharp.dll** - Traitement PDF

### DLLs internes (projets de la solution)
- **netvox_business.dll** - Logique métier principale
- **netvox_components.dll** - Composants utilitaires
- **netvox_controller.dll** - Contrôleurs MVC
- **netvox_bdd.dll** - Accès aux données
- **netvox_tools.dll** - Outils divers
- **netvox_promotion.dll** - Gestion des promotions
- **netvox_risques.dll** - Gestion des risques
- **netvox.sinistres.dll** - Gestion des sinistres
- **netvox.mail.dll** - Gestion des emails
- **netvox.sms.dll** - Gestion des SMS
- **netvox.BlocsDyn.dll** - Blocs dynamiques
- **netvox_echeancier.dll** - Gestion des échéanciers
- **netvox_espaceclient.dll** - Espace client
- **netvox_espacepartenaires.dll** - Espace partenaires
- **netvox_extranetcourtier.dll** - Extranet courtier
- **netvox_HtmlToImage.dll** - Conversion HTML vers image
- **netvox_tunnel.dll** - Tunnel de données
- **netvox_editique.dll** - Éditique
- **netvox_lbph.dll** - Module LBPH
- **netvox2.dll** - Version 2 de l'application
- **netvox_appcode.dll** - Code applicatif
- **Sogessur.BEM.dll** - Module Sogessur BEM
- **Sogessur.BUS.dll** - Module Sogessur BUS
- **NugetReferences.dll** - Références NuGet
- **LogMdpClient.dll** - Client de connexion
- **BTMAIL.dll** - Envoi d'emails (projet interne)

## Graphique des Dépendances

```mermaid
graph TD
    %% DLLs externes
    Aspose["Aspose.Words.dll"]
    BarcodeLib["BarcodeLib.dll"]
    BTGERR["BTGERR.dll"]
    GmaQR["Gma.QrCodeNet.Encoding.Net35.dll"]
    iText["iTextSharp.dll"]
    BTXML["BTXML.dll"]
    
    %% DLLs internes principales
    NetvoxBusiness["netvox_business.dll"]
    NetvoxComponents["netvox_components.dll"]
    NetvoxController["netvox_controller.dll"]
    NetvoxBdd["netvox_bdd.dll"]
    NetvoxTools["netvox_tools.dll"]
    NetvoxPromotion["netvox_promotion.dll"]
    NetvoxRisques["netvox_risques.dll"]
    NetvoxSinistres["netvox.sinistres.dll"]
    NetvoxMail["netvox.mail.dll"]
    NetvoxSms["netvox.sms.dll"]
    NetvoxBlocsDyn["netvox.BlocsDyn.dll"]
    NetvoxEcheancier["netvox_echeancier.dll"]
    NetvoxEspaceClient["netvox_espaceclient.dll"]
    NetvoxEspacePartenaires["netvox_espacepartenaires.dll"]
    NetvoxExtranetCourtier["netvox_extranetcourtier.dll"]
    NetvoxHtmlToImage["netvox_HtmlToImage.dll"]
    NetvoxTunnel["netvox_tunnel.dll"]
    NetvoxEditique["netvox_editique.dll"]
    NetvoxLbph["netvox_lbph.dll"]
    Netvox2["netvox2.dll"]
    NetvoxAppCode["netvox_appcode.dll"]
    SogessurBEM["Sogessur.BEM.dll"]
    SogessurBUS["Sogessur.BUS.dll"]
    NugetRefs["NugetReferences.dll"]
    LogMdpClient["LogMdpClient.dll"]
    BTMail["BTMAIL.dll"]
    
    %% Application principale
    NetvoxApp["netvox (Application Web)"]
    
    %% Dépendances externes vers internes
    NetvoxComponents --> BarcodeLib
    NetvoxComponents --> Aspose
    NetvoxComponents --> BTGERR
    NetvoxComponents --> GmaQR
    NetvoxComponents --> iText
    
    NetvoxController --> BarcodeLib
    NetvoxController --> Aspose
    NetvoxController --> BTXML
    NetvoxController --> BTMail
    NetvoxController --> NetvoxBusiness
    NetvoxController --> NetvoxComponents
    NetvoxController --> NetvoxSinistres
    NetvoxController --> NetvoxPromotion
    NetvoxController --> NetvoxRisques
    NetvoxController --> NetvoxTools
    
    NetvoxBusiness --> NetvoxBdd
    NetvoxBusiness --> NetvoxComponents
    NetvoxBusiness --> BTMail
    
    %% Dépendances de l'application principale
    NetvoxApp --> NetvoxBdd
    NetvoxApp --> NetvoxBusiness
    NetvoxApp --> NetvoxController
    NetvoxApp --> NetvoxComponents
    NetvoxApp --> LogMdpClient
    NetvoxApp --> NetvoxSms
    NetvoxApp --> NetvoxBlocsDyn
    NetvoxApp --> NetvoxSinistres
    NetvoxApp --> BTMail
    NetvoxApp --> NetvoxTools
    NetvoxApp --> NetvoxEcheancier
    NetvoxApp --> NetvoxEspaceClient
    NetvoxApp --> NetvoxPromotion
    NetvoxApp --> NetvoxRisques
    NetvoxApp --> NetvoxHtmlToImage
    NetvoxApp --> NetvoxTunnel
    NetvoxApp --> NetvoxEspacePartenaires
    NetvoxApp --> NetvoxExtranetCourtier
    NetvoxApp --> BarcodeLib
    NetvoxApp --> SogessurBEM
    NetvoxApp --> SogessurBUS
    NetvoxApp --> NugetRefs
    
    %% Dépendances de netvox2
    Netvox2 --> NetvoxEspacePartenaires
    Netvox2 --> NetvoxLbph
    Netvox2 --> NetvoxEspaceClient
    Netvox2 --> NetvoxExtranetCourtier
    Netvox2 --> SogessurBEM
    Netvox2 --> SogessurBUS
    Netvox2 --> NetvoxHtmlToImage
    
    %% Dépendances de netvox_appcode
    NetvoxAppCode --> NetvoxBdd
    NetvoxAppCode --> NetvoxMail
    NetvoxAppCode --> NetvoxEcheancier
    NetvoxAppCode --> NetvoxSinistres
    NetvoxAppCode --> NetvoxBlocsDyn
    NetvoxAppCode --> BTMail
    NetvoxAppCode --> NetvoxController
    NetvoxAppCode --> NetvoxBusiness
    NetvoxAppCode --> NetvoxEditique
    NetvoxAppCode --> NetvoxComponents
    NetvoxAppCode --> NetvoxSms
    NetvoxAppCode --> BarcodeLib
    
    %% Styles
    classDef externalDll fill:#ffcccc,stroke:#ff0000,stroke-width:2px
    classDef internalDll fill:#ccffcc,stroke:#00ff00,stroke-width:2px
    classDef mainApp fill:#ccccff,stroke:#0000ff,stroke-width:3px
    
    class Aspose,BarcodeLib,BTGERR,GmaQR,iText,BTXML externalDll
    class NetvoxBusiness,NetvoxComponents,NetvoxController,NetvoxBdd,NetvoxTools,NetvoxPromotion,NetvoxRisques,NetvoxSinistres,NetvoxMail,NetvoxSms,NetvoxBlocsDyn,NetvoxEcheancier,NetvoxEspaceClient,NetvoxEspacePartenaires,NetvoxExtranetCourtier,NetvoxHtmlToImage,NetvoxTunnel,NetvoxEditique,NetvoxLbph,Netvox2,NetvoxAppCode,SogessurBEM,SogessurBUS,NugetRefs,LogMdpClient,BTMail internalDll
    class NetvoxApp mainApp
```

## Analyse des Couches

### Couche 1 - DLLs externes
- **Aspose.Words.dll** : Traitement de documents Word
- **BarcodeLib.dll** : Génération de codes-barres
- **BTGERR.dll** : Gestion des erreurs
- **Gma.QrCodeNet.Encoding.Net35.dll** : Génération de QR codes
- **iTextSharp.dll** : Traitement PDF

### Couche 2 - DLLs de base
- **netvox_bdd.dll** : Accès aux données (aucune dépendance interne)
- **netvox_components.dll** : Composants utilitaires (dépend des DLLs externes)

### Couche 3 - DLLs métier
- **netvox_business.dll** : Logique métier principale
- **netvox_tools.dll** : Outils divers
- **netvox_promotion.dll** : Gestion des promotions
- **netvox_risques.dll** : Gestion des risques
- **netvox.sinistres.dll** : Gestion des sinistres
- **netvox.mail.dll** : Gestion des emails
- **netvox.sms.dll** : Gestion des SMS
- **netvox.BlocsDyn.dll** : Blocs dynamiques
- **netvox_echeancier.dll** : Gestion des échéanciers
- **netvox_espaceclient.dll** : Espace client
- **netvox_espacepartenaires.dll** : Espace partenaires
- **netvox_extranetcourtier.dll** : Extranet courtier
- **netvox_HtmlToImage.dll** : Conversion HTML vers image
- **netvox_tunnel.dll** : Tunnel de données
- **netvox_editique.dll** : Éditique
- **netvox_lbph.dll** : Module LBPH
- **Sogessur.BEM.dll** : Module Sogessur BEM
- **Sogessur.BUS.dll** : Module Sogessur BUS
- **LogMdpClient.dll** : Client de connexion
- **BTMAIL.dll** : Envoi d'emails

### Couche 4 - Contrôleurs
- **netvox_controller.dll** : Contrôleurs MVC

### Couche 5 - Applications
- **netvox** : Application Web principale
- **netvox2** : Version 2 de l'application
- **netvox_appcode** : Code applicatif

## Points d'attention

1. **Dépendances circulaires** : Aucune détectée dans l'analyse
2. **DLLs critiques** : 
   - `netvox_bdd.dll` est la base de toutes les autres DLLs
   - `netvox_components.dll` est largement utilisée
   - `netvox_business.dll` contient la logique métier principale
3. **DLLs externes** : Principalement utilisées par `netvox_components.dll` et `netvox_controller.dll`
4. **Architecture** : Respecte une architecture en couches avec séparation des responsabilités
