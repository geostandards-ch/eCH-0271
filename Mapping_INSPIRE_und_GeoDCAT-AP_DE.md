# Anhang H – Mapping INSPIRE und GeoDCAT-AP

## Einführung

Nachfolgend das Mapping zwischen:

- **[INSPIRE](https://op.europa.eu/en/web/eu-vocabularies/inspire)** [5] – Infrastructure for Spatial Information in the European Community
- **[GeoDCAT-AP](https://interoperable-europe.ec.europa.eu/collection/semic-support-centre/solution/geodcat-application-profile-data-portals-europe/release/300)** [6] – Geospatiale Erweiterung des DCAT-Anwendungsprofils für Datenportale in Europa
- **[eCH-0271](https://www.ech.ch/de/ech/ech-0271)** – Schweizer Standard für Geodatenmetadaten (ISO 19115-3:2018 Swiss profile)

INSPIRE ist eine europäische Richtlinie zur Schaffung einer interoperablen Geodateninfrastruktur. GeoDCAT-AP ist das entsprechende Anwendungsprofil für Datenkatalog, und eCH-0271 implementiert diese Infrastruktur in der Schweiz gemäß ISO 19115-3.

### Anzeigekonventionen

- Elemente in **Fettdruck** : obligatorische Elemente gemäß INSPIRE
- Normale Elemente : optionale oder empfehlenswerte Elemente
- *Elemente in Kursivdruck* : Beziehungen zu anderen Ressourcen oder spezielle Bedingungen

## H.1 INSPIRE-Metadatenelemente

Die folgende Tabelle listet die obligatorischen Metadatenelemente gemäß INSPIRE-Richtlinie und ihre Entsprechungen in eCH-0271 (ISO 19115-3).

| Status | INSPIRE-Element | GeoDCAT-AP Eigenschaft | Quelle eCH-0271 |
|---|---|---|---|
| **Obligatorisch** | **Titel** | `dct:title` | `mdb:identificationInfo > mri:citation > cit:title` *(mehrsprachig)* |
| **Obligatorisch** | **Zusammenfassung** | `dct:description` | `mdb:identificationInfo > mri:abstract` *(mehrsprachig)* |
| **Obligatorisch** | **Thematische Klassifizierung** | `dcat:theme` | `mdb:identificationInfo > topicCategory` |
| **Obligatorisch** | **Schlüsselwort** | `dcat:keyword` | `mdb:identificationInfo > descriptiveKeywords > MD_Keywords` |
| **Obligatorisch** | **Räumliche Ausdehnung** | `dct:spatial` | `mdb:identificationInfo > extent > EX_GeographicBoundingBox` |
| **Obligatorisch** | **Sprache** | `dct:language` | `mdb:defaultLocale > lan:language` und `mdb:otherLocale > lan:language` |
| **Obligatorisch** | **Erstellung/Veröffentlichungsdatum** | `dct:issued` | `mdb:identificationInfo > mri:citation > cit:date` *(Typ = « publication » oder « creation »)* |
| **Obligatorisch** | **Änderungsdatum** | `dct:modified` | `mdb:identificationInfo > mri:citation > cit:date` *(Typ = « revision »)* |
| **Obligatorisch** | **Kontaktstelle** | `dcat:contactPoint` | `mdb:identificationInfo > pointOfContact > CI_Responsibility` |
| **Obligatorisch** | **Konformität** | `dct:conformsTo` | `mdb:identificationInfo > spatialRepresentationInfo` *(ISO 19115-3)* |
| **Obligatorisch** | **Zugangs- und Nutzungsbedingungen** | `dct:accessRights` `dct:license` | `mdb:identificationInfo > resourceConstraints > CHE_MD_LegalConstraints` |
| **Obligatorisch** | **Verantwortlicher für Metadaten** | `dcat:contactPoint` | `mdb:contact > CI_Responsibility` |
| **Obligatorisch** | **Metadaten-Datum** | `dct:issued` | `mdb:dateInfo > cit:date` |
| **Obligatorisch** | **Hierarchische Ebene** | *`dcat:type`* | `mdb:hierarchyLevel > MD_ScopeCode` |
| Empfehlswert | Eindeutiger Identifikator | `dct:identifier` | `mdb:metadataIdentifier > mcc:code` |
| Empfehlswert | Zeitliche Ausdehnung | `dct:temporal` | `mdb:identificationInfo > extent > EX_TemporalExtent` *(mit startDate und endDate)* |
| Empfehlswert | Koordinatensystem | *`dct:conformsTo`* | `mdb:identificationInfo > spatialRepresentationInfo > MD_GridSpatialRepresentation` |
| Optionnal | Aktualisierungshäufigkeit | `dct:accrualPeriodicity` | `mdb:identificationInfo > maintenanceInformation > MD_MaintenanceInformation.maintenanceAndUpdateFrequency` |
| Optionnal | Herausgeber/Produzent | `dct:publisher` | `mdb:identificationInfo > mri:credit` oder `mdb:identificationInfo > pointOfContact > CI_Responsibility` *(Rolle = « publisher »)* |
| Optionnal | Einschränkung des öffentlichen Zugriffs | `dct:accessRights` | `mdb:identificationInfo > resourceConstraints > MD_RestrictionCode` |

## H.2 Verteilungselemente

Distributionen beschreiben die Zugriffsmöglichkeiten auf Geodaten (Web-Services, herunterladbare Dateien usw.).

| Status | Verteilungselement | GeoDCAT-AP Eigenschaft | Quelle eCH-0271 |
|---|---|---|---|
| **Obligatorisch** | **Zugriffs-URL** | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > cit:linkage` |
| Empfehlswert | Dateiformat | `dct:format` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.distributionFormat` |
| Empfehlswert | MIME-Typ | `dcat:mediaType` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` *(abgeleitet vom Protokoll)* |
| Optionnal | Servicebeschreibung | `dct:description` | `mdb:distributionInfo > MD_Distribution.transferOptions > cit:description` |
| Optionnal | Lizenz | `dct:license` | `mdb:identificationInfo > resourceConstraints > CHE_MD_LegalConstraints` |

## H.3 INSPIRE-Webservices

OGC-Webservices (WMS, WFS, WCS usw.) spielen eine zentrale Rolle in INSPIRE für den Zugriff auf Geodaten.

| Service-Typ | GeoDCAT-AP Eigenschaft | Quelle eCH-0271 | Beschreibung |
|---|---|---|---|
| **WMS** *(Web Map Service)* | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` | Ermöglicht Visualisierung der Daten in Kartenform |
| **WFS** *(Web Feature Service)* | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` | Ermöglicht Download von Vektordaten |
| **WCS** *(Web Coverage Service)* | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` | Ermöglicht Download von Raster-/Rasterdaten |
| **CSW** *(Catalog Service for the Web)* | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` | Ermöglicht Entdeckung von INSPIRE-Webservices |

---

## Referenzen

[5] Directive 2007/2/CE DU PARLEMENT EUROPÉEN ET DU CONSEIL du Conseil du 14 mars 2007 établissant une infrastructure d'information géographique dans la Communauté européenne (INSPIRE) – Version consolidée actuelle : 26.06.2019

[6] GeoDCAT-AP – Version 2.0.0 – A geospatial extension for the DCAT application profile for data portals in Europe – SEMIC – 23.12.2020
