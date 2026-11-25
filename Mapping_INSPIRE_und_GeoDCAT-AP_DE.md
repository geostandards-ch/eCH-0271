# Anhang H – Mapping INSPIRE und GeoDCAT-AP

## Einführung

Nachfolgend das Mapping zwischen:

- **[INSPIRE](https://op.europa.eu/en/web/eu-vocabularies/inspire)** [5] – Infrastructure for Spatial Information in the European Community
- **[GeoDCAT-AP](https://interoperable-europe.ec.europa.eu/collection/semic-support-centre/solution/geodcat-application-profile-data-portals-europe/release/300)** [6] – Geospatiale Erweiterung des DCAT-Anwendungsprofils für Datenportale in Europa
- **[eCH-0271](https://www.ech.ch/de/ech/ech-0271)** – Schweizer Standard für Geodatenmetadaten (ISO 19115-3:2018 Swiss profile)

INSPIRE ist eine europäische Richtlinie zur Schaffung einer interoperablen Geodateninfrastruktur. GeoDCAT-AP ist das entsprechende Anwendungsprofil für Datenkatalog, und eCH-0271 implementiert diese Infrastruktur in der Schweiz gemäß ISO 19115-3.

### Anzeigekonventionen

- Elemente in **Fettdruck** : obligatorische Elemente gemäß INSPIRE
- Normale Elemente : optionale Elemente
- *Elemente in Kursivdruck* : Beziehungen zu anderen Ressourcen oder spezielle Bedingungen
- In der Spalte **Verbindlichkeit** kennzeichnet *(Beziehung)* einen Beziehungseintrag

## H.1 Geodatensätze

Die folgende Tabelle listet die obligatorischen Metadatenelemente gemäß INSPIRE-Richtlinie und ihre Entsprechungen in eCH-0271 (ISO 19115-3).

| INSPIRE Metadaten | GeoDCAT-AP | eCH-0271 | Verbindlichkeit |
|---|---|---|---|
| Ressourcenbezeichnung | `dct:title` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.title` | **Verpflichtend** |
| Ressourcenüberblick | `dct:description` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.abstract` | **Verpflichtend** |
| Ressourcenart | `dct:type` | `CHE_MD_Metadata.metadataScope > MD_MetadataScope.resourceScope` | **Verpflichtend** |
| Ressourcenverweis | `dcat:landingPage`, `dcat:accessURL` oder `foaf:page` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.onLineResource > CI_OnlineResource.linkage` | Optional |
| Eindeutiger Ressourcenbezeichner | `dct:identifier` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.identifier > MD_Identifier` | Optional |
| Ressourcensprache | `dct:language` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.defaultLocale > PT_Locale` | **Verpflichtend** |
| Themenkategorie | `dct:subject` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.topicCategory > MD_TopicCategoryCode` | **Verpflichtend** |
| Schlüsselwort | `dcat:keyword` oder `dcat:theme` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.descriptiveKeywords > MD_Keywords` | **Verpflichtend** |
| Geografisches Begrenzungsrechteck | `dct:spatial` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.geographicElement > EX_GeographicExtent > EX_GeographicBoundingBox` | **Verpflichtend** |
| Zeitbezug | `dct:temporal` oder `dct:issued` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.temporalElement > EX_TemporalExtent` | Optional |
| Herkunft | `dct:provenance` | `CHE_MD_Metadata.resourceLineage > LI_Lineage.statement` | Optional |
| Räumliche Auflösung | `dcat:spatialResolutionInMeters` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.spatialResolution > MD_Resolution.distance` | Optional |
| Übereinstimmung | `dct:conformsTo` | `CHE_MD_Metadata.dataQualityInfo > DQ_DataQuality.report > DQ_DomainConsistency.result > DQ_ConformanceResult` | **Verpflichtend** |
| Zugangs- und Nutzungsbedingungen | `dct:license` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.resourceConstraints > CHE_MD_LegalConstraints.useConstraints` | **Verpflichtend** |
| Beschränkungen des öffentlichen Zugangs | `dct:accessRights` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.resourceConstraints > CHE_MD_LegalConstraints.accessConstraints` | **Verpflichtend** |
| Zuständige Stelle | `dct:publisher` oder `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.pointOfContact > CI_Responsibility` | Optional |
| Kontakt für die Metadaten | Siehe «Zuständige Stelle» | `CHE_MD_Metadata.contact > CI_Responsibility` | **Verpflichtend** |
| Datum der Metadaten | `dct:modified` | `CHE_MD_Metadata.dateInfo` | **Verpflichtend** |
| Sprache der Metadaten | `dct:language` | `CHE_MD_Metadata.defaultLocale > PT_Locale` | **Verpflichtend** |

## H.2 Geodatendienste

Distributionen beschreiben die Zugriffsmöglichkeiten auf Geodaten (Web-Services, herunterladbare Dateien usw.).

| INSPIRE Metadaten | GeoDCAT-AP | eCH-0271 | Verbindlichkeit |
|---|---|---|---|
| Ressourcenbezeichnung | `dct:title` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.citation > CI_Citation.title` | **Verpflichtend** |
| Ressourcenüberblick | `dct:description` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.abstract` | **Verpflichtend** |
| Ressourcenart | `dct:type` | `CHE_MD_Metadata.metadataScope > MD_MetadataScope.resourceScope` | **Verpflichtend** |
| Ressourcenverweis | `dcat:endpointDescription`, `dcat:accessURL` oder `dcat:endpointURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource` | **Verpflichtend** |
| Gekoppelte Ressource | `dcat:servesDataset` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.operatesOn` | Optional |
| Art des Geodatendienstes | `dct:type` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.serviceType` | **Verpflichtend** |
| Schlüsselwort | `dcat:keyword` oder `dcat:theme` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.descriptiveKeywords > MD_Keywords` | Optional |
| Geografisches Begrenzungsrechteck | `dct:spatial` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.extent > EX_Extent.geographicElement > EX_GeographicExtent > EX_GeographicBoundingBox` | **Verpflichtend** |
| Zeitbezug | `dct:temporal` oder `dct:issued` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.extent > EX_Extent.temporalElement > EX_TemporalExtent` | Optional |
| Räumliche Auflösung | `dcat:spatialResolutionInMeters` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification > MD_Resolution.distance` | Optional |
| Übereinstimmung | `dct:conformsTo` | `CHE_MD_Metadata.dataQualityInfo > DQ_DataQuality.report > DQ_DomainConsistency.result > DQ_ConformanceResult` | **Verpflichtend** |
| Zugangs- und Nutzungsbedingungen | `dct:license` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.resourceConstraints > CHE_MD_LegalConstraints.useConstraints` | **Verpflichtend** |
| Beschränkungen des öffentlichen Zugangs | `dct:accessRights` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.resourceConstraints > CHE_MD_LegalConstraints.accessConstraints` | **Verpflichtend** |
| Zuständige Stelle | `dct:publisher` oder `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.pointOfContact > CI_Responsibility` | Optional |
| Kontakt für die Metadaten | Siehe «Zuständige Stelle» | `CHE_MD_Metadata.contact > CI_Responsibility` | **Verpflichtend** |
| Datum der Metadaten | `dct:modified` | `CHE_MD_Metadata.dateInfo` | **Verpflichtend** |
| Sprache der Metadaten | `dct:language` | `CHE_MD_Metadata.defaultLocale > PT_Locale` | **Verpflichtend** |

## Referenzen

[5] Directive 2007/2/CE DU PARLEMENT EUROPÉEN ET DU CONSEIL du Conseil du 14 mars 2007 établissant une infrastructure d'information géographique dans la Communauté européenne (INSPIRE) – Version consolidée actuelle : 26.06.2019

[6] GeoDCAT-AP – Version 2.0.0 – A geospatial extension for the DCAT application profile for data portals in Europe – SEMIC – 23.12.2020
