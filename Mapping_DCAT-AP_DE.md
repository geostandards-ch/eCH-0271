# Anhang I – Mapping DCAT-AP

## Einführung

Nachfolgend das Mapping zwischen:

- **[DCAT-AP](https://interoperable-europe.ec.europa.eu/collection/semic-support-centre/dcat-ap)** [18] – Data Catalog Application Profile (DCAT-Anwendungsprofil für europäische Datenkatalog)
- **[eCH-0271](https://www.ech.ch/de/ech/ech-0271)** – Schweizer Standard für Geodatenmetadaten (ISO 19115-3:2018 Swiss profile)

DCAT-AP ist ein vereinfachtes Anwendungsprofil von DCAT für öffentliche Datenkatalog. Im Gegensatz zu INSPIRE (das speziell geospatial ist) gilt DCAT-AP für alle Arten öffentlicher Daten, einschließlich Geodaten über zusätzliche Vokabularien (GeoDCAT-AP).

### Anzeigekonventionen

- Elemente in **Fettdruck** : obligatorische Elemente gemäß DCAT-AP
- Normale Elemente : optionale oder empfehlenswerte Elemente
- *Elemente in Kursivdruck* : Beziehungen zu anderen Ressourcen oder spezielle Bedingungen

## I.1 DCAT-AP Dataset Elemente

Ein Dataset (Datensatz) ist die zentrale Ressource in DCAT-AP.

| Status | DCAT-AP-Element | RDF-Eigenschaft | Quelle eCH-0271 |
|---|---|---|---|
| **Obligatorisch** | **Titel** | `dct:title` | `mdb:identificationInfo > mri:citation > cit:title` *(mehrsprachig)* |
| **Obligatorisch** | **Beschreibung** | `dct:description` | `mdb:identificationInfo > mri:abstract` *(mehrsprachig)* |
| **Obligatorisch** | **Herausgeber/Verantwortlicher für Veröffentlichung** | `dct:publisher` | `mdb:identificationInfo > pointOfContact > CI_Responsibility` *(Rolle = « publisher »)* |
| **Obligatorisch** | **Thema/Kategorie** | `dcat:theme` | `mdb:identificationInfo > topicCategory` |
| **Obligatorisch** | **Distribution** | *`dcat:distribution`* | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` |
| Empfehlswert | Eindeutiger Identifikator | `dct:identifier` | `mdb:metadataIdentifier > mcc:code` |
| Empfehlswert | Schlüsselwort | `dcat:keyword` | `mdb:identificationInfo > descriptiveKeywords > MD_Keywords` |
| Empfehlswert | Sprache | `dct:language` | `mdb:defaultLocale > lan:language` und `mdb:otherLocale > lan:language` |
| Empfehlswert | Veröffentlichungsdatum | `dct:issued` | `mdb:identificationInfo > mri:citation > cit:date` *(Typ = « publication » oder « creation »)* |
| Empfehlswert | Änderungsdatum | `dct:modified` | `mdb:identificationInfo > mri:citation > cit:date` *(Typ = « revision »)* |
| Empfehlswert | Räumliche Ausdehnung | `dct:spatial` | `mdb:identificationInfo > extent > EX_GeographicBoundingBox` |
| Empfehlswert | Zeitliche Ausdehnung | `dct:temporal` | `mdb:identificationInfo > extent > EX_TemporalExtent` *(mit startDate und endDate)* |
| Optionnal | Kontaktstelle | `dcat:contactPoint` | `mdb:identificationInfo > pointOfContact > CI_Responsibility` *(Rolle = « pointOfContact »)* |
| Optionnal | Aktualisierungshäufigkeit | `dct:accrualPeriodicity` | `mdb:identificationInfo > maintenanceInformation > MD_MaintenanceInformation.maintenanceAndUpdateFrequency` |
| Optionnal | Zugangs- und Nutzungsbedingungen | `dct:accessRights` `dct:license` | `mdb:identificationInfo > resourceConstraints > CHE_MD_LegalConstraints` |
| Optionnal | Beziehung zu anderen Ressourcen | *`dcat:relation`* | *Zugehörige Beziehungen im Katalog* |
| Optionnal | Konformität mit Standards | `dct:conformsTo` | `mdb:identificationInfo > spatialRepresentationInfo > MD_SpatialRepresentation` |

## I.2 DCAT-AP Distribution Elemente

Eine Distribution beschreibt einen spezifischen Zugang zu einem Dataset (herunterladbare Datei, Webservice usw.).

| Status | Distributionselement | RDF-Eigenschaft | Quelle eCH-0271 |
|---|---|---|---|
| **Obligatorisch** | **Zugriffs-URL** | `dcat:accessURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > cit:linkage` |
| Empfehlswert | Format | `dct:format` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.distributionFormat` |
| Empfehlswert | IANA-Medientyp | `dcat:mediaType` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine` *(abgeleitet vom Protokoll)* |
| Empfehlswert | Lizenz | `dct:license` | `mdb:identificationInfo > resourceConstraints > CHE_MD_LegalConstraints` |
| Optionnal | Titel | `dct:title` | `mdb:distributionInfo > MD_Distribution.transferOptions > cit:name` |
| Optionnal | Beschreibung | `dct:description` | `mdb:distributionInfo > MD_Distribution.transferOptions > cit:description` |
| Optionnal | Veröffentlichungsdatum | `dct:issued` | `mdb:identificationInfo > mri:citation > cit:date` *(Typ = « publication » oder « creation »)* |
| Optionnal | Änderungsdatum | `dct:modified` | `mdb:identificationInfo > mri:citation > cit:date` *(Typ = « revision »)* |
| Optionnal | Sprache | `dct:language` | `mdb:defaultLocale > lan:language` und `mdb:otherLocale > lan:language` |
| Optionnal | Download-URL | `dcat:downloadURL` | `mdb:distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > cit:linkage` *(wenn Protokoll mit « WWW:DOWNLOAD » beginnt)* |
| Optionnal | Zugänglichkeitsstatus | `adms:status` | *Abgeleitet von Dataset-Konformität* |

## I.3 Katalog-Elemente

Der Katalog (Catalog) fasst Metadaten auf Systembasis der Datenpublikation zusammen.

| Status | Katalogelement | RDF-Eigenschaft | Beschreibung |
|---|---|---|---|
| **Obligatorisch** | **Titel** | `dct:title` | Name des Datenkatalogs |
| **Obligatorisch** | **Beschreibung** | `dct:description` | Beschreibung des Inhalts und Zwecks des Katalogs |
| **Obligatorisch** | **Herausgeber** | `dct:publisher` | Für den Katalog verantwortliche Autorität |
| Empfehlswert | Sprache | `dct:language` | Hauptsprachen des Katalogs |
| Empfehlswert | Lizenz | `dct:license` | Allgemeine Lizenz für Katalogdaten |
| Optionnal | Zugriffs-URL | `dcat:homepage` | Webadresse des Katalogs |
| Optionnal | Datenverweis | `dcat:dataset` | *Verweis auf Katalog-Datensätze* |
| Optionnal | Thema | `dcat:theme` | Allgemeine Katalogthemen |

---

## Referenzen

[18] DCAT-AP 3.0, 14.06.2024
