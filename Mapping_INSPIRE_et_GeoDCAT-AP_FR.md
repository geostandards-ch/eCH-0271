# Annexe H – Mapping INSPIRE et GeoDCAT-AP

## Introduction

Ci-après le mapping entre :

- **[INSPIRE](https://op.europa.eu/en/web/eu-vocabularies/inspire)** [5] – Infrastructure for Spatial Information in the European Community
- **[GeoDCAT-AP](https://interoperable-europe.ec.europa.eu/collection/semic-support-centre/solution/geodcat-application-profile-data-portals-europe/release/300)** [6] – Geospatial extension for the DCAT Application Profile for data portals in Europe
- **[eCH-0271](https://www.ech.ch/fr/ech/ech-0271)** – Standard Swiss pour les métadonnées géospatiales (ISO 19115-3:2018 Swiss profile)

INSPIRE est une directive européenne visant à établir une infrastructure d'information géographique interopérable. GeoDCAT-AP est son profil d'application pour les catalogues de données, et eCH-0271 implante cette infrastructure en Suisse selon la norme ISO 19115-3.

### Conventions d'affichage

- Éléments en **gras** : éléments obligatoires selon INSPIRE
- Éléments normaux : éléments optionnels ou recommandés
- *Éléments en italique* : relations vers d'autres ressources ou conditions spéciales

## H.1 Éléments de métadonnées INSPIRE

Le tableau suivant liste les éléments de métadonnées obligatoires selon la directive INSPIRE et leur correspondance avec eCH-0271 (ISO 19115-3).

| Statut | Élément INSPIRE | Propriété GeoDCAT-AP | Source eCH-0271 |
|---|---|---|---|
| **Obligatoire** | **Titre** | `dct:title` | `mdb:identificationInfo > mri:citation > cit:title` *(multilingue)* |
| **Obligatoire** | **Résumé** | `dct:description` | `mdb:identificationInfo > mri:abstract` *(multilingue)* |
| **Obligatoire** | **Classification thématique** | `dcat:theme` | `mdb:identificationInfo > topicCategory` |
| **Obligatoire** | **Mot-clé** | `dcat:keyword` | `mdb:identificationInfo > descriptiveKeywords > MD_Keywords` |
| **Obligatoire** | **Étendue géographique** | `dct:spatial` | `mdb:identificationInfo > extent > EX_GeographicBoundingBox` |
| **Obligatoire** | **Langue** | `dct:language` | `mdb:defaultLocale > lan:language` et `mdb:otherLocale > lan:language` |
| **Obligatoire** | **Date de création/publication** | `dct:issued` | `mdb:identificationInfo > mri:citation > cit:date` *(type = « publication » ou « creation »)* |
| **Obligatoire** | **Date de mise à jour** | `dct:modified` | `mdb:identificationInfo > mri:citation > cit:date` *(type = « revision »)* |
| **Obligatoire** | **Point de contact** | `dcat:contactPoint` | `mdb:identificationInfo > pointOfContact > CI_Responsibility` |
| **Obligatoire** | **Conformité** | `dct:conformsTo` | `mdb:identificationInfo > spatialRepresentationInfo` *(ISO 19115-3)* |
| **Obligatoire** | **Conditions d'accès et d'utilisation** | `dct:accessRights` `dct:license` | `mdb:identificationInfo > resourceConstraints > CHE_MD_LegalConstraints` |
| **Obligatoire** | **Responsable des métadonnées** | `dcat:contactPoint` | `mdb:contact > CI_Responsibility` |
| **Obligatoire** | **Date des métadonnées** | `dct:issued` | `mdb:dateInfo > cit:date` |
| **Obligatoire** | **Niveau hiérarchique** | *`dcat:type`* | `mdb:hierarchyLevel > MD_ScopeCode` |
| Recommandé | Identificateur unique | `dct:identifier` | `mdb:metadataIdentifier > mcc:code` |
| Recommandé | Étendue temporelle | `dct:temporal` | `mdb:identificationInfo > extent > EX_TemporalExtent` *(avec startDate et endDate)* |
| Recommandé | Système de coordonnées | *`dct:conformsTo`* | `mdb:identificationInfo > spatialRepresentationInfo > MD_GridSpatialRepresentation` |
| Optionnel | Fréquence de mise à jour | `dct:accrualPeriodicity` | `mdb:identificationInfo > maintenanceInformation > MD_MaintenanceInformation.maintenanceAndUpdateFrequency` |
| Optionnel | Éditeur/Producteur | `dct:publisher` | `mdb:identificationInfo > mri:credit` ou `mdb:identificationInfo > pointOfContact > CI_Responsibility` *(rôle = « publisher »)* |
| Optionnel | Limitation d'accès public | `dct:accessRights` | `mdb:identificationInfo > resourceConstraints > MD_RestrictionCode` |

## H.2 Éléments de Distribution

Les distributions décrivent les modes d'accès aux données géospatiales (services web, fichiers téléchargeables, etc.).

| Statut | Élément Distribution | Propriété GeoDCAT-AP | Source eCH-0271 |
|---|---|---|---|
| **Obligatoire** | **URL d'accès** | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > cit:linkage` |
| Recommandé | Format de données | `dct:format` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.distributionFormat` |
| Recommandé | Type MIME | `dcat:mediaType` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` *(dérivé du protocole)* |
| Optionnel | Description du service | `dct:description` | `mdb:distributionInfo > MD_Distribution.transferOptions > cit:description` |
| Optionnel | Licence | `dct:license` | `mdb:identificationInfo > resourceConstraints > CHE_MD_LegalConstraints` |

## H.3 Services Web INSPIRE

Les services web OGC (WMS, WFS, WCS, etc.) jouent un rôle central dans INSPIRE pour l'accès aux données géospatiales.

| Type de Service | Propriété GeoDCAT-AP | Source eCH-0271 | Description |
|---|---|---|---|
| **WMS** *(Web Map Service)* | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` | Permet de visualiser les données sous forme de cartes |
| **WFS** *(Web Feature Service)* | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` | Permet de télécharger les données vectorielles |
| **WCS** *(Web Coverage Service)* | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` | Permet de télécharger les données raster/matricielles |
| **CSW** *(Catalog Service for the Web)* | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` | Permet de découvrir des services web INSPIRE |

---

## Références

[5] Directive 2007/2/CE DU PARLEMENT EUROPÉEN ET DU CONSEIL du Conseil du 14 mars 2007 établissant une infrastructure d'information géographique dans la Communauté européenne (INSPIRE) – Version consolidée actuelle : 26.06.2019

[6] GeoDCAT-AP – Version 2.0.0 – A geospatial extension for the DCAT application profile for data portals in Europe – SEMIC – 23.12.2020
