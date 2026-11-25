# Annexe I – Mapping DCAT-AP

## Introduction

Ci-après le mapping entre :

- **[DCAT-AP](https://interoperable-europe.ec.europa.eu/collection/semic-support-centre/dcat-ap)** [18] – Data Catalog Application Profile (profil d'application DCAT pour les catalogues de données européens)
- **[eCH-0271](https://www.ech.ch/fr/ech/ech-0271)** – Standard Swiss pour les métadonnées géospatiales (ISO 19115-3:2018 Swiss profile)

DCAT-AP est un profil d'application simplifié de DCAT pour les catalogues de données publiques. Contrairement à INSPIRE (qui est spécifiquement géospatial), DCAT-AP s'applique à tout type de données publiques, incluant les données géospatiales via des vocabulaires supplémentaires (GeoDCAT-AP).

### Conventions d'affichage

- Éléments en **gras** : éléments obligatoires selon DCAT-AP
- Éléments normaux : éléments optionnels
- *Éléments en italique* : relations vers d'autres ressources ou conditions spéciales
- Dans la colonne **Statut**, la mention *(Relation)* indique qu'un élément est une relation

## I.1 DCAT-AP Dataset

Un Dataset (ensemble de données) est la ressource centrale dans DCAT-AP.

| Métadonnées | DCAT-AP | eCH-0271 | Statut |
|---|---|---|---|
| Intitulé de la ressource | `dct:title` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.title` | **Obligatoire** |
| Résumé de la ressource | `dct:description` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.abstract` | **Obligatoire** |
| Catégorie thématique | `dcat:theme` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.topicCategory > MD_TopicCategoryCode` | **Obligatoire** |
| Mots clés | `dcat:keyword` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.descriptiveKeywords > MD_Keywords` | Optionnel |
| Organisation responsable | `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = pointOfContact)* | Optionnel |
| *Référence spatiale* | `dct:spatial` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.geographicElement > EX_GeographicExtent > EX_GeographicBoundingBox` | Optionnel (Relation) |
| *Référence temporelle* | `dct:temporal` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.temporalElement > EX_TemporalExtent` | Optionnel (Relation) |
| *Responsable de la publication* | `dct:publisher` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = publisher)* | **Obligatoire** (Relation) |
| *Distribution* | `dcat:distribution` | `CHE_MD_Metadata.distributionInfo` | **Obligatoire** (Relation) |

## I.2 DCAT-AP Distribution

Une Distribution décrit un accès spécifique à un Dataset (fichier téléchargeable, service web, etc.).

| Métadonnées | DCAT-AP | eCH-0271 | Statut |
|---|---|---|---|
| URL de la distribution | `dcat:accessURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource` | **Obligatoire** |
| Description de la distribution | `dct:description` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.description` | Optionnel |
| Format de la distribution | `dct:format` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.distributionFormat` | Optionnel |
| Disponibilité de la distribution | `dcatap:availability` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.status > MD_ProgressCode` | Optionnel |
| *Licence de la distribution* | `dct:license` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.resourceConstraints > CHE_MD_LegalConstraints.otherConstraints` | Optionnel (Relation) |

## I.3 DCAT-AP Service

| Métadonnées | DCAT-AP | eCH-0271 | Statut |
|---|---|---|---|
| Intitulé de la ressource | `dct:title` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.citation > CI_Citation.title` | **Obligatoire** |
| Terminaison (endpoint) du service | `dcat:endPointURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource.linkage` | **Obligatoire** |
| Organisation responsable | `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = pointOfContact)* | Optionnel |
| Description de la terminaison du service | `dcat:endPointDescription` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource.description` | Optionnel |
| Catégorie thématique | `dcat:theme` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.topicCategory > MD_TopicCategoryCode` | Optionnel |
| Mots clés | `dcat:keyword` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.descriptiveKeywords > MD_Keywords` | Optionnel |
| Conformité du service | `dct:conformsTo` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.serviceStandard > CI_Citation` | Optionnel |
| *Responsable de la publication* | `dct:publisher` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = publisher)* | Optionnel (Relation) |
| *Ressources sur lesquelles le service fonctionne* | `dcat:servesDataset` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.operatesOn` | Optionnel (Relation) |

---

## Références

[18] DCAT-AP 3.0, 14.06.2024
