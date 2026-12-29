<div align="center">

# 🏠 Semantic Web Final Project

### Residential Property Rental Agency Ontology

An OWL 2 DL ontology that models how an agency lets homes, and uses HermiT to infer facts and catch double bookings.

[![HermiT reasoner](https://github.com/ahmad-ibrahim-aheer/Semantic-Web-Final-Project/actions/workflows/reasoner.yml/badge.svg)](https://github.com/ahmad-ibrahim-aheer/Semantic-Web-Final-Project/actions/workflows/reasoner.yml)
![OWL 2 DL](https://img.shields.io/badge/OWL-2%20DL-1f6feb)
![Protégé 5.6.9](https://img.shields.io/badge/Prot%C3%A9g%C3%A9-5.6.9-6f42c1)
![Classes](https://img.shields.io/badge/classes-20-2da44e)
![Properties](https://img.shields.io/badge/properties-33-2da44e)
![Individuals](https://img.shields.io/badge/individuals-25-2da44e)

[Report](report.pdf) · [Ontology](rental-agency.ttl) · [DL queries](dl-queries.txt) · [Run it](#run-it)

</div>

The first badge is live. On every push, GitHub checks that the ontology is valid OWL 2 DL and consistent in HermiT, and that the deliberate error is still caught.

## Architecture

```mermaid
flowchart LR
    A["1. Scope<br/>7 competency questions"] --> B["2. Schema<br/>classes, properties, axioms"]
    B --> C["3. Data<br/>25 individuals"]
    C --> D[("rental-agency.ttl")]
    D --> E{{"4. Protégé + HermiT"}}
    E --> F["5. DL queries"] --> G["6. Answers"] --> H["7. Report"]
    X[("error-demo.ttl")] -- "imports" --> D
    X -- "error test" --> E
    E -- "error found" --> Y["Explained inconsistency"] --> H
```

## Model

```mermaid
flowchart LR
    Agent -- worksFor --> RentalAgency
    Agent -- manages --> ResidentialProperty
    Landlord -- owns --> ResidentialProperty
    Lease -- coversProperty --> ResidentialProperty
    Lease -- hasTenant --> Tenant
    Payment -- paymentFor --> Lease
    Payment -- paidBy --> Tenant
    MaintenanceRequest -- concernsProperty --> ResidentialProperty
    MaintenanceRequest -- raisedBy --> Tenant
    ResidentialProperty -- directlyIn --> Location
    Tenant -. "hasRented (inferred)" .-> ResidentialProperty
```

<details>
<summary><b>Class hierarchy</b></summary>

![Class hierarchy](images/class-hierarchy.png)

</details>

## What HermiT infers

| Individual | We stated | HermiT inferred |
|---|---|---|
| `hina` | Person | Landlord and Tenant |
| `landlordFarah` | Landlord | PortfolioLandlord |
| `agentOmar` | Agent | HouseSpecialist |
| `house1` | House | OccupiedProperty and PremiumProperty |

<details>
<summary><b>Screenshot in Protégé</b> (inferred facts are yellow)</summary>

![Inferred facts for hina](images/shot-inferred.png)

</details>

<details>
<summary><b>The deliberate error, explained</b></summary>

`lease1` and `lease5` are both active on `apartment1`, but a home can have at most one active lease.

![Explanation of the inconsistency](images/shot-inconsistent.png)

</details>

## Competency questions

| Question | DL query | Answer |
|---|---|---|
| Which homes are occupied now? | `OccupiedProperty` | apartment1, apartment2, house1 |
| Which homes are definitely vacant? | `ResidentialProperty and not OccupiedProperty` | house2, studio1 |
| Which landlords own two or more homes? | `PortfolioLandlord` | landlordFarah |
| Which homes are in Gulnagar? | `ResidentialProperty and locatedIn value gulnagar` | all five homes |
| Which tenants have rented a premium home? | `Tenant and hasRented some PremiumProperty` | hina, tenantBilal, tenantZara |
| Which open repairs are in Sana's homes? | `MaintenanceRequest and isResolved value false and concernsProperty some (managedBy value agentSana)` | request1 |
| Which agents manage only houses? | `HouseSpecialist` | agentOmar |

## Requirements covered

| Requirement | Asked for | Built |
|---|---|---|
| Classes | 10–20 | 20 |
| Object properties | 10–20 | 17 |
| Datatype properties | 10–20 | 16 |
| Disjoint groups | 2 | 3 |
| Defined classes | 2 | 5 |
| Restrictions | some, only, min, max, exactly | all five |
| Characteristics | inverse, transitive, functional | all three, plus symmetric |
| Individuals | 15 | 25, all declared different |

Protégé's metrics panel shows 21 classes because it also counts the built-in `owl:Thing`.

## Run it

1. Install [Protégé](https://protege.stanford.edu/) and open `rental-agency.ttl`.
2. Choose **View > Render by entity IRI short name**. Without this, the DL Query tab rejects the class names.
3. Choose **Reasoner > HermiT**, then **Reasoner > Start reasoner**.
4. Select an individual under **Entities > Individuals** to see its inferred facts.
5. In **DL Query**, tick **Instances**, paste a query and press **Execute**.

To see the error, open `error-demo.ttl`, start HermiT and press **Explain**. After a few seconds, press **Stop searching**.

<details>
<summary><b>Files</b></summary>

| File | Purpose |
|---|---|
| `rental-agency.ttl` | The ontology |
| `error-demo.ttl` | Imports the ontology and adds one deliberate error |
| `catalog-v001.xml` | Tells Protégé where to find the imported file |
| `dl-queries.txt` | The seven DL queries with expected answers |
| `report.pdf`, `report.docx` | What was done at each step, and why |
| `images/` | Diagrams and screenshots |

</details>

All people, addresses and prices are invented.
