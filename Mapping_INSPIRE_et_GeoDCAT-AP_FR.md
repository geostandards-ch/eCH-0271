# Annexe H – Mapping INSPIRE et GeoDCAT-AP

## Introduction

Ci-après le mapping entre :

- **[INSPIRE](https://op.europa.eu/en/web/eu-vocabularies/inspire)** [5] – Infrastructure for Spatial Information in the European Community
- **[GeoDCAT-AP](https://interoperable-europe.ec.europa.eu/collection/semic-support-centre/solution/geodcat-application-profile-data-portals-europe/release/300)** [6] – Geospatial extension for the DCAT Application Profile for data portals in Europe
- **[eCH-0271](https://www.ech.ch/fr/ech/ech-0271)** – Standard Swiss pour les métadonnées géospatiales (ISO 19115-3:2018 Swiss profile)

INSPIRE est une directive européenne visant à établir une infrastructure d'information géographique interopérable. GeoDCAT-AP est son profil d'application pour les catalogues de données, et eCH-0271 implante cette infrastructure en Suisse selon la norme ISO 19115-3.

### Conventions d'affichage

- Éléments en **gras** : éléments obligatoires selon INSPIRE
- Éléments normaux : éléments optionnels
- *Éléments en italique* : relations vers d'autres ressources ou conditions spéciales
- Dans la colonne **Statut**, la mention *(Relation)* indique qu'un élément est une relation

## H.1 Données géographiques

Le tableau suivant liste les éléments de métadonnées obligatoires selon la directive INSPIRE et leur correspondance avec eCH-0271 (ISO 19115-3).

| Métadonnées INSPIRE | GeoDCAT-AP | eCH-0271 | Statut |
|---|---|---|---|
| Intitulé de la ressource | `dct:title` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.title` | **Obligatoire** |
| Résumé de la ressource | `dct:description` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.abstract` | **Obligatoire** |
| Type de ressource | `dct:type` | `CHE_MD_Metadata.metadataScope > MD_MetadataScope.resourceScope` | **Obligatoire** |
| Localisateur de la ressource | `dcat:landingPage` ou `dcat:accessURL` ou `foaf:page` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.onLineResource > CI_OnlineResource.linkage` | Optionnel |
| Identificateur de ressource unique | `dct:identifier` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.identifier > MD_Identifier` | Optionnel |
| Langue de la ressource | `dct:language` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.defaultLocale > PT_Locale` | **Obligatoire** |
| Catégorie thématique | `dct:subject` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.topicCategory > MD_TopicCategoryCode` | **Obligatoire** |
| Mots clés | `dcat:keyword` ou `dcat:theme` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.descriptiveKeywords > MD_Keywords` | **Obligatoire** |
| Rectangle de délimitation géographique | `dct:spatial` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.geographicElement > EX_GeographicExtent > EX_GeographicBoundingBox` | **Obligatoire** |
| Référence temporelle | `dct:temporal` ou `dct:issued` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.temporalElement > EX_TemporalExtent` | Optionnel |
| Généalogie | `dct:provenance` | `CHE_MD_Metadata.resourceLineage > LI_Lineage.statement` | Optionnel |
| Résolution spatiale | `dcat:spatialResolutionInMeters` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.spatialResolution > MD_Resolution.distance` | Optionnel |
| Conformité | `dct:conformsTo` | `CHE_MD_Metadata.dataQualityInfo > DQ_DataQuality.report > DQ_DomainConsistency.result > DQ_ConformanceResult` | **Obligatoire** |
| Conditions applicables à l’accès et à l’utilisation | `dct:license` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.resourceConstraints > CHE_MD_LegalConstraints.useConstraints` | **Obligatoire** |
| Restrictions concernant l’accès public | `dct:accessRights` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.resourceConstraints > CHE_MD_LegalConstraints.accessConstraints` | **Obligatoire** |
| Organisation responsable | `dct:publisher` ou `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.pointOfContact > CI_Responsibility` | Optionnel |
| Point de contact des métadonnées | Voir « Organisation responsable » | `CHE_MD_Metadata.contact > CI_Responsibility` | **Obligatoire** |
| Date des métadonnées | `dct:modified` | `CHE_MD_Metadata.dateInfo` | **Obligatoire** |
| Langue des métadonnées | `dct:language` | `CHE_MD_Metadata.defaultLocale > PT_Locale` | **Obligatoire** |

## H.2 Services de données géographiques

Les distributions décrivent les modes d'accès aux données géospatiales (services web, fichiers téléchargeables, etc.).

| Métadonnées INSPIRE | GeoDCAT-AP | eCH-0271 | Statut |
|---|---|---|---|
| Intitulé de la ressource | `dct:title` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.citation > CI_Citation.title` | **Obligatoire** |
| Résumé de la ressource | `dct:description` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.abstract` | **Obligatoire** |
| Type de ressource | `dct:type` | `CHE_MD_Metadata.metadataScope > MD_MetadataScope.resourceScope` | **Obligatoire** |
| Localisateur de la ressource | `dcat:endpointDescription`, `dcat:accessURL` ou `dcat:endpointURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource` | **Obligatoire** |
| Ressource couplée | `dcat:servesDataset` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.operatesOn` | Optionnel |
| Type de service de données géographiques | `dct:type` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.serviceType` | **Obligatoire** |
| Mots clés | `dcat:keyword` ou `dcat:theme` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.descriptiveKeywords > MD_Keywords` | Optionnel |
| Rectangle de délimitation géographique | `dct:spatial` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.extent > EX_Extent.geographicElement > EX_GeographicExtent > EX_GeographicBoundingBox` | **Obligatoire** |
| Référence temporelle | `dct:temporal` ou `dct:issued` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.extent > EX_Extent.temporalElement > EX_TemporalExtent` | Optionnel |
| Résolution spatiale | `dcat:spatialResolutionInMeters` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification > MD_Resolution.distance` | Optionnel |
| Conformité | `dct:conformsTo` | `CHE_MD_Metadata.dataQualityInfo > DQ_DataQuality.report > DQ_DomainConsistency.result > DQ_ConformanceResult` | **Obligatoire** |
| Conditions applicables à l’accès et à l’utilisation | `dct:license` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.resourceConstraints > CHE_MD_LegalConstraints.useConstraints` | **Obligatoire** |
| Restrictions concernant l’accès public | `dct:accessRights` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.resourceConstraints > CHE_MD_LegalConstraints.accessConstraints` | **Obligatoire** |
| Organisation responsable | `dct:publisher` ou `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.pointOfContact > CI_Responsibility` | Optionnel |
| Point de contact des métadonnées | Voir « Organisation responsable » | `CHE_MD_Metadata.contact > CI_Responsibility` | **Obligatoire** |
| Date des métadonnées | `dct:modified` | `CHE_MD_Metadata.dateInfo` | **Obligatoire** |
| Langue des métadonnées | `dct:language` | `CHE_MD_Metadata.defaultLocale > PT_Locale` | **Obligatoire** |

## Références

[5] Directive 2007/2/CE DU PARLEMENT EUROPÉEN ET DU CONSEIL du Conseil du 14 mars 2007 établissant une infrastructure d'information géographique dans la Communauté européenne (INSPIRE) – Version consolidée actuelle : 26.06.2019

[6] GeoDCAT-AP – Version 2.0.0 – A geospatial extension for the DCAT application profile for data portals in Europe – SEMIC – 23.12.2020
