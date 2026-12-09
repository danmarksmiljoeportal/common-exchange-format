---
type: Integration Specification
tags: [mimer, cef, steder, samlinger]
status: draft
version: v20261207
---

Common exchange format for `Stedmodel`

# 1. Purpose

This document defines terms and data model for a common exchange format to be used when exchanging data about places and examinations (stedmodel og undersøgelser). Attribute names (code names) in this document may differ from the domain term; the DK column and the descriptions use the domain term.

The document does not specify interface protocols, transport mechanisms or message formats. The document is intended to be used as a reference for the design of such protocols, mechanisms and formats.

# 2. Scope

This document defines the following:

- Domain terms and data types that data distribution in CEF must adhere to.
- Logical data model that data distribution in CEF must adhere to.
- Stancode lists used as basis for CEF

This document does _not_ define:

- Integration patterns for data distribution
- Solution architecture for data distribution

# 3. Design Principles

|  ID | Principle                                 | Rationale                                                                                                                                                                            | Example                                                                                    |
| :-: | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| DP1 | Flatten object hierarchies                | Object hierarchies are more complex to process, and create manually for testing. Use flatten to parent entity.                                                                       |                                                                                            |
| DP2 | Use Stancode For List Values              | List values require governance and distribution. Stancode provides a common solution to this, that is not preferential to any entity.                                                | Define specializations of collection with elements from stancode list 1191.                |
| DP3 | Only exchange identifiers                 | Supplementary attributes carries overhead and risk of inconsistencies. <br/>Adhere to authoritative lists.                                                                           | Only exchange vat for organization. <br/>Receiver can lookup name and address from virk.dk |
| DP4 | Inline value types                        | Complex value types (objects without identifiers) must be inlined.                                                                                                                   |                                                                                            |
| DP5 | Only dereferenced entities may be deleted | An entity may only be deleted when it is dereferenced, i.e. when no other entity references it, to preserve data integrity. The copy holder is responsible for maintaining the data. |                                                                                            |

# 4. Logical Data Model

_The following logical data model does not include all specializations of all types._

``` mermaid
classDiagram
    direction TB

    class Facility {
        <<abstract>>
    }


    class Measurement Point {
        <<abstract>>
    }

    class Owner {
        <<abstract>>
    }

    %% --- Inheritance: geometry specializations of the measurement point ---
    Measurement Point <|-- Intake
    Measurement Point <|-- Point
    Measurement Point <|-- Address
    Measurement Point <|-- Line
    Measurement Point <|-- Area

    %% --- Inheritance: specializations of facility ---
    Facility <|-- Well
    Facility <|-- Hydrometry

    %% --- Inheritance: specializations of owner ---
    Owner <|-- Organization
    Owner <|-- RealEstate


    %% --- Relationships ---
    Collection "0..1" o-- "0..*" Facility : Primary
    Collection "0..*" o-- "0..*" Facility : Secondary
    Facility "1" *-- "0..*" MeasurementPoint : Has
    Facility "0..1" --> "0..*" Facility : Part of
    Collection "0..*" *-- "1" Owner : Owned by
    Facility "0..*" *-- "1" Owner : Owned by
```

_Note: The logical data model shows proper cardinality. In the following table, cardinality is simplified to 1 for all attributes, and validation rules are used to indicate if an attribute is optional or not._

# 5. Domain Model

Cardinality is simplified to 1 for all attributes, and validation rules are used to indicate if an attribute is optional or not. For list attributes and references, cardinality is 0..* and validation rules are used to indicate if the list may be empty or not.

## 5.1. Collection (Samling)

### 5.1.1. Collection Shared Fields

