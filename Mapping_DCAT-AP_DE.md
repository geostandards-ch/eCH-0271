# Anhang I – Mapping DCAT-AP

## Einführung

Nachfolgend das Mapping zwischen:

- **[DCAT-AP](https://interoperable-europe.ec.europa.eu/collection/semic-support-centre/dcat-ap)** [18] – Data Catalog Application Profile (DCAT-Anwendungsprofil für europäische Datenkatalog)
- **[eCH-0271](https://www.ech.ch/de/ech/ech-0271)** – Schweizer Standard für Geodatenmetadaten (ISO 19115-3:2018 Swiss profile)

DCAT-AP ist ein vereinfachtes Anwendungsprofil von DCAT für öffentliche Datenkatalog. Im Gegensatz zu INSPIRE (das speziell geospatial ist) gilt DCAT-AP für alle Arten öffentlicher Daten, einschließlich Geodaten über zusätzliche Vokabularien (GeoDCAT-AP).

### Anzeigekonventionen

- Elemente in **Fettdruck** : obligatorische Elemente gemäß DCAT-AP
- Normale Elemente : optionale Elemente
- *Elemente in Kursivdruck* : Beziehungen zu anderen Ressourcen oder spezielle Bedingungen
- In der Spalte **Verbindlichkeit** kennzeichnet *(Beziehung)* einen Beziehungseintrag

## I.1 DCAT-AP Dataset

Ein Dataset (Datensatz) ist die zentrale Ressource in DCAT-AP.

| Metadaten | DCAT-AP | eCH-0271 | Verbindlichkeit |
|---|---|---|---|
| Titel | `dct:title` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.citation > CI_Citation.title` | **Verpflichtend** |
| Beschreibung | `dct:description` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.abstract` | **Verpflichtend** |
| Kategorie | `dcat:theme` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.topicCategory > MD_TopicCategoryCode` | **Verpflichtend** |
| Schlagwort | `dcat:keyword` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.descriptiveKeywords > MD_Keywords` | Optional |
| Kontakt | `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = pointOfContact)* | Optional |
| *Räumliche Abdeckung* | `dct:spatial` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.geographicElement > EX_GeographicExtent > EX_GeographicBoundingBox` | Optional (Beziehung) |
| *Zeitliche Abdeckung* | `dct:temporal` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.extent > EX_Extent.temporalElement > EX_TemporalExtent` | Optional (Beziehung) |
| *Herausgeber* | `dct:publisher` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = publisher)* | **Verpflichtend** (Beziehung) |
| *Distribution* | `dcat:distribution` | `CHE_MD_Metadata.distributionInfo` | **Verpflichtend** (Beziehung) |

## I.2 DCAT-AP Distribution

Eine Distribution beschreibt einen spezifischen Zugang zu einem Dataset (herunterladbare Datei, Webservice usw.).

| Metadaten | DCAT-AP | eCH-0271 | Verbindlichkeit |
|---|---|---|---|
| Zugangs-URL | `dcat:accessURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource` | **Verpflichtend** |
| Beschreibung | `dct:description` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.description` | Optional |
| Format | `dct:format` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.distributionFormat` | Optional |
| Verfügbarkeit | `dcatap:availability` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.status > MD_ProgressCode` | Optional |
| *Lizenz* | `dct:license` | `CHE_MD_Metadata.identificationInfo > CHE_MD_DataIdentification.resourceConstraints > CHE_MD_LegalConstraints.otherConstraints` | Optional (Beziehung) |

## I.3 DCAT-AP Service

| Metadaten | DCAT-AP | eCH-0271 | Verbindlichkeit |
|---|---|---|---|
| Titel | `dct:title` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.citation > CI_Citation.title` | **Verpflichtend** |
| URL des Endpunktes | `dcat:endPointURL` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource.linkage` | **Verpflichtend** |
| Kontakt | `dcat:contactPoint` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = pointOfContact)* | Optional |
| Beschreibung des Endpunktes | `dcat:endPointDescription` | `CHE_MD_Metadata.distributionInfo > MD_Distribution.transferOptions > MD_DigitalTransferOptions.onLine > CI_OnlineResource.description` | Optional |
| Kategorie | `dcat:theme` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.topicCategory > MD_TopicCategoryCode` | Optional |
| Schlagwort | `dcat:keyword` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.descriptiveKeywords > MD_Keywords` | Optional |
| Konformität | `dct:conformsTo` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.serviceStandard > CI_Citation` | Optional |
| *Herausgeber* | `dct:publisher` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.pointOfContact > CI_Responsibility` *(CI_RoleCode = publisher)* | Optional (Beziehung) |
| *Gelieferte Datensätze* | `dcat:servesDataset` | `CHE_MD_Metadata.identificationInfo > SV_ServiceIdentification.operatesOn` | Optional (Beziehung) |

---

## Referenzen

[18] DCAT-AP 3.0, 14.06.2024
