# Build an Ontology from a Semantic Model in Fabric IQ

## Introduction

This lab demonstrates how to create a Microsoft Fabric IQ ontology by generating it from a Power BI semantic model. The process includes loading healthcare sample data into a lakehouse and eventhouse, creating a semantic model, generating an ontology, and extending it with time-series data.

The sample solution represents a healthcare environment and includes:

- Hospitals
- Departments
- Rooms
- Patients
- Vital sign monitoring equipment
- Vital sign readings

Each semantic model table becomes an entity type, and each table relationship becomes a relationship type in the ontology.

> [!IMPORTANT]
> Ontology in Microsoft Fabric is currently in [Preview](https://learn.microsoft.com/fabric/fundamentals/preview). This lab uses the new ontology experience, which differs from the previous experience.

**Estimated duration:** 45 minutes

---

## General Evaluation

## Key Aspects

### Semantic Model to Ontology Mapping

| Semantic Model Component | Ontology Component |
|-------------------------|-------------------|
| Table | Entity Type |
| Relationship | Relationship Type |
| Column | Property |
| Row | Entity Instance |

### Healthcare Data Structure

| Entity | Description |
|----------|-------------|
| hospitals | Healthcare facilities |
| departments | Hospital departments |
| rooms | Hospital rooms |
| patients | Patient records |
| vitalsignequipment | Monitoring equipment |
| VitalSignsReadings | Historical time-series measurements |

### Relationship Hierarchy

- departments → hospitals
- rooms → departments
- patients → rooms
- vitalsignequipment → patients

---

## Architecture & Environment

### Components

#### Lakehouse

**Name:** `LamnaHealthcareLH`

Contains:

- hospitals
- departments
- rooms
- patients
- vitalsignequipment

#### Eventhouse

**Name:** `LamnaHealthcareEH`

Contains:

- VitalSignsReadings

#### Semantic Model

**Name:** `LamnaHealthcareModel`

#### Ontology

**Name:** `LamnaHealthcareOntology`

### Dataset Files

| File | Purpose |
|--------|---------|
| Hospitals.csv | Healthcare facilities |
| Departments.csv | Departments |
| Rooms.csv | Hospital rooms |
| Patients.csv | Patient assignments |
| VitalSignEquipment.csv | Monitoring equipment |
| VitalSignsReadings.csv | Time-series vital sign readings |

---

## Workflow

# Activity 1: Create a Workspace

Create a Fabric workspace to host all lab resources.

- [X] Open [Microsoft Fabric Home](https://app.fabric.microsoft.com/home?experience=fabric).
- [X] Sign in with Fabric credentials.
- [X] Select **Workspaces**.
- [X] Create a new workspace.
- [X] Select a **Fabric** or **Fabric Trial** capacity.
- [X] Verify the workspace opens and contains no items.

<img width="3838" height="2159" alt="image" src="https://github.com/user-attachments/assets/777b5c47-1a1d-4090-9f8d-2ed243ba0501" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/6d31b01b-d56c-4eec-a85c-29cc5c3a5c60" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/937f816a-492a-485f-b878-3c24f7f3cd29" />

---

# Activity 2: Create and Populate the Lakehouse

Create the lakehouse that stores hospital reference data.

## Sub-Activity 2.1: Create the Lakehouse

Create the lakehouse container.

- [X] Select **+ New item** > **Lakehouse**.
- [X] Enter the name `LamnaHealthcareLH`.
- [X] Keep **Lakehouse schemas** enabled.
- [X] Select **Create**.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/8d053229-6750-405f-abce-2cff33588342" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/02ae2dde-8ae5-4c72-abbe-60faa0609606" />

## Sub-Activity 2.2: Download Sample Data

Download the healthcare sample dataset.

- [X] Download [Sample Data ZIP](https://github.com/MicrosoftLearning/mslearn-fabric/raw/main/Allfiles/Labs/23-24/sample-data.zip).
- [X] Extract all CSV files locally.

## Sub-Activity 2.3: Upload CSV Files

Upload the reference data files.

> [!NOTE]
> Do not upload `VitalSignsReadings.csv` to the lakehouse.

- [X] Select **Upload files**.
- [X] Upload:
  - `Hospitals.csv`
  - `Departments.csv`
  - `Rooms.csv`
  - `Patients.csv`
  - `VitalSignEquipment.csv`
- [X] Select **Upload**.
- [X] Wait for completion.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/ff692c53-dc36-4680-81f7-ea4a7ac4867d" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/e249d003-4742-46af-bb2e-cd4c8483cf64" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/7e762596-9d04-4826-9b16-f191c04118b5" />

## Sub-Activity 2.4: Convert Files to Tables

Convert uploaded files into Delta tables.

For each file:

- [X] Open **Files** in Explorer.
- [X] Select the file menu (**...**).
- [X] Select **Load to Tables** > **New table**.
- [X] Select schema **dbo**.
- [X] Configure table names:
  - `hospitals`
  - `departments`
  - `rooms`
  - `patients`
  - `vitalsignequipment`
- [X] Enable **Use header for column names**.
- [X] Keep separator as comma (` , `).
- [X] Select **Load**.

## Validation

- [X] Verify the following tables exist under **dbo**:
  - `hospitals`
  - `departments`
  - `rooms`
  - `patients`
  - `vitalsignequipment`

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/c4508109-79a2-411a-b86a-7d81e81cc9dd" />

---

# Activity 3: Create and Populate the Eventhouse

Create an Eventhouse to store time-series readings.

## Sub-Activity 3.1: Create the Eventhouse

- [X] Select **+ New item** > **Eventhouse**.
- [X] Enter the name `LamnaHealthcareEH`.
- [X] Select **Create**.
- [X] Open the generated KQL database.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/a5c7d28f-0a71-4716-a5b3-7a1ea7b52562" />

## Sub-Activity 3.2: Ingest Vital Signs Data

Load the historical readings file.

- [X] Select **Get data** > **Local file**.
- [X] Create table `VitalSignsReadings`.
- [X] Upload `VitalSignsReadings.csv`.
- [X] Select **Next**.
- [X] Verify CSV format detection.
- [X] Verify the first row is recognized as headers.

### Required Data Types

| Column | Data Type |
|----------|----------|
| ReadingId | String |
| EquipmentId | String |
| Timestamp | Datetime |
| HeartRate | Numeric |
| OxygenSaturation | Numeric |
| RespiratoryRate | Numeric |

- [X] Correct inferred types if necessary.
- [X] Select **Finish**.
- [X] Wait for ingestion to complete.

## Validation

Execute:

```kusto
VitalSignsReadings
| count
```

- [ ] Verify the result is `20`.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/f8637b64-b8fd-4cc6-bfd1-2ec6fd5ea8d7" />

<img width="3839" height="2156" alt="image" src="https://github.com/user-attachments/assets/1f8ca31d-5493-4059-baab-4a17691c8a36" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/71a568c8-d235-4648-a43c-de76a00cb19d" />

<img width="3839" height="2157" alt="image" src="https://github.com/user-attachments/assets/1a941625-fd93-4d70-8e4f-782fb0f08757" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/b5f83a9c-5c04-43eb-93a3-c15de68a484d" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/6f4bfc38-2d8f-4e1c-97e4-ea02101133a7" />

---

# Activity 4: Create the Semantic Model

Create a Power BI semantic model using the lakehouse tables.

## Sub-Activity 4.1: Create the Semantic Model

- [X] Open `LamnaHealthcareLH`.
- [X] Select **New semantic model**.
- [X] Enter `LamnaHealthcareModel`.
- [X] Select:
  - hospitals
  - departments
  - rooms
  - patients
  - vitalsignequipment
- [X] Select **Confirm**.

> [!NOTE]
> Refresh the browser if tables do not appear.

## Validation

- [X] Verify all five tables appear in the semantic model.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/b3b27573-72de-4340-b081-69da74ced82b" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/44a072b2-9b18-4c8a-a083-14d1794c0978" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/8e9a9098-6632-40a9-ade7-4695eda9cc08" />

---

# Activity 5: Define Relationships

Create the business relationships that become ontology relationships.

## Sub-Activity 5.1: Configure Relationships

> [!NOTE]
> For all relationships:
>
> - Cardinality = **Many to one (*:1)**
> - Cross filter direction = **Both**
> - Relationship = **Active**

### Relationship 1

- [X] Create relationship:
  - From: `departments.HospitalId`
  - To: `hospitals.HospitalId`

### Relationship 2

- [X] Create relationship:
  - From: `rooms.DepartmentId`
  - To: `departments.DepartmentId`

### Relationship 3

- [X] Create relationship:
  - From: `patients.CurrentRoomId`
  - To: `rooms.RoomId`

### Relationship 4

- [X] Create relationship:
  - From: `vitalsignequipment.PatientId`
  - To: `patients.PatientId`

## Validation

- [X] Verify exactly 4 active relationships exist.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/354dfbf6-2703-41e7-9f59-f1fe2e51e25d" />

<img width="3839" height="2158" alt="image" src="https://github.com/user-attachments/assets/aa5a00c7-0256-4f72-9cd5-8fabbeea21d1" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/c395657f-893f-47e9-b24f-0a6760c57e18" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/953d76a0-6574-4272-8b73-8f13fed983b2" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/698124c7-19f6-4844-8af8-0fc22c655e92" />

<img width="3838" height="2159" alt="image" src="https://github.com/user-attachments/assets/26f1b5bf-92f0-4d37-bfa5-7d47a1d4c08d" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/ca096b3e-a650-45f6-9ccb-00a2cb0ef4e6" />

---

# Activity 6: Generate the Ontology

Generate an ontology from the semantic model.

## Sub-Activity 6.1: Generate Ontology

- [X] Select **Generate Ontology**.
- [X] Select **Get started** if prompted.
- [ ] Enter `LamnaHealthcareOntology`.
- [X] Select the workspace.
- [X] Select **Create**.
- [X] Wait for generation to complete.

## Validation

- [X] Verify the ontology contains:
  - 5 entity types
  - 4 relationship types

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/000e961d-03e4-4215-9d02-aeb8a91611a1" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/616ba825-7d94-4256-9cc0-450dccadb922" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/81738e0b-e8cb-4b6d-9f5a-2f00e9289acd" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/b656df66-b992-440d-b6cd-fcdfc5c9a720" />

---

# Activity 7: Configure Entity Keys

Define unique keys for every entity type.

## Sub-Activity 7.1: Configure Keys

### hospitals

- [X] Set entity key to `HospitalId`.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/1150e74a-bc22-49ea-96ff-5f00403ac246" />

### departments

- [X] Set entity key to `DepartmentId`.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/068e24de-b111-4961-a898-1c6cbc987160" />

### rooms

- [X] Set entity key to `RoomId`.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/a7a83963-2330-4ab5-8f32-d306daa46029" />


### patients

- [X] Set entity key to `PatientId`.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/7137e277-484d-4aca-9fd6-755ead32f796" />

### vitalsignequipment

- [X] Set entity key to `EquipmentId`.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/e1234b2e-f27a-4215-9271-e93a6b103ed2" />

## Validation

- [X] Verify all entity types have a key defined.

---

# Activity 8: Verify Relationship Mappings

Review generated ontology relationships.

## Sub-Activity 8.1: Validate Relationship Definitions

Verify:

| Relationship | Origin Property | Target Property |
|-------------|----------------|----------------|
| departments_to_hospitals | HospitalId | HospitalId |
| rooms_to_departments | DepartmentId | DepartmentId |
| patients_to_rooms | CurrentRoomId | RoomId |
| vitalsignequipment_to_patients | PatientId | PatientId |

- [X] Verify **Use mapping table?** is **Off** for all relationships.
- [X] Correct any incorrect mappings.
- [X] Save changes if required.

> [!NOTE]
> Relationship matching is based on related foreign key values, not entity primary keys.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/479d4f67-eba0-499d-b52a-b64df9befbba" />

---

# Activity 9: Add Time-Series Bindings

Extend the equipment entity with Eventhouse data.

## Sub-Activity 9.1: Add Eventhouse Binding

- [X] Open `vitalsignequipment`.
- [X] Select **Manage property bindings**.
- [X] Select **Add binding and properties**.
- [X] Add source `VitalSignsReadings`.
- [X] Select table `VitalSignsReadings`.
- [X] Configure:
  - vitalsignequipment column = `EquipmentId`
  - VitalSignsReadings column = `EquipmentId`
- [X] Save changes.

> [!NOTE]
> Keep `vitalsignequipment` as the primary source.

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/b70920cb-ef95-46e8-9bcf-5025c0ba67d8" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/47532d98-db4c-41a9-a465-b5c930553aaa" />

## Sub-Activity 9.2: Verify Time-Series Properties

Verify:

| Property | Type | Timestamp Column |
|----------|--------|-------------------|
| ReadingId | Timeseries<String> | Timestamp |
| HeartRate | Timeseries<Integer> | Timestamp |
| OxygenSaturation | Timeseries<Integer> | Timestamp |
| RespiratoryRate | Timeseries<Integer> | Timestamp |

- [X] Verify all time-series properties use `Timestamp`.
- [X] Keep all existing static properties.
- [X] Save changes.
- [X] Exit the binding editor.

## Validation

- [X] Verify the properties grid contains:
  - 5 static properties
  - time-series properties
- [X] Verify entity key remains `EquipmentId`.

<img width="3839" height="2157" alt="image" src="https://github.com/user-attachments/assets/b44e853a-1d0e-4f64-b87b-b48f5a3eb221" />

<img width="3839" height="2157" alt="image" src="https://github.com/user-attachments/assets/0fb22640-ad9e-4dc7-a1c1-3d431e561b7a" />

---

# Activity 10: Validate the Ontology

Review ontology instances and bindings.

## Sub-Activity 10.1: Validate Room Instances

- [X] Open `rooms` > **Instances**.
- [X] Verify 10 room records exist.
- [X] Locate room `ICU-302`.
- [X] Verify:
  - RoomId = 2
  - DepartmentId = 1
  - RoomType = Critical Care

<img width="3839" height="2158" alt="image" src="https://github.com/user-attachments/assets/e87af85e-e0e3-40f5-a67b-da6bd1ab920e" />

## Sub-Activity 10.2: Validate Entity Counts

Verify:

| Entity Type | Expected Instances |
|-------------|-------------------|
| hospitals | 1 |
| departments | 3 |
| rooms | 10 |
| patients | 5 |
| vitalsignequipment | 5 |

- [X] Validate each entity count.

## Sub-Activity 10.3: Validate Data Relationships

- [X] Verify patient `1002` has `CurrentRoomId = 2`.
- [X] Verify equipment `VS-1002` has:
  - PatientId = 1002
  - RoomId = 2

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/c856f5c8-4ece-4a5f-aee6-6068d5377b0f" />

<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/77e2c899-3ad3-434a-ab6d-8e1280a46d2b" />


## Sub-Activity 10.4: Validate Time-Series Binding

- [X] Reopen property bindings.
- [X] Verify source `VitalSignsReadings`.
- [X] Verify `EquipmentId` linkage.
- [X] Verify time-series mappings.
- [X] Close without changes.

### Expected Result

The ontology contains:

- 5 entity types
- 4 relationship types
- Static reference data
- Historical time-series data

---

## Media

### Ontology Structure

```text
hospitals
    │
    ▼
departments
    │
    ▼
rooms
    │
    ▼
patients
    │
    ▼
vitalsignequipment
    │
    ▼
VitalSignsReadings
```

### Instance Validation Summary

| Entity | Expected Count |
|----------|---------------|
| hospitals | 1 |
| departments | 3 |
| rooms | 10 |
| patients | 5 |
| vitalsignequipment | 5 |
| VitalSignsReadings | 20 |

---

## Additional Information

### Ontology Graph

> [!NOTE]
> A materialized ontology graph is optional and is not created in this exercise.

The ontology canvas displays schema definitions rather than queried instance relationships.

### Lab Completion Summary

At completion:

- An ontology is generated from a semantic model.
- Entity keys are defined.
- Relationship mappings are validated.
- Time-series readings are bound to equipment entities.
- Static ontology instances are validated.

### Cleanup (Optional)

Remove all resources created during the lab.

- [X] Open the workspace.
- [X] Select **Workspace settings**.
- [X] Open **General**.
- [X] Select **Remove this workspace**.
- [X] Confirm the workspace being deleted.
- [X] Select **Delete**.

> [!WARNING]
> Deleted workspaces are retained according to tenant retention policies.

---

## References

- [Create an Ontology in Microsoft Fabric](https://learn.microsoft.com/training/modules/create-ontology-with-fabric-iq/)
- [Fabric Trial](https://aka.ms/fabrictrial)
- [Materialized Ontology Graph](https://learn.microsoft.com/fabric/iq/ontology/how-to-use-ontology-graph)
- [Microsoft Fabric Home](https://app.fabric.microsoft.com/home?experience=fabric)
- [Ontology Overview Tenant Settings](https://learn.microsoft.com/fabric/iq/ontology/overview-tenant-settings)
- [Ontology Preview Information](https://learn.microsoft.com/fabric/fundamentals/preview)
- [Sample Data ZIP](https://github.com/MicrosoftLearning/mslearn-fabric/raw/main/Allfiles/Labs/23-24/sample-data.zip)
