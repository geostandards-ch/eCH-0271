# Annexe J – Mapping DCAT-AP-CH

## Introduction

Ci-après le mapping entre :

- **[DCAT-AP-CH](https://www.ech.ch/fr/ech/ech-0200/2.0.0)** [19] – Data Catalog Application Profile for Switzerland (Swiss National Open Data)
- **[eCH-0271](https://www.ech.ch/fr/ech/ech-0271)** – Profil suisse pour les géométadonnées (basé sur la norme ISO 19115-3:2018 Geographic information -- Metadata)

Ce mapping repose sur le fichier de transformation **dcat-ap-ch-core-dataset.xsl**, qui convertit les métadonnées eCH-0271 (ISO 19115-3.2018.che) au format RDF DCAT-AP-CH.

### Conventions d'affichage

- Éléments en **gras** : éléments obligatoires (DCAT-AP-CH)
- Éléments normaux : éléments optionnels
- *Éléments en italique* : relations vers d'autres ressources ou conditions spéciales
- Dans la colonne **Statut**, la mention *(Relation)* indique qu'un élément est une relation

## J.1 DCAT-AP-CH Dataset

Un Dataset (ensemble de données) est la ressource centrale dans DCAT-AP-CH. Cette section montre comment mapper les éléments du Dataset DCAT-AP-CH vers eCH-0271, selon la transformation définie dans dcat-ap-ch-core-dataset.xsl.

| Métadonnées | DCAT-AP-CH | eCH-0271 | Statut |
|---|---|---|---|
| Intitulé de la ressource | `dct:title` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.title` | **Obligatoire** |
| Résumé de la ressource | `dct:description` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.abstract` | **Obligatoire** |
| Organisation responsable | `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = pointOfContact)* | **Obligatoire** |
| *Responsable de la publication* | `dct:publisher` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = publisher)* | **Obligatoire** (Relation) |
| Identifiant de la ressource | `dct:identifier` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.identifier > MD_Identifier.code` | **Obligatoire** |
| Catégorie thématique | `dcat:theme` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.topicCategory > MD_TopicCategoryCode` | **Obligatoire** |
| Mots clés | `dct:keyword` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.descriptiveKeywords > MD_Keywords` | Optionnel |
| Localisateur de la ressource | `dcat:landingPage` | `1) CHE_MD_Metadata.distributionInfo > ... > MD_DigitalTransferOptions.onLine > CI_OnlineResource.linkage` *(première ressource dont le protocole commence par `WWW:LINK`)* ; sinon `2) mdb:contact > ... > cit:onlineResource > CI_OnlineResource.linkage` *(première ressource `WWW:LINK`)* | Optionnel |
| Langues | `dct:language` | `mdb:defaultLocale > lan:language` et `mdb:otherLocale > lan:language` | Optionnel |
| Date de publication de la ressource | `dct:issued` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.date` *(CI_DateTypeCode = publication ou creation)* | **Obligatoire** |
| Date de modification de la ressource | `dct:modified` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.date` *(CI_DateTypeCode = revision)* | **Obligatoire** |
| *Référence spatiale* | `dct:spatial` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.geographicElement > EX_GeographicExtent > EX_GeographicBoundingBox` | Optionnel (Relation) |
| *Référence temporelle* | `dct:temporal` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.temporalElement > EX_TemporalExtent` *(avec startDate et endDate)* | Optionnel (Relation) |
| Fréquence de mise à jour | `dct:accrualPeriodicity` | `mdb:identificationInfo > maintenanceInformation > MD_MaintenanceInformation.maintenanceAndUpdateFrequency` | Optionnel |
| *Distribution* | `dcat:distribution` | `CHE_MD_Metadata.distributionInfo` | **Obligatoire** (Relation) |
| Relation avec autres ressources | *`dcat:qualifiedRelation`* | *Relations associées dans le catalogue* | Optionnel |
| Conformité aux normes | `dct:conformsTo` | `mrc:featureCatalogueCitation > ... > cit:onlineResource > CI_OnlineResource.linkage` | Optionnel |

## J.2 DCAT-AP-CH Distribution

Une Distribution décrit un accès spécifique à un Dataset. Cette section montre comment les distributions eCH-0271 sont mappées vers DCAT-AP-CH. Les distributions sont créées uniquement pour les ressources en ligne (onLine) correspondant aux formats de données géospatiales.

| Métadonnées | DCAT-AP-CH | eCH-0271 | Statut |
|---|---|---|---|
| URL de la distribution | `dct:accessURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource` | **Obligatoire** |
| URL de téléchargement | `dcat:downloadURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource.linkage` *(si le protocole commence par « WWW:DOWNLOAD »)* | Optionnel |
| *Licence de la distribution* | `dct:license` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.resourceConstraints > CHE_MD_LegalConstraints.otherConstraints` | **Obligatoire** (Relation) |
| Intitulé de la description | `dct:title` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.title` | Optionnel |
| Description de la distribution | `dct:description` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.description` | Optionnel |
| Format de la distribution | `dct:format` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.distributionFormat` *(dérivé du protocole/URL)* | Optionnel |
| Type de média (IANA) | `dcat:mediaType` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` *(dérivé du protocole)* | Optionnel |
| Disponibilité de la distribution | `dcatap:availability` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.status > MD_ProgressCode` | Optionnel |
| Date de publication | `dct:issued` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.date` *(CI_DateTypeCode = publication ou creation)* | Optionnel |
| Date de modification | `dct:modified` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.date` *(CI_DateTypeCode = revision)* | Optionnel |
| Langues | `dct:language` | `mdb:defaultLocale > lan:language` et `mdb:otherLocale > lan:language` | Optionnel |
| Droits associés à la distribution | `dct:rights` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.resourceConstraints` | Optionnel |

## J.3 DCAT-AP-CH Service

| Métadonnées | DCAT-AP-CH | eCH-0271 | Statut |
|---|---|---|---|
| Intitulé de la ressource | `dct:title` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.citation > CI_Citation.title` | **Obligatoire** |
| Terminaison (endpoint) du service | `dcat:endPointURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource.linkage` ou `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.containsOperations > SV_OperationMetadata.connectPoint > CI_OnLineResource.linkage` | **Obligatoire** |
| Organisation responsable | `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = pointOfContact)* | Optionnel |
| *Responsable de la publication* | `dct:publisher` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = publisher)* | Optionnel (Relation) |
| Description de la terminaison du service | `dcat:endPointDescription` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource.description` ou `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.containsOperations > SV_OperationMetadata.operationDescription` *(avec operationName = GetCapabilities)* | Optionnel |
| *Ressources sur lesquelles le service fonctionne* | `dcat:servesDataset` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.operatesOn` | Optionnel (Relation) |
| *Licence de la distribution* | `dct:license` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.resourceConstraints > CHE_MD_LegalConstraints.otherConstraints` | Optionnel (Relation) |

## J.4 Formats de données reconnus

Les distributions DCAT-AP-CH ne sont créées que pour les protocoles/formats suivants (tels que définis dans dcat-ap-ch-core-dataset.xsl) :

**Formats géospatiaux et données :**
- `WWW:DOWNLOAD-1.0-http--download` (Téléchargement web)
- `OGC:WMS` (Web Map Service)
- `OGC:WMTS` (Web Map Tile Service)
- `OGC:WFS` (Web Feature Service)
- `OGC:WCS` (Web Coverage Service)
- `OGC:CSW` (Catalog Service for the Web)
- `OGC:WPS` (Web Processing Service)
- `JSON`, `JSON-LD`, `GeoJSON`, `CSV`, `GML`, `KML`, `Shapefile`, `GeoPackage`, `GeoTIFF`, `TIFF`, `PDF`, `DXF`, `DWG`, `XTF`, `ITF`, `INTERLIS`, `GeoParquet`, `TXT`

---

## Références

[18] DCAT-AP 3.0, 14.06.2024

[19] DCAT-AP CH – Version 2 – A DCAT Application Profile for Switzerland, 26.08.2024
