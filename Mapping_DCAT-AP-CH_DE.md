# Anhang J – Mapping DCAT-AP-CH

## Einführung

Nachfolgend das Mapping zwischen:

- **[DCAT-AP-CH](https://www.ech.ch/de/ech/ech-0200/2.0.0)** [19] – Data Catalog Application Profile für die Schweiz (Schweizer National Open Data)
- **[eCH-0271](https://www.ech.ch/de/ech/ech-0271)** – Schweizer Standard für Geodatenmetadaten (ISO 19115-3:2018 Swiss profile)

Dieses Mapping basiert auf der Transformationsdatei **dcat-ap-ch-core-dataset.xsl**, die ISO 19115-3-Metadaten (eCH-0271) in RDF DCAT-AP-CH konvertiert.

### Anzeigekonventionen

- Elemente in **Fettdruck** : obligatorische Elemente (DCAT-AP-CH)
- Normale Elemente : optionale oder empfehlenswerte Elemente
- *Elemente in Kursivdruck* : Beziehungen zu anderen Ressourcen oder spezielle Bedingungen

## J.1 DCAT-AP-CH Dataset

Ein Dataset ist die zentrale Ressource in DCAT-AP-CH. Dieser Abschnitt zeigt, wie Dataset-Elemente in DCAT-AP-CH zu eCH-0271 gemäß der in dcat-ap-ch-core-dataset.xsl definierten Transformation zugeordnet werden.

| Status | DCAT-AP-CH Metadaten | Eigenschaft | Quelle eCH-0271 |
|---|---|---|---|
| **Obligatorisch** | **Identifier** | `dct:identifier` | `mdb:metadataIdentifier > mcc:code` |
| **Obligatorisch** | **Titel** | `dct:title` | `mdb:identificationInfo > mri:citation > cit:title` *(mehrsprachig)* |
| **Obligatorisch** | **Beschreibung** | `dct:description` | `mdb:identificationInfo > mri:abstract` *(mehrsprachig)* |
| **Obligatorisch** | **Herausgeber/Verantwortlicher für Veröffentlichung** | `dct:publisher` | `mdb:identificationInfo > pointOfContact > CI_Responsibility` *(Rolle = « publisher »)* |
| **Obligatorisch** | **Kontaktstelle** | `dcat:contactPoint` | `mdb:identificationInfo > pointOfContact > CI_Responsibility` *(Rolle = « pointOfContact »)* |
| **Obligatorisch** | **Veröffentlichungsdatum** | `dct:issued` | `mdb:identificationInfo > mri:citation > cit:date` *(Typ = « publication » oder « creation »)* |
| **Obligatorisch** | **Änderungsdatum** | `dct:modified` | `mdb:identificationInfo > mri:citation > cit:date` *(Typ = « revision »)* |
| **Obligatorisch** | **Thema/Kategorie** | `dcat:theme` | `mdb:identificationInfo > topicCategory` |
| Empfehlswert | Zielseite | `dcat:landingPage` | `mdb:identificationInfo > mri:citation > cit:onLineResource > cit:linkage` |
| Empfehlswert | Sprachen | `dct:language` | `mdb:defaultLocale > lan:language` und `mdb:otherLocale > lan:language` |
| Optionnal | Stichwörter | `dcat:keyword` | `mdb:identificationInfo > descriptiveKeywords > MD_Keywords` |
| Optionnal | Räumliche Ausdehnung | `dct:spatial` | `mdb:identificationInfo > extent > EX_GeographicBoundingBox` |
| Optionnal | Zeitliche Ausdehnung | `dct:temporal` | `mdb:identificationInfo > extent > EX_TemporalExtent` *(mit startDate und endDate)* |
| Optionnal | Aktualisierungshäufigkeit | `dct:accrualPeriodicity` | `mdb:identificationInfo > maintenanceInformation > MD_MaintenanceInformation.maintenanceAndUpdateFrequency` |
| **Obligatorisch** | **Distribution** | *`dcat:distribution`* | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` |
| Optionnal | Beziehung zu anderen Ressourcen | *`dcat:qualifiedRelation`* | *Zugehörige Beziehungen im Katalog* |
| Optionnal | Konformität mit Standards | `dct:conformsTo` | `mdb:identificationInfo > spatialRepresentationInfo > MD_SpatialRepresentation` |

## J.2 DCAT-AP-CH Distribution

Eine Distribution beschreibt einen spezifischen Zugang zu einem Dataset. Dieser Abschnitt zeigt, wie eCH-0271-Distributionen zu DCAT-AP-CH zugeordnet werden. Distributionen werden nur für Online-Ressourcen (onLine) erstellt, die Geodatenformaten entsprechen.

| Status | DCAT-AP-CH Metadaten | Eigenschaft | Quelle eCH-0271 |
|---|---|---|---|
| **Obligatorisch** | **Zugriffs-URL** | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > cit:linkage` |
| Konditional | Download-URL | `dcat:downloadURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > cit:linkage` *(wenn das Protokoll mit « WWW:DOWNLOAD » beginnt)* |
| Empfehlswert | Titel | `dct:title` | `mdb:distributionInfo > MD_Distribution.transferOptions > cit:name` |
| Optionnal | Beschreibung | `dct:description` | `mdb:distributionInfo > MD_Distribution.transferOptions > cit:description` |
| Empfehlswert | Format | `dct:format` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.distributionFormat` *(abgeleitet vom Protokoll/URL)* |
| Empfehlswert | IANA-Medientyp | `dcat:mediaType` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` *(abgeleitet vom Protokoll)* |
| **Obligatorisch** | **Rechte/Lizenz** | `dct:license` `dct:rights` | `mdb:identificationInfo > resourceConstraints > CHE_MD_LegalConstraints.otherConstraints` |
| Empfehlswert | Veröffentlichungsdatum | `dct:issued` | `mdb:identificationInfo > mri:citation > cit:date` *(Typ = « publication » oder « creation »)* |
| Empfehlswert | Änderungsdatum | `dct:modified` | `mdb:identificationInfo > mri:citation > cit:date` *(Typ = « revision »)* |
| Empfehlswert | Sprachen | `dct:language` | `mdb:defaultLocale > lan:language` und `mdb:otherLocale > lan:language` |

## J.3 Erkannte Datenformate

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
