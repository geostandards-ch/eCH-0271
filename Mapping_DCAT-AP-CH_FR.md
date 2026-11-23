# Annexe J – Mapping DCAT-AP-CH

## Introduction

Ci-après le mapping entre :

- **[DCAT-AP-CH](https://www.ech.ch/fr/ech/ech-0200/2.0.0)** [19] – Data Catalog Application Profile for Switzerland (Swiss National Open Data)
- **[eCH-0271](https://www.ech.ch/fr/ech/ech-0271)** – Standard Swiss pour les métadonnées géospatiales (ISO 19115-3:2018 Swiss profile)

Ce mapping est basé sur le fichier de transformation **dcat-ap-ch-core-dataset.xsl** qui convertit les métadonnées ISO 19115-3 (eCH-0271) en RDF DCAT-AP-CH.

### Conventions d'affichage

- Éléments en **gras** : éléments obligatoires (DCAT-AP-CH)
- Éléments normaux : éléments optionnels ou recommandés
- *Éléments en italique* : relations vers d'autres ressources ou conditions spéciales

## J.1 DCAT-AP-CH Dataset

Un Dataset (ensemble de données) est la ressource centrale dans DCAT-AP-CH. Cette section montre comment mapper les éléments du Dataset DCAT-AP-CH vers eCH-0271, selon la transformation définie dans dcat-ap-ch-core-dataset.xsl.

| Statut | Métadonnées DCAT-AP-CH | Propriété | Source eCH-0271 |
|---|---|---|---|
| **Obligatoire** | **Identifiant** | `dct:identifier` | `mdb:metadataIdentifier > mcc:code` |
| **Obligatoire** | **Intitulé** | `dct:title` | `mdb:identificationInfo > mri:citation > cit:title` *(multilingue)* |
| **Obligatoire** | **Description** | `dct:description` | `mdb:identificationInfo > mri:abstract` *(multilingue)* |
| **Obligatoire** | **Éditeur/Responsable de publication** | `dct:publisher` | `mdb:identificationInfo > pointOfContact > CI_Responsibility` *(rôle = « publisher »)* |
| **Obligatoire** | **Point de contact** | `dcat:contactPoint` | `mdb:identificationInfo > pointOfContact > CI_Responsibility` *(rôle = « pointOfContact »)* |
| **Obligatoire** | **Date de publication** | `dct:issued` | `mdb:identificationInfo > mri:citation > cit:date` *(type = « publication » ou « creation »)* |
| **Obligatoire** | **Date de modification** | `dct:modified` | `mdb:identificationInfo > mri:citation > cit:date` *(type = « revision »)* |
| **Obligatoire** | **Thème/Catégorie** | `dcat:theme` | `mdb:identificationInfo > topicCategory` |
| Recommandé | Page de destination | `dcat:landingPage` | `mdb:identificationInfo > mri:citation > cit:onLineResource > cit:linkage` |
| Recommandé | Langues | `dct:language` | `mdb:defaultLocale > lan:language` et `mdb:otherLocale > lan:language` |
| Optionnel | Mots clés | `dcat:keyword` | `mdb:identificationInfo > descriptiveKeywords > MD_Keywords` |
| Optionnel | Étendue spatiale | `dct:spatial` | `mdb:identificationInfo > extent > EX_GeographicBoundingBox` |
| Optionnel | Étendue temporelle | `dct:temporal` | `mdb:identificationInfo > extent > EX_TemporalExtent` *(avec startDate et endDate)* |
| Optionnel | Fréquence de mise à jour | `dct:accrualPeriodicity` | `mdb:identificationInfo > maintenanceInformation > MD_MaintenanceInformation.maintenanceAndUpdateFrequency` |
| **Obligatoire** | **Distribution** | *`dcat:distribution`* | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` |
| Optionnel | Relation avec autres ressources | *`dcat:qualifiedRelation`* | *Relations associées dans le catalogue* |
| Optionnel | Conformité aux normes | `dct:conformsTo` | `mdb:identificationInfo > spatialRepresentationInfo > MD_SpatialRepresentation` |

## J.2 DCAT-AP-CH Distribution

Une Distribution décrit un accès spécifique à un Dataset. Cette section montre comment les distributions eCH-0271 sont mappées vers DCAT-AP-CH. Les distributions sont créées uniquement pour les ressources en ligne (onLine) correspondant aux formats de données géospatiales.

| Statut | Métadonnées DCAT-AP-CH | Propriété | Source eCH-0271 |
|---|---|---|---|
| **Obligatoire** | **URL d'accès** | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > cit:linkage` |
| Conditionnel | URL de téléchargement | `dcat:downloadURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > cit:linkage` *(si le protocole commence par « WWW:DOWNLOAD »)* |
| Recommandé | Intitulé | `dct:title` | `mdb:distributionInfo > MD_Distribution.transferOptions > cit:name` |
| Optionnel | Description | `dct:description` | `mdb:distributionInfo > MD_Distribution.transferOptions > cit:description` |
| Recommandé | Format | `dct:format` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.distributionFormat` *(dérivé du protocole/URL)* |
| Recommandé | Type de média (IANA) | `dcat:mediaType` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` *(dérivé du protocole)* |
| **Obligatoire** | **Droits/Licence** | `dct:license` `dct:rights` | `mdb:identificationInfo > resourceConstraints > CHE_MD_LegalConstraints.otherConstraints` |
| Recommandé | Date de publication | `dct:issued` | `mdb:identificationInfo > mri:citation > cit:date` *(type = « publication » ou « creation »)* |
| Recommandé | Date de modification | `dct:modified` | `mdb:identificationInfo > mri:citation > cit:date` *(type = « revision »)* |
| Recommandé | Langues | `dct:language` | `mdb:defaultLocale > lan:language` et `mdb:otherLocale > lan:language` |

## J.3 Formats de données reconnus

Les distributions DCAT-AP-CH ne sont créées que pour les protocoles/formats suivants (tels que définis dans dcat-ap-ch-core-dataset.xsl) :

**Formats géospatiales et données:**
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