| Attribute (EN)      | Attribute (DK)              |    Format     | Cardinality |            Validation            | Description                                                                              |
| ------------------- | --------------------------- | :-----------: | :---------: | :------------------------------: | ---------------------------------------------------------------------------------------- |
| Title               | Titel                       |  String(256)  |      1      |             Not Null             | Name of entity                                                                           |
| ExternalRef         | ExternalRef                 |  String(256)  |      1      |             Not Null             | External reference for the entity. Must be globally unique. Must not change.             |
| CollectionType      | Samlingstype                |    SC1191     |      1      |             Not Null             | The type of collection as a reference to the stancode list 1191                          |
| CollectionOwner     | Samlingsejer                |     Owner     |      1      |             Not Null             | Reference to the owner of the entity.                                                    |
| Authority           | Myndighed                   |     Owner     |    0..1     |                                  | Reference to the authority of the entity.                                                |
| OwnerOnBehalfOf     | På Vegne Af Ejer            |    Owner[]    |    0..*     | `OwnerType` must be Organization | List of organizations assigned on-behalf-of the Collection. See [Owner](#54-owner-ejer). |
| PrimaryFacilities   | Steder med primær samling   | String(256)[] |    0..*     |                                  | List of external references for facilities for which this collection is primary.         |
| SecondaryFacilities | Steder med sekundær samling | String(256)[] |    0..*     |                                  | List of external references for facilities that are also part of this collection         |
| Active              | Aktiv                       |    Boolean    |      1      |             Not Null             | Defines if the entity is active or not (which is a different state from deleted).        |
| Location            | Placering                   |   Location    |      1      |             Not Null             | Reference to the location of the entity.                                                 |

### 5.1.2. Collection Specializations

Specializations of `Collection` are defined on stancode list 1191. The following specializations are defined in CEF. Only the codes 1–8 are valid. `SC1191:0` is not accepted.

Sub sections with fields specific to specializations are added as needed.

| SC1191 | DK                                         | EN                             | Notes                                                                                                                                                                                                                                                                   |
| ------ | ------------------------------------------ | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1      | Vandforsyningsanlæg                        | Water Supply                   | Vandinvindingsanlæg, jf. vandforsyningsloven - hvis formål er vandforsyning                                                                                                                                                                                             |
| 2      | Energianlæg                                | Energy Supply                  | Vandindvindingsanlæg jf. vandforsyningsloven – hvis formål er udtrække varme fra grundvandet                                                                                                                                                                            |
| 3      | Forureningslokalitet                       | Contaminated Location          | Regionernes forureningslokaliteter, jf. jordforureningsloven                                                                                                                                                                                                            |
| 4      | Råstof- og øvrige forureningsundersøgelser |                                | Regionernes forureningsundersøgelser, som ikke knytter sig til én forureningslokalitet, men et område eller et udviklingsprojekt, jf. Jordforureningsloven. Kan desuden indeholde undersøgelser ifm. råstofkortlægning og §52 dispensationer (opfyldning af råstofgrav) |
| 5      | Overvågningsnet                            | Environmental Monitoring       | Samlinger af målesteder, hvor der sker offentlig overvågning af miljøet tilstand                                                                                                                                                                                        |
| 6      | Deponeringsanlæg                           | Landfill                       | Deponeringsanlæg jf. deponeringsbekendtgørelsen                                                                                                                                                                                                                         |
| 7      | Bygge- og anlægsarbejde                    | Building and Construction Work | Samlinger af målesteder, som er oprettet i forbindelse med bygge- og anlægsprojekter, f.eks. geotekniske undersøgelser, grundvandssænkninger, klimatilpasning, miljøvurdering mm.                                                                                       |
| 8      | Tematiske samlinger                        | Topical Collections            | Samlinger af målesteder, som typisk oprettes af private aktører                                                                                                                                                                                                         |

The `Facility` types that may be attached to a `Collection` depend on its `CollectionType`.

#### 5.1.2.1. Water Supply (SC1191:1)

| Attribute (EN)                     | Attribute (DK)                                |    Format    | Cardinality |                 Validation                 | Description                                                                                                                               |
| ---------------------------------- | --------------------------------------------- | :----------: | :---------: | :----------------------------------------: | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Established                        | Etableret                                     |   DateTime   |      1      |                  Not Null                  | Date on which the water supply facility was established. Must not be in the future. Only date is used. Time is not.                       |
| Decommissioned                     | Nedlagt                                       |   DateTime   |    0..1     |               >= Established               | Date on which the water supply facility was decommissioned. Only exchanged for a decommissioned facility. Only date is used. Time is not. |
| DrinkingWaterPurpose               | Drikkevandsformål                             |    SC1193    |      1      |                  Not Null                  | Purpose of the drinking water as a reference to the stancode list 1193                                                                    |
| WaterAbstractionPurpose            | Vandindvindingsformål                         |    SC1194    |      1      |                  Not Null                  | Purpose of the water abstraction as a reference to the stancode list 1194. Restricted to the `Vandforsyningsanlæg` value set.             |
| WaterAbstractionPurposeDescription | Beskrivelse af vandindvindingsformål          | String(4096) |    0..1     |                                            | Description of the trade or industry the water is abstracted for                                                                          |
| ReportingOfWaterVolumesRequired    | Krav om indberetning af indvundne vandmængder |   Boolean    |      1      |                  Not Null                  | Defines if reporting of abstracted water volumes is required for the facility                                                             |
| AbstractionPermitRequired          | Krav om vandindvindingstilladelse             |   Boolean    |      1      |                  Not Null                  | Defines if a permit for water abstraction is required for the facility                                                                    |
| DrinkingWaterAuthority             | Tilsynskommune - drikkevandskvalitet          |    Owner     |      1      | Not Null. `OwnerType` must be Organization | Reference to the municipality supervising drinking water quality, as an organization. See [Owner](#54-owner-ejer).                        |
| AbstractionAuthority               | Tilsynskommune - vandindvinding               |    Owner     |      1      | Not Null. `OwnerType` must be Organization | Reference to the municipality supervising water abstraction, as an organization. See [Owner](#54-owner-ejer).                             |
| PNumber                            | P-nummer                                      |  String(10)  |    0..1     |                                            | P-number of the production unit under the CVR of the collection owner. Receiver can look up the name in virk.dk.                          |
| SuppliedProperties                 | Ejendomme som forsynes                        |   Owner[]    |    0..*     |      `OwnerType` must be Real Estate       | List of properties supplied by the facility, as real estates (BFE number). See [Owner](#54-owner-ejer).                                   |
| Homepage                           | Hjemmeside                                    |     Url      |    0..1     |                                            | Homepage of the water supply facility                                                                                                     |

`DrinkingWaterPurpose` is SC1193 with the following value set. Only the codes 1–10 are valid. `SC1193:0` is obsolete and is not accepted. Codes 1–8 carry a drinking water quality requirement:

| SC1193 | DK                                                                                                                  |
| -----: | ------------------------------------------------------------------------------------------------------------------- |
|      1 | Alment vandforsyningsanlæg - (minimum 10 m3/dag og minimum 50 personer)                                             |
|      2 | Alment vandforsyningsanlæg - (under 10 m3/dag eller færre end 50 personer)                                          |
|      3 | Ikke alment vandforsyningsanlæg - (minimum 10 m3/dag og minimum 50 personer)                                        |
|      4 | Ikke alment vandforsyningsanlæg med kommerciel/offentlig aktivitet - Under 10 m3 / dag eller færre end 50 personer  |
|      5 | Ikke alment vandforsyningsanlæg uden kommerciel/offentlig aktivitet - Under 10 m3 / dag eller færre end 50 personer |
|      6 | Intet krav om kontrolprogram og analyser (En husstand uden kommerciel/offentlig aktivitet)                          |
|      7 | Produktion af fødevarer i fødevarevirksomhed                                                                        |
|      8 | Hel eller delvist undtaget fra krav om kontrolprogram if. bekendtgørelsen (fødevarevirksomhed))                     |
|      9 | "Ikke drikkevand" (Krav om "rent vand" (fødevarevirksomhed))                                                        |
|     10 | "Ikke drikkevand" (Ingen krav til drikkevandskvalitet)                                                              |

#### 5.1.2.2. Energy Supply (SC1191:2)

| Attribute (EN)                  | Attribute (DK)                                |   Format   | Cardinality |                 Validation                 | Description                                                                                                           |
| ------------------------------- | --------------------------------------------- | :--------: | :---------: | :----------------------------------------: | --------------------------------------------------------------------------------------------------------------------- |
| WaterAbstractionPurpose         | Vandindvindingsformål                         |   SC1194   |      1      |                  Not Null                  | Purpose of the water abstraction as a reference to the stancode list 1194. Restricted to the `Energianlæg` value set. |
| ReportingOfWaterVolumesRequired | Krav om indberetning af indvundne vandmængder |  Boolean   |      1      |                  Not Null                  | Defines if reporting of abstracted water volumes is required for the facility                                         |
| AbstractionPermitRequired       | Krav om vandindvindingstilladelse             |  Boolean   |      1      |                  Not Null                  | Defines if a permit for water abstraction is required for the facility                                                |
| Municipality                    | Kommune                                       |   Owner    |      1      | Not Null. `OwnerType` must be Organization | Reference to the municipality responsible for the facility, as an organization. See [Owner](#54-owner-ejer).          |
| PNumber                         | P-nummer                                      | String(10) |    0..1     |                                            | P-number of the production unit under the CVR of the collection owner. Receiver can look up the name in virk.dk.      |

#### 5.1.2.3. Contaminated Location (SC1191:3)

| Attribute (EN) | Attribute (DK) |    Format    | Cardinality |                 Validation                 | Description                                                                                                  |
| -------------- | -------------- | :----------: | :---------: | :----------------------------------------: | ------------------------------------------------------------------------------------------------------------ |
| Address        | Adresse        |   Address    |      1      |                  Not Null                  | Address of the contaminated location, e.g. `Skolevej 23, 5000 Roskilde`. Must be a Danish address.           |
| Municipality   | Kommune        |    Owner     |      1      | Not Null. `OwnerType` must be Organization | Reference to the municipality responsible for the location, as an organization. See [Owner](#54-owner-ejer). |
| Extent         | Udbredelse     | MultiPolygon |    0..1     |                                            | Boundary of the contaminated location.                                                                       |
| LinkToJAR      | Link til JAR   |     Url      |      1      |                  Not Null                  | Link to the location in the JAR case system                                                                  |

#### 5.1.2.4. Råstof- og øvrige forureningsundersøgelser (SC1191:4)

| Attribute (EN) | Attribute (DK) |    Format    | Cardinality | Validation | Description                                                                                         |
| -------------- | -------------- | :----------: | :---------: | :--------: | --------------------------------------------------------------------------------------------------- |
| PoolType       | Puljetype      |    SC1192    |      1      |  Not Null  | The type of pool as a reference to the stancode list 1192. Restricted to the `Puljetype` value set. |
| Extent         | Udbredelse     | MultiPolygon |    0..1     |            | Boundary of the area covered by the pool.                                                           |

#### 5.1.2.5. Environmental Monitoring (SC1191:5)

| Attribute (EN)        | Attribute (DK)          |    Format    | Cardinality | Validation | Description                                                                                                                     |
| --------------------- | ----------------------- | :----------: | :---------: | :--------: | ------------------------------------------------------------------------------------------------------------------------------- |
| MonitoringNetworkType | Type af overvågningsnet |    SC1192    |      1      |  Not Null  | The type of monitoring network as a reference to the stancode list 1192. Restricted to the `Type af overvågningsnet` value set. |
| Extent                | Udbredelse              | MultiPolygon |    0..1     |            | Boundary of the area covered by the monitoring network.                                                                         |

#### 5.1.2.6. Landfill (SC1191:6)

| Attribute (EN)     | Attribute (DK)  |    Format    | Cardinality | Validation | Description                                                             |
| ------------------ | --------------- | :----------: | :---------: | :--------: | ----------------------------------------------------------------------- |
| InternalCaseNumber | Internt sagsnr. | String(256)  |      1      |  Not Null  | Case number for the landfill in the case system of the collection owner |
| Extent             | Udbredelse      | MultiPolygon |    0..1     |            | Boundary of the landfill.                                               |

#### 5.1.2.7. Building and Construction Work (SC1191:7)

| Attribute (EN) | Attribute (DK) |    Format    | Cardinality | Validation | Description                                                                                              |
| -------------- | -------------- | :----------: | :---------: | :--------: | -------------------------------------------------------------------------------------------------------- |
| ProjectType    | Projekttype    |    SC1192    |      1      |  Not Null  | The type of project as a reference to the stancode list 1192. Restricted to the `Projekttype` value set. |
| Extent         | Udbredelse     | MultiPolygon |    0..1     |            | Boundary of the area covered by the project.                                                             |

#### 5.1.2.8. Topical Collections (SC1191:8)

| Attribute (EN) | Attribute (DK) |    Format    | Cardinality | Validation | Description                                                                                          |
| -------------- | -------------- | :----------: | :---------: | :--------: | ---------------------------------------------------------------------------------------------------- |
| ProjectType    | Projekttype    | String(256)  |      1      |  Not Null  | Free-text description of the type of project, e.g. `råstofundersøgelser`. Not a reference to SC1192. |
| Extent         | Udbredelse     | MultiPolygon |    0..1     |            | Boundary of the area covered by the collection.                                                      |

## 5.2. Facility (Sted)

### 5.2.1. Facility Shared Fields

| Attribute (EN)       | Attribute (DK)      |    Format     | Cardinality | Validation | Description                                                                       |
| -------------------- | ------------------- | :-----------: | :---------: | ---------- | --------------------------------------------------------------------------------- |
| Title                | Titel               |  String(256)  |      1      | Not Null   | Name of entity                                                                    |
| ExternalRef          | ExternalRef         |  String(256)  |      1      | Not Null   | External reference for the entity. Must be globally unique. Must not change.      |
| FacilityType         | Stedtype            |    SC1002     |      1      | Not Null   | The type of entity as a reference to the stancode list 1002                       |
| FacilityOwner        | Stedejer            |     Owner     |      1      | Not Null   | Reference to the owner of the entity.                                             |
| PrimaryCollection    | Primær samling      |  String(256)  |    0..1     |            | External reference for primary collection this facilty is part of.                |
| SecondaryCollections | Sekundære samlinger | String(256)[] |    0..*     |            | List of external references for collections this facility is also part of.        |
| MeasurementPoints    | Målesteder          | String(256)[] |    0..*     |            | List of external references for measurement points for this facility.             |
| PartOf               | Del af              |  String(256)  |    0..1     | Read-only  | External reference for the facility (parent) this facility is part of.            |
| Active               | Aktiv               |    Boolean    |      1      | Not Null   | Defines if the entity is active or not (which is a different state from deleted). |
| Location             | Placering           |   Location    |      1      | Not Null   |                                                                                   |

`PartOf` is maintained only in Mimer, where it builds the facility hierarchy. It is included when a facility is read, so receivers get the hierarchy. If a sender provides `PartOf` on create or update, it is ignored. `PartOf` can only reference a `Facility`, not a `Collection` or `Measurement Point`.

### 5.2.2. Facility Specializations

Specializations are defined on stancode list 1002. The following specializations are defined in CEF.

Sub sections with fields specific to specializations are added as needed.

| SC1002 | DK                      | EN                          | Description                                                                                                           |
| ------ | ----------------------- | --------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| 1      | Vandløb                 | Stream                      | Gruppering af målesteder i vandløb                                                                                    |
| 2      | Sø                      | Lake                        | Gruppering af målesteder i sø                                                                                         |
| 19     | Hav                     | Sea                         | Gruppering af målesteder på havet.                                                                                    |
| 23     | Boring                  | Well                        | Boring omfattet af Brøndborebekendtgørelsen. Omdøbt fra _Grundvandsboring_                                            |
| 31     | Hydrometri              | Hydrometry                  | Loggerstationer i vandløb                                                                                             |
| 32     | Marin Loggerstation     | Marine Logger Station       | Loggerstationer på havet                                                                                              |
| 33     | Jordvandsstation        | Soil Water Station          | Samling af sugespidser eller sugeceller til måling af jordvand i den umættede zone                                    |
| 35     | Distributionsnet        | Distribution Network        | Vandforsyningers forsyningsnet samt forbrugers taphane                                                                |
| 36     | Vandbehandlingsanlæg    | Water Treatment Plant       | Anlæg, der renser og behandler vand, så det kan bruges som drikkevand                                                 |
| 37     | Kildeplads              | Wellfield                   | Et område, hvor en boring eller gruppe af boringer indvinder grundvand til brug som drikkevand                        |
| 38     | Kildevæld               | Spring                      | Et naturligt punkt i terrænet, hvor grundvand strømmer op til overfladen uden menneskelig indgriben                   |
| 39     | Deponeringsenhed        | Landfill Units              | En afgrænset del af et deponeringsanlæg, hvor affaldet fysisk placeres og deponeres permanent                         |
| 40     | Oplag på land           | Storage on Land             | Midlertidig opbevaring af f.eks. opgravet jord, affald mm., ex situ på området                                        |
| 41     | Areal på land           | Land Area                   | Gruppering af målesteder på landarealet                                                                               |
| 42     | Bygning                 | Building                    | Bygninger, hvor der bl.a. foretages indeluftundersøgelser                                                             |
| 43     | Ledning                 | Pipe / Conduit              | Ledninger, hvor der foretages undersøgelser, f.eks. kloakledning, drænledning eller faldstamme i bygning              |
| 44     | Afværgebehandlingsanlæg | Remediation Treatment Plant | Anlæg til at begrænse, fjerne eller forhindre spredning af forurening i jord, grundvand eller overfladevand (ex-situ) |

`Distribution Network` (SC1002:35), `Water Treatment Plant` (SC1002:36), `Wellfield` (SC1002:37) and `Spring` (SC1002:38) have no type specific attributes and are exchanged with the shared fields only.

#### 5.2.2.1. Well (SC1002:23)

| Attribute (EN)         | Attribute (DK)   |     Format     | Cardinality |       Validation       | Description                                                                                                                                           |
| ---------------------- | ---------------- | :------------: | :---------: | :--------------------: | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| DGU number             | DGU-nummer       |   String(10)   |      1      |      "NNN.NNNNNA"      |                                                                                                                                                       |
| Drilling site          | Borested         |   String(??)   |      1      |        Not Null        |                                                                                                                                                       |
| Drilling date          | Boringsdato      |    DateTime    |      1      |        Not Null        | Date of first drilling, if multiple drillings have been performed                                                                                     |
| Drilling purpose       | Boringsformål    |     SCxxxx     |      1      |        Not Null        |                                                                                                                                                       |
| Decommissioning reason | Sløjfningsårsag  |     SCxxxx     |    0..1     | Only if decommissioned |                                                                                                                                                       |
| Decommissioning date   | Sløjfningsdato   |    DateTime    |    0..1     | Only if decommissioned |                                                                                                                                                       |
| Depth (m)              | Dybde (m)        |     Double     |      1      |      −5000≤x<5000      |                                                                                                                                                       |
| Well fixed point       | Boringsfikspunkt | WellFixedPoint |    0..1     |                        | The well fixed point currently in force. Earlier fixed points are not exchanged; they are available in the well register.                             |
| Synonym                | Synonym          |   Synonym[]    |    0..*     |                        | Alternative names of the well, e.g. the name a region uses for it (B5, B201). All synonyms in the well register are exchanged. The list has no order. |

#### 5.2.2.2. Hydrometry (SC1002:31)

| Attribute (EN) | Attribute (DK) | Format | Cardinality |  Validation   | Description                                  |
| -------------- | -------------- | :----: | :---------: | :-----------: | -------------------------------------------- |
| Fixed point    | Fikspunkt      |  Kote  |    0..1     | Date <= now() | Level of the hydrometry station fixed point. |
| Subtype        | Undertype      | SC1002 |      1      |   Not Null    | The subtype of the facility. Restricted to `SC1002:1` Vandløb, `SC1002:2` Sø, `SC1002:5` Dræn and `SC1002:22` Pumpestation. |

#### 5.2.2.3. Stream (SC1002:1)

| Attribute (EN)       | Attribute (DK)        |   Format    | Cardinality | Validation | Description                                                                                                                                                          |
| -------------------- | --------------------- | :---------: | :---------: | :--------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CatchmentArea        | Nedbørsområde         | String(256) |      1      |  Not Null  | The `Vandområde` (Water Area) of the facility: identifier of the catchment (DK: _nedbørsområde_) the stream is located in. Per DP3 only the identifier is exchanged. |
| Subtype              | Undertype             |   SC1002    |    0..1     |            | The subtype of the facility. Restricted to the value set below. When it is not given, `SC1002:1` Vandløb is stored. |
| DistanceToOutlet (m) | Afstand til udløb (m) |   Double    |    0..1     |    >= 0    | Distance from the facility to the outlet of the stream. Unit is meters.                                                                                              |

`Subtype` on `Stream` is restricted to these values on `SC1002`: 0 Ej oplyst, 1 Vandløb, 2 Sø, 4 Kilder, 5 Dræn, 6 Landområde, 7 Jord, 9 Dambrug, 10 Punktudledning, 11 Vandindtag, 13 Strækning i et vandløb, 14 Grundvand, 15 Sø-bassin, 17 Punkt i fjord, 18 Havn, 19 Hav and 21 Udløb.

#### 5.2.2.4. Lake (SC1002:2)

| Attribute (EN)     | Attribute (DK)      |   Format    | Cardinality |    Validation     | Description                                                                                                                                 |
| ------------------ | ------------------- | :---------: | :---------: | :---------------: | ------------------------------------------------------------------------------------------------------------------------------------------- |
| LakeName           | Sø navn             | String(256) |      1      |     Not Null      | The `Vandområde` (Water Area) of the facility: identifier of the lake the facility is located in. Per DP3 only the identifier is exchanged. |
| Subtype            | Undertype           |   SC1002    |    0..1     |                   | The subtype of the facility. Restricted to `SC1002:2` Sø, `SC1002:3` Forsøg and `SC1002:17` Punkt i fjord. When it is not given, `SC1002:2` Sø is stored. |
| MinBottomDepth (m) | Min. bunddybde (m)  |   Double    |    0..1     |       >= 0        | Minimum bottom depth at the facility. Unit is meters.                                                                                       |
| MaxBottomDepth (m) | Maks. bunddybde (m) |   Double    |    0..1     | >= MinBottomDepth | Maximum bottom depth at the facility. Unit is meters.                                                                                       |

`Lokalitetstype` from Vanda Classic is exchanged as `Subtype`.

#### 5.2.2.5. Sea (SC1002:19)

| Attribute (EN)     | Attribute (DK)      |   Format    | Cardinality |    Validation     | Description                                                                                                                                                          |
| ------------------ | ------------------- | :---------: | :---------: | :---------------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CoastalArea        | Kystområde/farvand  | String(256) |      1      |     Not Null      | The `Vandområde` (Water Area) of the facility: identifier of the coastal area or body of water the facility is located in. Per DP3 only the identifier is exchanged. |
| Subtype            | Undertype           |   SC1002    |    0..1     |                   | The subtype of the facility. Restricted to the value set below. When it is not given, `SC1002:19` Hav is stored. |
| MinBottomDepth (m) | Min. bunddybde (m)  |   Double    |    0..1     |       >= 0        | Minimum bottom depth at the facility. Unit is meters.                                                                                                                |
| MaxBottomDepth (m) | Maks. bunddybde (m) |   Double    |    0..1     | >= MinBottomDepth | Maximum bottom depth at the facility. Unit is meters.                                                                                                                |

`Subtype` on `Sea` is restricted to these values on `SC1002`: 0 Ej oplyst, 17 Punkt i fjord, 18 Havn, 19 Hav and 26 Bund.

`Lokalitetstype` from Vanda Classic is exchanged as `Subtype`.

#### 5.2.2.6. Marine Logger Station (SC1002:32)

| Attribute (EN) | Attribute (DK)     |   Format    | Cardinality | Validation | Description                                                                                                                                                          |
| -------------- | ------------------ | :---------: | :---------: | :--------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CoastalArea    | Kystområde/farvand | String(256) |      1      |  Not Null  | The `Vandområde` (Water Area) of the facility: identifier of the coastal area or body of water the facility is located in. Per DP3 only the identifier is exchanged. |

`Subtype` is not exchanged for this specialization. Mimer sets it to `SC1002:19` Hav.

#### 5.2.2.7. Soil Water Station (SC1002:33)

| Attribute (EN)      | Attribute (DK)      | Format | Cardinality | Validation | Description                                                                 |
| ------------------- | ------------------- | :----: | :---------: | :--------: | --------------------------------------------------------------------------- |
| MarineReferenceCode | Marin referencekode | SCxxxx |      1      |  Not Null  | The marine reference code of the station as a reference to a stancode list. |

#### 5.2.2.8. Landfill Units (SC1002:39)

| Attribute (EN) | Attribute (DK) |    Format    | Cardinality | Validation | Description                    |
| -------------- | -------------- | :----------: | :---------: | :--------: | ------------------------------ |
| Extent         | Udbredelse     | MultiPolygon |    0..1     |            | Boundary of the landfill unit. |

#### 5.2.2.9. Storage on Land (SC1002:40)

| Attribute (EN) | Attribute (DK) |    Format    | Cardinality | Validation | Description                                                                                            |
| -------------- | -------------- | :----------: | :---------: | :--------: | ------------------------------------------------------------------------------------------------------ |
| Extent         | Udbredelse     | MultiPolygon |    0..1     |            | Boundary of the storage. Defaults to the boundary of the cadastre.                                     |
| Address        | Adresse        |   Address    |      1      |  Not Null  | Address of the storage. Must be a Danish address.                                                      |
| Cadastre       | Matrikel       | String(256)  |      1      |  Not Null  | Cadastral number of the property the storage is placed on.                                             |
| StorageForm    | Oplagsform     |    SC1198    |      1      |  Not Null  | The physical form of the storage as a reference to a stancode list. Restricted to the value set below. |
| Material       | Materiale      |    SC1129    |      1      |  Not Null  | The stored material as a reference to a stancode list. Restricted to the value set below.              |

`StorageForm` is SC1198 and is restricted to the following value set. Only the codes 1–5 are valid. `SC1198:0` is obsolete and is not accepted.

| SC1198 | DK         | EN           | Description                                                                                                               |
| -----: | ---------- | ------------ | ------------------------------------------------------------------------------------------------------------------------- |
|      1 | Andet      | Other        | Used when the storage form is not covered by the storage types on the code list.                                          |
|      2 | BigBag     | BigBag       | Large flexible bag made of heavy-duty material, with lifting straps for handling and transport of materials.              |
|      3 | Bunke/Mile | Pile/Windrow | Material stored directly on the ground as a pile or a windrow.                                                            |
|      4 | Container  | Container    | Material stored in a closed or open container, typically made of metal and suited for transport and temporary storage.    |
|      5 | Palletank  | IBC tank     | Vessel mounted on a pallet and protected by an outer frame, used for storage and transport of liquids or other materials. |


`Material` is SC1129 and is restricted to the following value set:

| SC1129 | DK         | EN        | Description |
| :----: | ---------- | --------- | ----------- |
|   1    | Vand       | Water     |             |
|   2    | Sediment   | Sediment  |             |
|   4    | Jord       | Soil      |             |
|   5    | Luft       | Air       |             |
|   8    | Slam       | Sludge    |             |
|   9    | Materialer | Materials |             |

#### 5.2.2.10. Land Area (SC1002:41)

| Attribute (EN) | Attribute (DK) |   Format    | Cardinality | Validation | Description                                                          |
| -------------- | -------------- | :---------: | :---------: | :--------: | -------------------------------------------------------------------- |
| Extent         | Udbredelse     |   Polygon   |    0..1     |            | Boundary of the land area. Defaults to the boundary of the cadastre. |
| Cadastre       | Matrikel       | String(256) |      1      |  Not Null  | Cadastral number of the property the land area covers.               |
| Address        | Adresse        |   Address   |      1      |  Not Null  | Address of the land area. Must be a Danish address.                  |

#### 5.2.2.11. Building (SC1002:42)

| Attribute (EN) | Attribute (DK)     |    Format    | Cardinality | Validation | Description                                                                                                            |
| -------------- | ------------------ | :----------: | :---------: | :--------: | ---------------------------------------------------------------------------------------------------------------------- |
| Extent         | Udbredelse         |   Polygon    |    0..1     |            | Footprint of the building.                                                                                             |
| BuildingId     | BygningsID fra BBR |     Guid     |    0..1     |            | Identifier of the building in BBR. Per DP3 only the identifier is exchanged. Receiver can look up the building in BBR. |
| BuildingUse    | Bygningsanvendelse | String(4096) |      1      |  Not Null  | Description of what the building is used for                                                                           |
| Address        | Adresse            |   Address    |      1      |  Not Null  | Address of the building. Must be a Danish address.                                                                     |
| Removed        | Fjernet            |   Boolean    |      1      |  Not Null  | Defines if the building has been physically removed                                                                    |

#### 5.2.2.12. Pipe / Conduit (SC1002:43)

| Attribute (EN) | Attribute (DK)  |     Format      | Cardinality | Validation | Description                                                                                           |
| -------------- | --------------- | :-------------: | :---------: | :--------: | ----------------------------------------------------------------------------------------------------- |
| Lines          | Linjer          | MultiLineString |    0..1     |            | Line or group of lines describing the pipe. Often only one part of the overall pipe network.          |
| Removed        | Fjernet         |     Boolean     |      1      |  Not Null  | Defines if the pipe has been physically removed                                                       |
| PipeContent    | Ledningsindhold |     SC1073      |    0..1     |            | The type of content in the pipe as a reference to a stancode list. Restricted to the value set below. |

`Extent` is not exchanged for this specialization, as a pipe is a line and not a polygon.

`PipeContent` is restricted to the following value set:

| SC1073 | Value (DK)            |
| :----: | --------------------- |
|   5    | Industrispildevand    |
|   8    | Filterskyllevand      |
|   9    | Vejvand               |
|   11   | Kølevand              |
|   18   | Perkolat              |
|   26   | Kemisk produkt        |
|   27   | Tag- og overfladevand |
|   28   | Husspildevand         |

#### 5.2.2.13. Remediation Treatment Plant (SC1002:44)

| Attribute (EN)    | Attribute (DK) |  Format  | Cardinality | Validation | Description                                                                                            |
| ----------------- | -------------- | :------: | :---------: | :--------: | ------------------------------------------------------------------------------------------------------ |
| Address           | Adresse        | Address  |      1      |  Not Null  | Address of the plant. Must be a Danish address.                                                        |
| Removed           | Fjernet        | Boolean  |    0..1     |            | Defines if the plant has been physically removed                                                       |
| ScadaLink         | SRO link       |   Url    |    0..1     |            | Link to the plant in the SCADA (DK: _SRO_) system of the facility owner                                |
| RemediationMatrix | Afværgematrice | SC1129[] |    1..*     |  Not Null  | The media remediated by the plant as references to a stancode list. Restricted to the value set below. |

`RemediationMatrix` is SC1129 and is restricted to the following value set:

| SC1129 |  DK   |  EN   | Description |
| :----: | :---: | :---: | ----------- |
|   1    | Vand  | Water |             |
|   4    | Jord  | Soil  |             |
|   5    | Luft  |  Air  |             |


#### 5.2.2.14. Subtype (Undertype) on a Facility

- `Subtype` on a `Facility` is a reference to `SC1002`, the same list as `FacilityType`. `SC1196` is the subtype list of a `Measurement Point` and is not used on a `Facility`.
- `Subtype` is exchanged for `Stream`, `Lake`, `Sea` and `Hydrometry`. It is required for `Hydrometry`. For the other three, a message may leave it out, and the default given in the table of the specialization is stored. A facility read from Mimer always has a value.
- A value outside the value set of the specialization must be rejected. Code 0 Ej oplyst is allowed for `Stream` and `Sea` only.

### 5.2.3. Allowed Facility Types per Collection Type

Only the `FacilityType` values marked `X` below may be attached to a `Collection` of the given `CollectionType`.

| SC1002 | Facility Type               | Water Supply (SC1191:1) | Energy Supply (SC1191:2) | Contaminated Location (SC1191:3) | Råstof- og øvrige forureningsundersøgelser (SC1191:4) | Environmental Monitoring (SC1191:5) | Landfill (SC1191:6) | Building and Construction Work (SC1191:7) | Topical Collections (SC1191:8) |
| -----: | --------------------------- | :---------------------: | :----------------------: | :------------------------------: | :---------------------------------------------------: | :---------------------------------: | :-----------------: | :---------------------------------------: | :----------------------------: |
|      1 | Stream                      |            X            |            X             |                X                 |                           X                           |                  X                  |          -          |                     X                     |               X                |
|      2 | Lake                        |            X            |            X             |                X                 |                           X                           |                  X                  |          -          |                     X                     |               X                |
|     19 | Sea                         |            X            |            X             |                X                 |                           X                           |                  X                  |          -          |                     X                     |               X                |
|     23 | Well                        |            X            |            X             |                X                 |                           X                           |                  X                  |          X          |                     X                     |               X                |
|     31 | Hydrometry                  |            -            |            -             |                -                 |                           -                           |                  X                  |          -          |                     -                     |               X                |
|     32 | Marine Logger Station       |            -            |            -             |                -                 |                           -                           |                  X                  |          -          |                     -                     |               X                |
|     33 | Soil Water Station          |            -            |            -             |                X                 |                           X                           |                  X                  |          -          |                     X                     |               X                |
|     35 | Distribution Network        |            X            |            -             |                -                 |                           -                           |                  -                  |          -          |                     -                     |               -                |
|     36 | Water Treatment Plant       |            X            |            X             |                -                 |                           -                           |                  -                  |          -          |                     -                     |               -                |
|     37 | Wellfield                   |            X            |            X             |                -                 |                           -                           |                  -                  |          -          |                     -                     |               -                |
|     38 | Spring                      |            X            |            -             |                -                 |                           -                           |                  X                  |          -          |                     -                     |               X                |
|     39 | Landfill Units              |            -            |            -             |                -                 |                           -                           |                  -                  |          X          |                     -                     |               -                |
|     40 | Storage on Land             |            -            |            -             |                X                 |                           X                           |                  -                  |          -          |                     X                     |               X                |
|     41 | Land Area                   |            -            |            -             |                X                 |                           X                           |                  X                  |          -          |                     X                     |               X                |
|     42 | Building                    |            -            |            -             |                X                 |                           X                           |                  -                  |          -          |                     X                     |               X                |
|     43 | Pipe / Conduit              |            -            |            -             |                X                 |                           X                           |                  X                  |          X          |                     X                     |               X                |
|     44 | Remediation Treatment Plant |            -            |            -             |                X                 |                           X                           |                  -                  |          -          |                     X                     |               X                |

## 5.3. Measurement Point (Målested)

``` mermaid
classDiagram
    direction TB

    class Measurement Point {
        <<abstract>>
    }

    %% --- Inheritance: geometry specializations of the measurement point ---
    Measurement Point <|-- WithoutReference
    Measurement Point <|-- Point
    Measurement Point <|-- Address
    Measurement Point <|-- Line
    Measurement Point <|-- Area
    Measurement Point <|-- Intake
```

### 5.3.1. Measurement Point Common Attributes

| Attribute (EN) | Attribute (DK) |    Format    | Cardinality | Validation | Description                                                                       |
| -------------- | -------------- | :----------: | :---------: | :--------: | --------------------------------------------------------------------------------- |
| Title          | Titel          | String(256)  |      1      |  Not Null  | Name of entity                                                                    |
| Description    | Beskrivelse    | String(4096) |    0..1     |            | Description of the entity                                                         |
| Type           | Type           |    SC1195    |      1      |  Not Null  | The type (specialization) of entity as a reference to stancode 1195.              |
| Subtype        | Undertype      |    SC1196    |      1      |  Not Null  | The subtype (sub-specialization) of entity as a reference to stancode 1196.       |
| ExternalRef    | ExternalRef    | String(256)  |      1      |  Not Null  | External reference for the entity. Must be globally unique. Must not change.      |
| Facility       | Sted           | String(256)  |      1      |  Not Null  | External reference for the facility this measurement point belongs to.            |
| Active         | Aktiv          |   Boolean    |      1      |  Not Null  | Defines if the entity is active or not (which is a different state from deleted). |

> Note in vanda classic, a measurement point already has a "MeasurementPointType" attribute defined with a diffenrent stancode list, so that attribute name cannot be used here. Instead, the attribute name `Type` was chosen. 
### 5.3.2. Measurement Point Specializations

Specializations are defined on stancode list 1195. The following specializations are defined in CEF.

Sub sections with fields specific to specializations are added as needed.

| SC1195 | DK                      | EN                                  | Description                                                                                                                                                                                                                          |
| -----: | ----------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|      1 | Målested uden reference | Measurement Point without Reference | No geographic or physical reference. Does not represent an actual physical location, and attached measurements are not used to assess environmental state. Used solely for blind samples, control samples and equipment calibration. |
|      2 | Punkt                   | Point                               | A geographic point with an X/Y coordinate and optionally a level reference, e.g. a point in a stream or an indoor-air sampling point.                                                                                                |
|      3 | Adresse                 | Address                             | A geographic point identified by an address, with derived X/Y and optionally a level reference.                                                                                                                                      |
|      4 | Linje                   | Line                                | A horizontal linear object with a start and an end coordinate, representing the stretch along which measurements are made.                                                                                                           |
|      5 | Areal                   | Area                                | An area object defined by a polygon delimiting the area where measurements are made.                                                                                                                                                 |
|      6 | Boringsindtag           | Well Intake                         | A depth interval in a well from which water is extracted from a specific aquifer. Defined by depth and screen setting. Registered and maintained in the GEUS well register.                                                          |
|     Ny | Borehul                 | Borehole                            | The vertical "hole in the ground" in a well, where e.g. soil chemistry is registered. New type, created on stancode list 1195 through a change request. It has no code yet.                                                          |

- `SC1195:0 Ikke oplyst` and `SC1196:0 Ikke oplyst` are obsolete in the stancode lists and are not exchanged.

`Measurement Point without Reference` and `Borehole` have no type specific attributes and are exchanged with the common attributes only.

The `Type` values that may be used on a `Facility` depend on its `FacilityType`. On a `Facility` of type Well (SC1002:23) only `Well Intake` and `Borehole` may be used.

### 5.3.3. Point (Punkt)

| Attribute (EN) | Attribute (DK)               |  Format  | Cardinality | Validation | Description                                      |
| -------------- | ---------------------------- | :------: | :---------: | :--------: | ------------------------------------------------ |
| Location       | Placering (X/Y)              | Location |      1      |  Not Null  | Single X/Y coordinate for the measurement point. |
| ReferenceLevel | Referencepunkt (kotesætning) |   Kote   |    0..1     |            | Level reference for the measurement point.       |

### 5.3.4. Address (Adresse)

| Attribute (EN) | Attribute (DK)  |  Format  | Cardinality | Validation | Description                           |
| -------------- | --------------- | :------: | :---------: | :--------: | ------------------------------------- |
| DARid          | DARid           |  Guid.   |      1      |  Not Null  | Adgangsadresse ID fra DAR             |
| Location       | Placering (X/Y) | Location |      1      |  Not Null  | Derived from `Address` by the sender. |

### 5.3.5. Line (Linje)

| Attribute (EN) | Attribute (DK)               |  Format  | Cardinality | Validation | Description                                                       |
| -------------- | ---------------------------- | :------: | :---------: | :--------: | ----------------------------------------------------------------- |
| StartLocation  | Placering (X/Y) - start      | Location |      1      |  Not Null  | Start coordinate of the line.                                     |
| EndLocation    | Placering (X/Y) - slut       | Location |      1      |  Not Null  | End coordinate of the line.                                       |
| ReferenceLevel | Referencepunkt (kotesætning) |   Kote   |    0..1     |            | Level reference for the line. At most one reference is exchanged. |

A `Line` is horizontal. Inclined lines with angle registration are not part of the data model and are not exchanged.

### 5.3.6. Area (Areal)

| Attribute (EN) | Attribute (DK)               |  Format  | Cardinality | Validation | Description                                              |
| -------------- | ---------------------------- | :------: | :---------: | :--------: | -------------------------------------------------------- |
| Extent         | Udbredelse                   | Polygon  |      1      |  Not Null  | Polygon delimiting the area where measurements are made. |
| Location       | Placering (X/Y)              | Location |      1      |  Not Null  | Centroid of `Extent`.                                    |
| ReferenceLevel | Referencepunkt (kotesætning) |   Kote   |    0..1     |            | Level reference ("kotesætning") for the area.            |

### 5.3.7. Well Intake (Boringsindtag)

| Attribute (DK)               | Attribute (EN)          |         Format          | Cardinality | Validation | Description                                                                                             |
| ---------------------------- | ----------------------- | :---------------------: | :---------: | :--------: | ------------------------------------------------------------------------------------------------------- |
| **Indtagsnummer**            | Intake number           |         Integer         |      1      |  Not Null  | Number of the intake within the well. Lookup in the well register                                       |
| Boringsindtag - anvendelse   | Intake use              |        SCxxxx[]         |    1..*     |  Not Null  | Use of the intake as references to a stancode list. Lookup in the well register                         |
| **Pejlepunktskote [mDVR90]** | Measurement point level | MeasurementPointLevel[] |    1..*     |  Not Null  | The levels of all _pejlepunkter_ of the intake, including historical ones. Lookup in the well register. |
| Indtags top [m u.t.]         | Intake top [m b.g.]     |         Double          |      1      | x >= 5000  | Depth of the intake top                                                                                 |
| Indtags bund [m u.t.]        | Intake bottom [m b.g.]  |         Double          |      1      | x >= 5000  | Depth of the intake bottom                                                                              |

### 5.3.8. Allowed (Measurement Point) Types per Facility Type

Only the `Type` values marked `X` below may be used for a `Measurement Point` on a `Facility` of the given `FacilityType`.

| SC1002 | Facility Type               | Without Reference (SC1195:1) | Point (SC1195:2) | Address (SC1195:3) | Line (SC1195:4) | Area (SC1195:5) | Well Intake (SC1195:6) | Borehole (new) |
| -----: | --------------------------- | :--------------------------: | :--------------: | :----------------: | :-------------: | :-------------: | :--------------------: | :------------: |
|      1 | Stream                      |              -               |        X         |         -          |        X        |        X        |           -            |       -        |
|      2 | Lake                        |              -               |        X         |         -          |        X        |        X        |           -            |       -        |
|     19 | Sea                         |              -               |        X         |         -          |        X        |        X        |           -            |       -        |
|     23 | Well                        |              -               |        -         |         -          |        -        |        -        |           X            |       X        |
|     31 | Hydrometry                  |              -               |        X         |         -          |        X        |        -        |           -            |       -        |
|     32 | Marine Logger Station       |              -               |        X         |         -          |        X        |        -        |           -            |       -        |
|     33 | Soil Water Station          |              -               |        X         |         -          |        -        |        -        |           -            |       -        |
|     35 | Distribution Network        |              -               |        X         |         X          |        -        |        -        |           -            |       -        |
|     36 | Water Treatment Plant       |              -               |        X         |         -          |        -        |        -        |           -            |       -        |
|     37 | Wellfield                   |              -               |        X         |         -          |        -        |        -        |           -            |       -        |
|     38 | Spring                      |              -               |        X         |         -          |        -        |        -        |           -            |       -        |
|     39 | Landfill Units              |              -               |        X         |         -          |        -        |        -        |           -            |       -        |
|     40 | Storage on Land             |              X               |        X         |         -          |        X        |        X        |           -            |       -        |
|     41 | Land Area                   |              X               |        X         |         -          |        X        |        X        |           -            |       -        |
|     42 | Building                    |              X               |        X         |         -          |        X        |        X        |           -            |       -        |
|     43 | Pipe / Conduit              |              X               |        X         |         -          |        X        |        -        |           -            |       -        |
|     44 | Remediation Treatment Plant |              X               |        X         |         -          |        -        |        X        |           -            |       -        |

### 5.3.9. Allowed Subtypes per (Measurement Point) Type

The `Subtype` (`SC1196`) that may be assigned to a `Measurement Point` (`SC1195`) is further constrained by its (Measurement Point) `Type`. Only the combinations marked `X` below may be exchanged.

Allowed subtypes for `Borehole` are not yet defined.

| SC1196 | Subtype   | Without Reference (SC1195:1) | Point (SC1195:2) | Address (SC1195:3) | Line (SC1195:4) | Area (SC1195:5) | Well Intake (SC1195:6) |
| -----: | --------- | :--------------------------: | :--------------: | :----------------: | :-------------: | :-------------: | :--------------------: |
|      1 | TH_F#     |              -               |        X         |         -          |        -        |        -        |           -            |
|      2 | TH_L#     |              -               |        X         |         -          |        -        |        -        |           -            |
|      3 | TH_VV#    |              -               |        X         |         -          |        -        |        -        |           -            |
|      4 | TH_I#     |              -               |        X         |         -          |        -        |        -        |           -            |
|      5 | DEP#      |              -               |        X         |         -          |        -        |        -        |           -            |
|      6 | A#        |              X               |        X         |         X          |        -        |        ?        |           -            |
|      7 | F#        |              -               |        X         |         -          |        -        |        -        |           -            |
|      8 | B#        |              -               |        X         |         -          |        -        |        -        |           X            |
|      9 | B#_SKRÅ   |              -               |        X         |         -          |        -        |        -        |           -            |
|     10 | B#_STYRET |              -               |        X         |         -          |        -        |        -        |           -            |
|     11 | BLIND#    |              X               |        -         |         X          |        -        |        -        |           -            |
|     12 | BP#       |              -               |        X         |         -          |        X        |        X        |           X            |
|     13 | KP#       |              -               |        X         |         -          |        X        |        -        |           X            |
|     14 | OPL#      |              X               |        X         |         X          |        -        |        X        |           X            |
|     15 | JP#       |              -               |        X         |         -          |        -        |        -        |           -            |
|     16 | O#        |              -               |        X         |         -          |        -        |        -        |           -            |
|     17 | OBL#      |              -               |        -         |         -          |        X        |        X        |           -            |
|     18 | MP#       |              -               |        X         |         -          |        -        |        -        |           -            |
|     19 | PL#       |              -               |        X         |         -          |        -        |        -        |           -            |
|     20 | IL#       |              -               |        X         |         -          |        -        |        -        |           -            |
|     21 | ILREF#    |              -               |        X         |         X          |        -        |        -        |           -            |
|     22 | LS#       |              -               |        X         |         -          |        -        |        -        |           -            |
|     23 | UL#       |              -               |        X         |         X          |        -        |        -        |           -            |
|     24 | ULREF#    |              -               |        X         |         X          |        -        |        -        |           -            |
|     25 | VA#       |              ?               |        X         |         -          |        X        |        X        |           -            |
|     26 | PV#       |              -               |        X         |         -          |        -        |        -        |           X            |
|     27 | SK#       |              ?               |        X         |         ?          |        X        |        X        |           -            |
|     28 | SP#       |              -               |        X         |         -          |        ?        |        ?        |           -            |
|     29 | SL#       |              -               |        X         |         -          |        X        |        X        |           -            |
|     30 | BF#       |              -               |        X         |         X          |        X        |        X        |           -            |
|     31 | BA#       |              X               |        X         |         -          |        ?        |        X        |           -            |
|     32 | M#        |              X               |        X         |         X          |        X        |        X        |           X            |

## 5.4. Owner (Ejer)

An owner is either an `Organization` (Organisation) or a `Real Estate` (Ejendom) identified by its BFE number. Only the identifier of the owner is exchanged — the receiver looks up any supplementary information in the relevant authoritative register.

The `Owner` type is also used to reference an organization or a real estate in roles other than owner. The properties supplied by a water supply facility (`SuppliedProperties`) are exchanged as a list of `Owner` with `OwnerType` Real Estate, each identified by its BFE number. A supplied property does not own the facility. The attribute that uses the type defines the role, and its validation restricts the allowed `OwnerType`.

### 5.4.1. Owner Shared Fields

| Attribute (EN) | Attribute (DK) |   Format   | Cardinality | Validation | Description                                                                       |
| -------------- | -------------- | :--------: | :---------: | :--------: | --------------------------------------------------------------------------------- |
| OwnerType      | Ejertype       |   SC1207   |      1      |  Not Null  | The type (specialization) of owner as a reference to stancode 1207.               |
| Identifier     | Identifikator  | String(10) |      1      |  Not Null  | The identifier of the owner. Format and length are defined by the specialization. |

#### 5.4.1.1. OwnerType

The following `Owner` specializations are defined in CEF.

| Id       | DK                   | EN           | Format     | Validation | Notes                                                                     |
| -------- | -------------------- | ------------ | ---------- | ---------- | ------------------------------------------------------------------------- |
| SC1207:1 | Organisation         | Organization | String(10) | `DK<cvr>`  | Owner is an organization, identified by its vat.                          |
| SC1207:2 | Ejendom (BFE-nummer) | Real Estate  | String(7)  | Not Null   | Owner is a property (bestemt fast ejendom), identified by its BFE number. |

The ids are the codes on stancode list SC1207 (Ejertype), where the values are named `Organisation med CVR nummer` and `Ejer med BFE nummer`. `SC1207:0 ej oplyst` is not accepted.

#### 5.4.1.2. Identifier

The contents of the Identifier attribute depends on the `OwnerType` of the owner. The following specializations are defined in CEF.

|  OwnerType   |   Format   | Description                                                                                                    |
| :----------: | :--------: | -------------------------------------------------------------------------------------------------------------- |
| Organization | String(10) | The identifier of the organization is its vat. Format is `DK<cvr>`, with the country code in upper case.       |
| Real Estate  | String(7)  | The identifier of the property is its BFE number. Format and length are defined by the authoritative register. |

## 5.5. Location (Placering)

| Attribute (EN)          | Attribute (DK)           | Format | Decimals | Cardinality |  Validation   | Description                                                                                          |
| ----------------------- | ------------------------ | :----: | :------: | :---------: | :-----------: | ---------------------------------------------------------------------------------------------------- |
| EPSG                    | EPSG                     |  EPSG  |    -     |      1      |   Not Null    | EPSG code of the coordinate system used for the location of the collection.                          |
| X                       | X                        | Double |    6     |      1      |   Not Null    | Decimal X coordinate for the location of the collection                                              |
| Y                       | Y                        | Double |    6     |      1      |   Not Null    | Decimal Y coordinate for the location of the collection                                              |
| CoordinateMethod        | Koordinatmetode          | SC1199 |    -     |      1      |   Not Null    | Stancode reference for the method used to obtain the location coordinates                            |
| HorizontalPrecision (m) | Horisontal præcision (m) | Double |    6     |    0..1     | 0<=x<=10000   | Uncertainty of the X and Y coordinates in metres. Not exchanged for the location of a collection.    |

### 5.5.1. Coordinate System

The following coordinate systems are supported. They are the codes 1–4 on stancode list 1197, where the name of a code is its EPSG code. EPSG 32624 (`SC1197:5`) is on the list and is not supported.

| EPSG code | SC1197 | Description      |
| --------- | -----: | ---------------- |
| 25831     |      1 | UTM31EUREF89     |
| 25832     |      2 | UTM32EUREF89     |
| 25833     |      3 | UTM33EUREF89     |
| 4326      |      4 | WGS84 (long/lat) |

### 5.5.2. Coordinate Method

The following coordinates methods are supported. 

| SC1199 | DK                                                | EN                                                  |
| -----: | ------------------------------------------------- | --------------------------------------------------- |
|      1 | GPS-RTK (Differential-GPS med RTK)                | GPS-RTK (Differential GPS with RTK)                 |
|      2 | GPS-DGPS (Differential Global Positioning System) | GPS-DGPS (Differential Global Positioning System)   |
|      3 | GPS indbygget i telefon, tablet, ur o.l.          | GPS built into phone, tablet, watch, etc.           |
|      4 | GPS - De første generationer                      | GPS - first generations                             |
|      5 | Relativ indmåling (Totalstation)                  | Relative survey (total station)                     |
|      6 | Ortofoto                                          | Orthophoto                                          |
|      7 | Luftfoto                                          | Aerial photo                                        |
|      8 | Skærmkort                                         | Screen map                                          |
|      9 | KMS' første digitale kort                         | KMS' first digital map                              |
|     10 | Teknisk grundkort TK1-3                           | Technical base map TK1-3                            |
|     11 | Digitaliseret på koordinatbord                    | Digitised on digitising table                       |
|     12 | 4 cm kort (fysisk kort)                           | 4 cm map (physical map)                             |
|     13 | Topografisk kort over DK 1:10.000                 | Topographic map of Denmark 1:10,000                 |
|     14 | GEUS aflæst udfra skitse                          | Read by GEUS from sketch                            |
|     15 | Målebånd og efterfølgende digitalisering          | Tape measure and subsequent digitisation            |
|     16 | Placering ud fra adresse                          | Placement based on address                          |
|     17 | Centerkoordinat af kortlagt jordforureningsflade  | Centre coordinate of mapped soil contamination area |

>EN values are machine translations of the DK values. They are not part of the stancode list and may change without notice.

## 5.6. Extent (Udbredelse)

`Extent` is a polygon that defines the area a `Collection`, a `Facility` or a `Measurement Point` covers. It is defined for the specializations that declare it and is not exchanged for the other specializations.

- Geometry is exchanged in the coordinate system given by the `EPSG` attribute of the `Location` of the same entity.
- Where an entity has an `Extent`, `Location.X` and `Location.Y` are the centroid of the polygon.

## 5.7. Elevation (Kote)

A level (DK: _kote_) is a value type consisting of a measured height and the date it was measured. Per DP4 it is inlined wherever it is used.

Always measured in mDVR90. Unit is meters.

| Attribute (EN)  | Attribute (DK) |  Format  | Decimals | Cardinality |  Validation   | Description                              |
| --------------- | -------------- | :------: | :------: | :---------: | :-----------: | ---------------------------------------- |
| Measurement (m) | Målt (m)       |  Double  |    3     |      1      | -5000<=x<5000 | The measured level                       |
| Date            | Dato           | DateTime |    -     |      1      | Date <= now() | The date on which the level was measured |

### 5.7.1. Well Fixed Point (Boringsfikspunkt)

The fixed point of a well currently in force: a measured level and a description of what the level is measured to. Per DP4 it is inlined. Measured in mDVR90.

| Attribute (EN)  | Attribute (DK) |   Format    | Decimals | Cardinality |  Validation   | Description                                                               |
| --------------- | -------------- | :---------: | :------: | :---------: | :-----------: | ------------------------------------------------------------------------- |
| Measurement (m) | Målt (m)       |   Double    |    3     |      1      | -5000<=x<5000 | The level of the fixed point                                              |
| Description     | Beskrivelse    | String(256) |    -     |    0..1     |               | What the level is measured to, e.g. the top of the well casing. Free text |

### 5.7.2. Measurement Point Level (Pejlepunktskote)

The level of a _pejlepunkt_ on a `Measurement Point` of the type Well Intake, with the period in which the _pejlepunkt_ is in use. The _pejlepunkt_ is the point that the water level in the intake is measured from. Per DP4 it is inlined. Measured in mDVR90.

In a `MeasurementPointLevel[]` the entry without `EndDate` is the level in force. At most one entry has no `EndDate`. `StartDate` must be unique within the list. The sort key that the well register keeps on a _pejlepunkt_ is not exchanged.

| Attribute (EN)  | Attribute (DK) |   Format    | Decimals | Cardinality |      Validation      | Description                                             |
| --------------- | -------------- | :---------: | :------: | :---------: | :------------------: | ------------------------------------------------------- |
| Measurement (m) | Målt (m)       |   Double    |    3     |      1      |    -5000<=x<5000     | The level of the _pejlepunkt_                           |
| StartDate       | Startdato      |  DateTime   |    -     |      1      |  StartDate <= now()  | The date from which the _pejlepunkt_ is in use          |
| EndDate         | Slutdato       |  DateTime   |    -     |    0..1     | EndDate >= StartDate | The date on which the _pejlepunkt_ was taken out of use |
| Description     | Beskrivelse    | String(256) |    -     |    0..1     |                      | What the level is measured from. Free text              |

### 5.7.3. Synonym

An alternative name of a well. Per DP4 it is inlined.

| Attribute (EN) | Attribute (DK) |   Format    | Cardinality | Validation | Description                           |
| -------------- | -------------- | :---------: | :---------: | :--------: | ------------------------------------- |
| Name           | Navn           | String(256) |      1      |  Not Null  | The alternative name, e.g. B5 or B201 |
| Type           | Type           |   SCxxxx    |      1      |  Not Null  | The type of synonym                   |

## 5.8. Cadastre (Matrikel)

A cadastral number (DK: _matrikelnummer_) identifies the property a `Facility` is placed on. Per DP3 only the identifier is exchanged — the receiver looks up the property in the authoritative register.

The format is `<stamnummer><litra>`, where `<stamnummer>` is 1-9999 with no leading zeroes and `<litra>` is 1-3 letters, e.g. `123abc`.

## 5.9. Data Types (Datatyper)

Every entry in the `Format` column of the tables in this document is one of the types defined in this section. A type suffixed with `[]` is a list of that type. No other formats are used.

### 5.9.1. General Rules

- **Encoding.** All text is Unicode. Where a transport format encodes text as bytes, UTF-8 is used.
- **Length.** `n` in `String(n)` is the maximum length in characters (Unicode code points), not bytes. A maximum length is always stated.
- **Whitespace.** Leading and trailing whitespace is not part of a value and is removed by the sender.
- **Null vs. empty.** An attribute without a value is absent. Absent and `null` are equivalent, and a receiver must treat them the same. An empty string, or a string consisting only of whitespace, is not a value: for a mandatory attribute (`Not Null`) it must be rejected, and for an optional attribute it is treated as absent.
- **Lists.** `T[]` is an ordered list of values of type `T`. An empty list and an absent list are equivalent. A list with cardinality `1..*` must have at least one element. An element must not be absent, and elements must be unique unless the attribute states otherwise.
- **Numbers.** The decimal separator is `.`. Thousands separators, a leading `+` and exponent notation are not used. Where a table has a `Decimals` column, the value is exchanged with at most that number of decimals.

### 5.9.2. Primitive Types

| Type        | Description                                                                                                                                                                                                                                                                                                           | Example                                |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| `String(n)` | Text of at most `n` characters.                                                                                                                                                                                                                                                                                       | `Vandværk Nord`                        |
| `Boolean`   | Truth value. Exchanged as `true` or `false`.                                                                                                                                                                                                                                                                          | `true`                                 |
| `Integer`   | Whole number within the range of a signed 64-bit integer.                                                                                                                                                                                                                                                             | `3`                                    |
| `Double`    | Decimal number representable as an IEEE 754 binary64 value. `NaN` and infinities are not valid. Precision is given by the `Decimals` column where stated.                                                                                                                                                             | `12.345`                               |
| `DateTime`  | Instant per RFC 3339 (profile of ISO 8601) with time zone information. The offset is mandatory: either `Z` (UTC) or `±hh:mm`. Fractional seconds are optional. Values without an offset are not valid. Receivers compare values as instants.                                                                          | `2024-03-15T10:30:00+01:00`            |
| `Guid`      | UUID per RFC 4122 in canonical form: 32 lowercase hexadecimal digits in groups of 8-4-4-4-12 separated by hyphens, 36 characters in total. The nil UUID is not valid.                                                                                                                                                 | `123e4567-e89b-42d3-a456-426614174000` |
| `Url`       | Absolute URI per RFC 3986 with scheme `https` or `http`, at most 2048 characters.                                                                                                                                                                                                                                     | `https://sro.example.dk/anlaeg/42`     |
| `SCnnnn`    | Reference to a value on stancode list `nnnn`, identified by the list number and the numeric code of the value. The code refers to the list as it is at the time of the exchange. The value must be either temporary or valid in the list; obsolete values are rejected on create. When an entity is read, a stored value is exchanged also when its code has become obsolete. Code 0 (`Ej oplyst` / `Ikke oplyst`) is only accepted where the specification of the attribute explicitly allows it; otherwise it must be rejected. `SCxxxx` denotes a list that is not yet registered on stancode. The representation in a message is defined by the integration. | `SC1002:23`                            |

### 5.9.3. Value Types

Value types are complex types without identity. Per DP4 they are inlined where they are used.

| Type                                         | Description                                                                    |
| -------------------------------------------- | ------------------------------------------------------------------------------ |
| `Owner`                                      | Owner of an entity, or an organization or real estate in another role.         |
| `OwnerType`                                  | Reference to the specialization of an `Owner`.                                 |
| `Location`                                   | Coordinate pair with coordinate system, coordinate method and precision.       |
| `Kote`                                       | Measured level with the date it was measured.                                  |
| `WellFixedPoint`                             | Level of the well fixed point in force, with a description.                    |
| `MeasurementPointLevel`                      | Level of a _pejlepunkt_ on a well intake, with the period it is in use.        |
| `Synonym`                                    | Alternative name of a well, with its type.                                     |
| `Address`                                    | Danish address.                                                                |
| `Polygon`, `MultiPolygon`, `MultiLineString` | Geometry in the coordinate system given by `Location.EPSG` of the same entity. |

# 6. Code Lists

## 6.1. Vandindvindingsformål (SC1194)

`Vandindvindingsformål` is used by two collection specializations, but every value applies to only one of them. The valid values are therefore filtered by the `CollectionType` of the `Collection`. Only the codes 1–16 are valid: the codes 1–11 for `Vandforsyningsanlæg` and the codes 12–16 for `Energianlæg`. `SC1194:0` is obsolete and is not accepted.

| SC1194 | Vandindvindingsformål                             | Vandforsyningsanlæg (SC1191:1) | Energianlæg (SC1191:2) |
| -----: | ------------------------------------------------- | :----------------------------: | :--------------------: |
|      1 | Alment vandforsyningsanlæg                        |               X                |                        |
|      2 | Ikke alment vandforsyningsanlæg - en husstand     |               X                |                        |
|      3 | Ikke alment vandforsyningsanlæg - flere husstande |               X                |                        |
|      4 | Institutioner, hoteller, camping mv.              |               X                |                        |
|      5 | Ferskvandsdambrug                                 |               X                |                        |
|      6 | Landbrug med dyrehold                             |               X                |                        |
|      7 | Gartneri, Planteskole og øvrige landbrug          |               X                |                        |
|      8 | Andet erhverv                                     |               X                |                        |
|      9 | Vanding af landbrugsafgrøder                      |               X                |                        |
|     10 | Havevanding                                       |               X                |                        |
|     11 | Øvrigt vandingsanlæg                              |               X                |                        |
|     12 | Grundvandskøleanlæg med reinjektion               |                                |           X            |
|     13 | Varmeindvindingsanlæg med reinjektion             |                                |           X            |
|     14 | Varmeindvindingsanlæg uden reinjektion            |                                |           X            |
|     15 | Kombineret varme- og køleindvindingsanlæg         |                                |           X            |
|     16 | Jordvarmeanlæg (Boringer)                         |                                |           X            |

## 6.2. Puljetype, Type af overvågningsnet og Projekttype (SC1192)

`SC1192` is used by three collection specializations through three attributes. Every value belongs to exactly one of the three value sets, so the valid values are filtered by the `CollectionType` of the `Collection`.

| SC1192 | Værdi                                                      | Puljetype (SC1191:4) | Type af overvågningsnet (SC1191:5) | Projekttype (SC1191:7) |
| -----: | ---------------------------------------------------------- | :------------------: | :--------------------------------: | :--------------------: |
|      1 | Oplandsundersøgelse                                        |          X           |                                    |                        |
|      2 | Udviklingsprojekt                                          |          X           |                                    |                        |
|      3 | Råstofkortlægning                                          |          X           |                                    |                        |
|      4 | §52 dispensation til råstofgrave i.f. Jordforureningsloven |          X           |                                    |                        |
|      5 | GRUMO                                                      |                      |                 X                  |                        |
|      6 | LOOP                                                       |                      |                 X                  |                        |
|      7 | NOVANA                                                     |                      |                 X                  |                        |
|      8 | Overvågning terrænnært grundvand                           |                      |                 X                  |                        |
|      9 | Vandløb stationer                                          |                      |                 X                  |                        |
|     10 | Marine stationer                                           |                      |                 X                  |                        |
|     11 | Pejlenetværk                                               |                      |                 X                  |                        |
|     12 | Statslig overvågningskampagne                              |                      |                 X                  |                        |
|     13 | Kommunal overvågningskampagne                              |                      |                 X                  |                        |
|     14 | Havstrategi                                                |                      |                 X                  |                        |
|     15 | Grundvandssænkning                                         |                      |                                    |           X            |
|     16 | Geotekniske undersøgelser                                  |                      |                                    |           X            |
|     17 | Privat forureningsundersøgelse                             |                      |                                    |           X            |
|     18 | Miljøvurdering                                             |                      |                                    |           X            |
|     19 | Anden projekttype                                          |                      |                                    |           X            |

## 6.3. Undertype (SC1196)

`Undertype` is the sub-specialization of a `Measurement Point`. The valid values are filtered by the `Type` of the `Measurement Point`. The descriptions are translated from the stancode descriptions as of 2026-11-29.

| SC1196 | Prefix    | EN Description                                                                                |
| -----: | --------- | --------------------------------------------------------------------------------------------- |
|      1 | TH_F#     | Consumer's tap                                                                                |
|      2 | TH_L#     | Tap on the distribution network (not at the consumer)                                         |
|      3 | TH_VV#    | Waterworks outlet (tap)                                                                       |
|      4 | TH_I#     | Internal taps - water treatment plant                                                         |
|      5 | DEP#      | Leachate sampling tap                                                                         |
|      6 | A#        | Remediation plant (internal sampling taps and outlet)                                         |
|      7 | F#        | Measurement point with high-frequency data logging at depth (continuous data, e.g. in a sounding) |
|      8 | B#        | Well with/without intake and with/without intact cores                                        |
|      9 | B#_SKRÅ   | Wells drilled at an angle (not a vertical well)                                               |
|     10 | B#_STYRET | Directionally drilled (steered) wells                                                         |
|     11 | BLIND#    | Blank sample - linked to examinations performed at other sampling points                      |
|     12 | BP#       | Bottom sampling point (from excavation)                                                       |
|     13 | KP#       | Edge sampling point (from excavation)                                                         |
|     14 | OPL#      | Storage sampling point                                                                        |
|     15 | JP#       | Soil sampling point that does not fit other categories (not from a well B#, excavations KP# BP#, surface areas OBL# and their sub-samples O#, or storage OPL#) |
|     16 | O#        | Surface sampling point - single insertion (max 0.6 m below ground)                            |
|     17 | OBL#      | Surface sampling site - mixed sample of single insertions (max 0.6 m below ground)            |
|     18 | MP#       | Soil-air sampling point under floor                                                           |
|     19 | PL#       | Soil-air sampling point outdoors                                                              |
|     20 | IL#       | Indoor air (indoor climate) sampling point                                                    |
|     21 | ILREF#    | Indoor-air reference measurement sampling point                                               |
|     22 | LS#       | Air measurement sampling point in the dispersion pathway                                      |
|     23 | UL#       | Outdoor air (outdoor climate) sampling point                                                  |
|     24 | ULREF#    | Outdoor-air reference measurement point                                                       |
|     25 | VA#       | Sampling point in a water medium other than wells, e.g. drains, shafts (brønde), recipients, ditches |
|     26 | PV#       | Pore water sampling point (suction cell)                                                      |
|     27 | SK#       | Foam sampling point                                                                           |
|     28 | SP#       | Sediment sampling point                                                                       |
|     29 | SL#       | Sludge sampling point                                                                         |
|     30 | BF#       | Biota - phyto sampling point (e.g. tree cores, grass, plant roots)                            |
|     31 | BA#       | Biota - animal sampling point (e.g. cows, earthworms)                                         |
|     32 | M#        | Material sampling point                                                                       |
