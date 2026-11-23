# Annexe I – Mapping DCAT-AP

## Introduction

Ci-après le mapping entre :

- **[DCAT-AP](https://interoperable-europe.ec.europa.eu/collection/semic-support-centre/dcat-ap)** [18] – Data Catalog Application Profile (profil d'application DCAT pour les catalogues de données européens)
- **[eCH-0271](https://www.ech.ch/fr/ech/ech-0271)** – Standard Swiss pour les métadonnées géospatiales (ISO 19115-3:2018 Swiss profile)

DCAT-AP est un profil d'application simplifié de DCAT pour les catalogues de données publiques. Contrairement à INSPIRE (qui est spécifiquement géospatial), DCAT-AP s'applique à tout type de données publiques, incluant les données géospatiales via des vocabulaires supplémentaires (GeoDCAT-AP).

### Conventions d'affichage

- Éléments en **gras** : éléments obligatoires selon DCAT-AP
- Éléments normaux : éléments optionnels ou recommandés
- *Éléments en italique* : relations vers d'autres ressources ou conditions spéciales

## I.1 Éléments de Dataset DCAT-AP

Un Dataset (ensemble de données) est la ressource centrale dans DCAT-AP.

| Statut | Élément DCAT-AP | Propriété RDF | Source eCH-0271 |
|---|---|---|---|
| **Obligatoire** | **Titre** | `dct:title` | `mdb:identificationInfo > mri:citation > cit:title` *(multilingue)* |
| **Obligatoire** | **Description** | `dct:description` | `mdb:identificationInfo > mri:abstract` *(multilingue)* |
| **Obligatoire** | **Éditeur/Responsable de publication** | `dct:publisher` | `mdb:identificationInfo > pointOfContact > CI_Responsibility` *(rôle = « publisher »)* |
| **Obligatoire** | **Thème/Catégorie** | `dcat:theme` | `mdb:identificationInfo > topicCategory` |
| **Obligatoire** | **Distribution** | *`dcat:distribution`* | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` |
| Recommandé | Identificateur unique | `dct:identifier` | `mdb:metadataIdentifier > mcc:code` |
| Recommandé | Mot-clé | `dcat:keyword` | `mdb:identificationInfo > descriptiveKeywords > MD_Keywords` |
| Recommandé | Langue | `dct:language` | `mdb:defaultLocale > lan:language` et `mdb:otherLocale > lan:language` |
| Recommandé | Date de publication | `dct:issued` | `mdb:identificationInfo > mri:citation > cit:date` *(type = « publication » ou « creation »)* |
| Recommandé | Date de modification | `dct:modified` | `mdb:identificationInfo > mri:citation > cit:date` *(type = « revision »)* |
| Recommandé | Étendue spatiale | `dct:spatial` | `mdb:identificationInfo > extent > EX_GeographicBoundingBox` |
| Recommandé | Étendue temporelle | `dct:temporal` | `mdb:identificationInfo > extent > EX_TemporalExtent` *(avec startDate et endDate)* |
| Optionnel | Point de contact | `dcat:contactPoint` | `mdb:identificationInfo > pointOfContact > CI_Responsibility` *(rôle = « pointOfContact »)* |
| Optionnel | Fréquence de mise à jour | `dct:accrualPeriodicity` | `mdb:identificationInfo > maintenanceInformation > MD_MaintenanceInformation.maintenanceAndUpdateFrequency` |
| Optionnel | Conditions d'accès et d'utilisation | `dct:accessRights` `dct:license` | `mdb:identificationInfo > resourceConstraints > CHE_MD_LegalConstraints` |
| Optionnel | Relation avec autres ressources | *`dcat:relation`* | *Relations associées dans le catalogue* |
| Optionnel | Conformité aux normes | `dct:conformsTo` | `mdb:identificationInfo > spatialRepresentationInfo > MD_SpatialRepresentation` |

## I.2 Éléments de Distribution DCAT-AP

Une Distribution décrit un accès spécifique à un Dataset (fichier téléchargeable, service web, etc.).

| Statut | Élément Distribution | Propriété RDF | Source eCH-0271 |
|---|---|---|---|
| **Obligatoire** | **URL d'accès** | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > cit:linkage` |
| Recommandé | Format | `dct:format` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.distributionFormat` |
| Recommandé | Type MIME (IANA) | `dcat:mediaType` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` *(dérivé du protocole)* |
| Recommandé | Licence | `dct:license` | `mdb:identificationInfo > resourceConstraints > CHE_MD_LegalConstraints` |
| Optionnel | Titre | `dct:title` | `mdb:distributionInfo > MD_Distribution.transferOptions > cit:name` |
| Optionnel | Description | `dct:description` | `mdb:distributionInfo > MD_Distribution.transferOptions > cit:description` |
| Optionnel | Date de publication | `dct:issued` | `mdb:identificationInfo > mri:citation > cit:date` *(type = « publication » ou « creation »)* |
| Optionnel | Date de modification | `dct:modified` | `mdb:identificationInfo > mri:citation > cit:date` *(type = « revision »)* |
| Optionnel | Langue | `dct:language` | `mdb:defaultLocale > lan:language` et `mdb:otherLocale > lan:language` |
| Optionnel | URL de téléchargement | `dcat:downloadURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > cit:linkage` *(si le protocole commence par « WWW:DOWNLOAD »)* |
| Optionnel | Statut d'accessibilité | `adms:status` | *Dérivé de la conformité du dataset* |

## I.3 Éléments du Catalogue

Le Catalogue (Catalog) regroupe les métadonnées au niveau du système de publication des données.

| Statut | Élément Catalogue | Propriété RDF | Description |
|---|---|---|---|
| **Obligatoire** | **Titre** | `dct:title` | Nom du catalogue de données |
| **Obligatoire** | **Description** | `dct:description` | Description du contenu et du but du catalogue |
| **Obligatoire** | **Éditeur** | `dct:publisher` | Autorité responsable du catalogue |
| Recommandé | Langue | `dct:language` | Langues principales du catalogue |
| Recommandé | Licence | `dct:license` | Licence générale des données du catalogue |
| Optionnel | URL d'accès | `dcat:homepage` | Adresse web du catalogue |
| Optionnel | Lien vers les données | `dcat:dataset` | *Référence aux datasets du catalogue* |
| Optionnel | Thème | `dcat:theme` | Thèmes généraux du catalogue |

---

## Références

[18] DCAT-AP 3.0, 14.06.2024
