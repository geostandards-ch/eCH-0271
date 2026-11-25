# 📋 Mapping Schemas – eCH-0271

## Overview

This repository contains 6 documentation files detailing the mapping between the Swiss standard **eCH-0271** (ISO 19115-3:2018 Swiss profile for geospatial metadata) and three other international standards:

### 📌 Documented Standards

| Standard | Reference | Description |
|----------|-----------|-------------|
| **INSPIRE** | [5] | Infrastructure for Spatial Information in Europe |
| **GeoDCAT-AP** | [6] | Geospatial Application Profile of the Data Catalog Vocabulary |
| **DCAT-AP** | [18] | Data Catalog Application Profile |
| **DCAT-AP-CH** | [19] | Data Catalog Application Profile for Switzerland |

---

## Available Files

### Documentation in French

#### [Annexe H – Mapping INSPIRE et GeoDCAT-AP](./Mapping_INSPIRE_et_GeoDCAT-AP_FR.md)
- **Sections** : H.1 Données géographiques, H.2 Services de données géographiques
- **Coverage** : 2 mapping tables

#### [Annexe I – Mapping DCAT-AP](./Mapping_DCAT-AP_FR.md)
- **Sections** : I.1 DCAT-AP Dataset, I.2 DCAT-AP Distribution, I.3 DCAT-AP Service
- **Coverage** : 3 mapping tables

#### [Annexe J – Mapping DCAT-AP-CH](./Mapping_DCAT-AP-CH_FR.md)
- **Sections** : J.1 DCAT-AP-CH Dataset, J.2 DCAT-AP-CH Distribution, J.3 DCAT-AP-CH Service, J.4 Formats de données reconnus
- **Coverage** : 3 mapping tables and 1 formats section

### Documentation in German

#### [Anhang H – Mapping INSPIRE und GeoDCAT-AP](./Mapping_INSPIRE_und_GeoDCAT-AP_DE.md)
- **Abschnitte** : H.1 Geodatensätze, H.2 Geodatendienste
- **Coverage** : 2 mapping tables

#### [Anhang I – Mapping DCAT-AP](./Mapping_DCAT-AP_DE.md)
- **Abschnitte** : I.1 DCAT-AP Dataset, I.2 DCAT-AP Distribution, I.3 DCAT-AP Service
- **Coverage** : 3 mapping tables

#### [Anhang J – Mapping DCAT-AP-CH](./Mapping_DCAT-AP-CH_DE.md)
- **Abschnitte** : J.1 DCAT-AP-CH Dataset, J.2 DCAT-AP-CH Distribution, J.3 DCAT-AP-CH Service, J.4 Erkannte Datenformate
- **Coverage** : 3 mapping tables and 1 formats section

---

## Document Structure

Each mapping file follows the following structure:

```
# [Title]

## Introduction
- Identification of relevant standards
- Source references
- Purpose of the mapping

## 📝 Display Conventions
- **Bold text** : mandatory element
- *Italic text* : relationship to other resources
- French status values include `(Relation)`; German status values include `(Beziehung)` for relationship elements
- Code : technical references

## [Section 1-N]
> **Description** : Context for the section

| Métadonnées / Metadaten | Standard property | eCH-0271 path | Statut / Verbindlichkeit |
|--------------------------|------------------|---------------|---------------------------|
| Element name | RDF property | Mapping path | Mandatory / Optional |
```

---

## References

- [5] INSPIRE Directive (2007/2/EC)
- [6] GeoDCAT-AP Application Profile
- [18] DCAT Application Profile for data portals in Europe (W3C)
- [19] DCAT-AP-CH – Swiss Application Profile for DCAT-AP
- **eCH-0271** – Swiss standard for geospatial metadata (ISO 19115-3:2018)


---

**Last Update** : November 24, 2026