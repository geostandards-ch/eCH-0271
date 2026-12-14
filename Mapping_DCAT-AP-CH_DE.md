# Anhang J – Mapping DCAT-AP-CH

## Einführung

Nachfolgend das Mapping zwischen:

- **[DCAT-AP-CH](https://www.ech.ch/de/ech/ech-0200/2.0.0)** [19] – DCAT Application Profile for Data Portals in Switzerland (eCH-0200)
- **[eCH-0271](https://www.ech.ch/de/ech/ech-0271)** – Schweizer Profil für Geometadaten (basiert auf dem Standard ISO 19115-3:2018 Geographic information -- Metadata)

Dieses Mapping basiert auf der Transformationsdatei **dcat-ap-ch-core-dataset.xsl**, die eCH-0271-Metadaten (ISO 19115-3.2018.che) in RDF DCAT-AP-CH konvertiert.

### Anzeigekonventionen

- Elemente in **Fettdruck** : obligatorische Elemente (DCAT-AP-CH)
- Normale Elemente : optionale Elemente
- *Elemente in Kursivdruck* : Beziehungen zu anderen Ressourcen oder spezielle Bedingungen
- In der Spalte **Verbindlichkeit** kennzeichnet *(Beziehung)* einen Beziehungseintrag

## J.1 DCAT-AP-CH Dataset

Ein Dataset ist die zentrale Ressource in DCAT-AP-CH. Dieser Abschnitt zeigt, wie Dataset-Elemente in DCAT-AP-CH zu eCH-0271 gemäß der in dcat-ap-ch-core-dataset.xsl definierten Transformation zugeordnet werden.

| Metadaten | DCAT-AP-CH | eCH-0271 | Verbindlichkeit |
|---|---|---|---|
| Titel | `dct:title` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.title` | **Verpflichtend** |
| Beschreibung | `dct:description` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.abstract` | **Verpflichtend** |
| Kontakt | `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = pointOfContact)* | **Verpflichtend** |
| *Herausgeber* | `dct:publisher` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = publisher)* | **Verpflichtend** (Beziehung) |
| Eindeutiger Ressourcenbezeichner | `dct:identifier` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.identifier > MD_Identifier.code` | **Verpflichtend** |
| Kategorie | `dcat:theme` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.topicCategory > MD_TopicCategoryCode` | **Verpflichtend** |
| Schlagwort | `dct:keyword` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.descriptiveKeywords > MD_Keywords` | Optional |
| Startseite | `dcat:landingPage` | `1) CHE_MD_Metadata.distributionInfo > ... > MD_DigitalTransferOptions.onLine > CI_OnlineResource.linkage` *(erste Ressource mit Protokoll beginnend mit `WWW:LINK`)*; andernfalls `2) mdb:contact > ... > cit:onlineResource > CI_OnlineResource.linkage` *(erste `WWW:LINK`-Ressource)* | Optional |
| Sprachen | `dct:language` | `mdb:defaultLocale > lan:language` und `mdb:otherLocale > lan:language` | Optional |
| Veröffentlichungsdatum | `dct:issued` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.date` *(CI_DateTypeCode = publication oder creation)* | **Verpflichtend** |
| Aktualisierungsdatum | `dct:modified` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.date` *(CI_DateTypeCode = revision)* | **Verpflichtend** |
| *Räumliche Abdeckung* | `dct:spatial` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.geographicElement > EX_GeographicExtent > EX_GeographicBoundingBox` | Optional (Beziehung) |
| *Zeitliche Abdeckung* | `dct:temporal` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.temporalElement > EX_TemporalExtent` *(mit startDate und endDate)* | Optional (Beziehung) |
| Aktualisierungshäufigkeit | `dct:accrualPeriodicity` | `mdb:identificationInfo > maintenanceInformation > MD_MaintenanceInformation.maintenanceAndUpdateFrequency` | Optional |
| *Distribution* | `dcat:distribution` | `CHE_MD_Metadata.distributionInfo` | **Verpflichtend** (Beziehung) |
| Beziehung zu anderen Ressourcen | *`dcat:qualifiedRelation`* | *Zugehörige Beziehungen im Katalog* | Optional |
| Konformität mit Standards | `dct:conformsTo` | `mrc:featureCatalogueCitation > ... > cit:onlineResource > CI_OnlineResource.linkage` | Optional |

## J.2 DCAT-AP-CH Distribution

Eine Distribution beschreibt einen spezifischen Zugang zu einem Dataset. Dieser Abschnitt zeigt, wie eCH-0271-Distributionen zu DCAT-AP-CH zugeordnet werden. Distributionen werden nur für Online-Ressourcen (onLine) erstellt, die Geodatenformaten entsprechen.

| Metadaten | DCAT-AP-CH | eCH-0271 | Verbindlichkeit |
|---|---|---|---|
| Zugangs-URL | `dcat:accessURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource` | **Verpflichtend** |
| Download-URL | `dcat:downloadURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource.linkage` *(wenn das Protokoll mit « WWW:DOWNLOAD » beginnt)* | Optional |
| *Lizenz* | `dct:license` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.resourceConstraints > CHE_MD_LegalConstraints.otherConstraints` | **Verpflichtend** (Beziehung) |
| Titel | `dct:title` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.title` | Optional |
| Beschreibung | `dct:description` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.description` | Optional |
| Format | `dct:format` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.distributionFormat` *(abgeleitet vom Protokoll/URL)* | Optional |
| IANA-Medientyp | `dcat:mediaType` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` *(abgeleitet vom Protokoll)* | Optional |
| Verfügbarkeit | `dcatap:availability` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.status > MD_ProgressCode` | Optional |
| Veröffentlichungsdatum | `dct:issued` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.date` *(CI_DateTypeCode = publication oder creation)* | Optional |
| Aktualisierungsdatum | `dct:modified` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.date` *(CI_DateTypeCode = revision)* | Optional |
| Sprachen | `dct:language` | `mdb:defaultLocale > lan:language` und `mdb:otherLocale > lan:language` | Optional |
| Nutzungsbestimmungen | `dct:rights` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.resourceConstraints` | Optional |

## J.3 DCAT-AP-CH Service

| Metadaten | DCAT-AP-CH | eCH-0271 | Verbindlichkeit |
|---|---|---|---|
| Titel | `dct:title` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.citation > CI_Citation.title` | **Verpflichtend** |
| URL des Endpunktes | `dcat:endPointURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource.linkage` oder `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.containsOperations > SV_OperationMetadata.connectPoint > CI_OnLineResource.linkage` | **Verpflichtend** |
| Kontakt | `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = pointOfContact)* | Optional |
| *Herausgeber* | `dct:publisher` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = publisher)* | Optional (Beziehung) |
| Beschreibung des Endpunktes | `dcat:endPointDescription` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource.description` oder `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.containsOperations > SV_OperationMetadata.operationDescription` *(mit operationName = GetCapabilities)* | Optional |
| *Gelieferte Datensätze* | `dcat:servesDataset` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.operatesOn` | Optional (Beziehung) |
| *Lizenz* | `dct:license` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.resourceConstraints > CHE_MD_LegalConstraints.otherConstraints` | Optional (Beziehung) |

## J.4 Erkannte Datenformate

DCAT-AP-CH-Distributionen werden nur für die folgenden Protokolle/Formate erstellt (wie in dcat-ap-ch-core-dataset.xsl definiert):

**Geodaten- und Datenformate:**
- `WWW:DOWNLOAD-1.0-http--download` (Web-Download)
- `OGC:WMS` (Web Map Service)
- `OGC:WMTS` (Web Map Tile Service)
- `OGC:WFS` (Web Feature Service)
- `OGC:WCS` (Web Coverage Service)
- `OGC:CSW` (Catalog Service for the Web)
- `OGC:WPS` (Web Processing Service)
- `JSON`, `JSON-LD`, `GeoJSON`, `CSV`, `GML`, `KML`, `Shapefile`, `GeoPackage`, `GeoTIFF`, `TIFF`, `PDF`, `DXF`, `DWG`, `XTF`, `ITF`, `INTERLIS`, `GeoParquet`, `TXT`

---

## Referenzen

[18] DCAT-AP 3.0, 14.06.2024

[19] DCAT-AP CH – Version 2 – A DCAT Application Profile for Switzerland, 26.08.2024
